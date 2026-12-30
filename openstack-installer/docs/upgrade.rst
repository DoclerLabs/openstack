1. Common upgrade instructions
==============================

Upgrading OpenStack is supported when you try to upgrade to the next release.
General upgrading instructions are below. Check the instructions specific to
the release first, they are at the end of this document.

- It is important to use the latest configs in the system. Run ansible-playbook
  for Ceph and OpenStack from the HEAD of the branch you're currently using:

  ::

    $ git checkout xenial/pike
    $ ansible-playbook ceph.yml
    $ ansible-playbook main.yml

- Switch to the branch where the configs of the new version is:

  ::

    $ git checkout master

- Generate newly added secrets:

  ::

    $ scripts/generate_secrets.py

- Upgrade Ceph first (this can be skipped if there's no new Ceph version) :

  ::

    $ ansible-playbook upgrade_ceph.yml

- Check ceph health (on a monitor host):

  ::

    $ ceph -s

- Upgrade pacemaker (this can be skipped if there's no new Pacemaker version):

  ::

    $ ansible-playbook pacemaker_upgrade.yml

- Upgrade galera cluster (don't use it for major galera version upgrade, see
  `Percona XtraDB Cluster major version upgrade`_ for that):

  ::

    $ ansible-playbook galera_upgrade.yml

- Upgrade RabbitMQ:

  ::

    $ ansible-playbook rabbitmq_upgrade.yml

- Check RabbitMQ health:

  ::

    $ rabbimtqctl cluster_status

- Upgrade OpenStack:

  ::

    $ ansible-playbook os_upgrade.yml


- Ready!


Percona XtraDB Cluster major version upgrade
============================================

The galera role detects which Percona XtraDB Cluster version is installed on
every host and configures that one, so 5.7, 8.0 and 8.4 clusters are all
supported, and a cluster upgraded by hand is picked up on the next run without
any configuration change. New installations get 8.4.

A major version upgrade is a manual process, node by node. Don't use the
galera_upgrade.yml playbook for it, that one only upgrades within a major
version. The upgrade path is 5.7 -> 8.0 -> 8.4, 8.0 cannot be skipped.

Before starting, make sure the cluster is healthy (wsrep_cluster_status is
Primary and wsrep_local_state_comment is Synced on every node), and make a
backup of the databases. Copy it to a host that is not part of the cluster:

  ::

    $ mysqldump -u root -p --single-transaction --all-databases --routines --events --triggers | gzip > all-databases.sql.gz

Run the playbook for the whole cluster first. It installs the galera-agent that
can read the recovery position from the log of 8.0 and 8.4, and the promote
timeout that is long enough for the data dictionary upgrade (from 5.7 to 8.0 it
takes about 5 minutes on spinning disks, even with small databases):

  ::

    $ ansible-playbook galera.yml
    $ crm configure show p_galera | grep promote

Nodes of the new version refuse writes as long as a node of the old version is
in the cluster (pxc_strict_mode). HAProxy uses the first galera host, the others
are backups, so go in reverse order, and leave the upgraded nodes disabled in
HAProxy. When only the first host is left:

  - enable the upgraded nodes in HAProxy again, and wait until they are up

  - do steps 1-3 on the first host without a pause, writes fail from the moment
    it is disabled until its mysqld is stopped

  - check that an upgraded node accepts writes before going on with step 4:

  ::

    $ mysql -u root -p -e 'create database pxc_write_test; create table pxc_write_test.t (id int primary key); insert into pxc_write_test.t values (1); drop database pxc_write_test'

    They should accept writes as soon as the last old node is stopped. If they
    don't, run this on the upgraded nodes, it is in effect until mysqld is
    restarted:

  ::

    $ mysql -u root -p -e 'set global pxc_strict_mode=PERMISSIVE'

Repeat the steps below on one node at a time, and only continue with the next
node when the upgraded one has rejoined the cluster and is synced again.

  1. Detach galera from Pacemaker (this is cluster wide, run it on any node):

  ::

    $ crm resource unmanage p_galera

  2. Take the node out of HAProxy (on every haproxy host):

  ::

    $ echo "disable server galera-back/<node>" | socat /run/haproxy/admin.sock stdio

  3. Stop mysqld on the node:

  ::

    $ mysqladmin shutdown -u root -p<mysql_root_password>

  4. Keep the packages from starting mysqld. The old configuration is still in
     place at this point, and the new server would refuse to start with it:

  ::

    $ printf '#!/bin/sh\nexit 101\n' > /usr/sbin/policy-rc.d
    $ chmod +x /usr/sbin/policy-rc.d

     The telemetry agent, a dependency of the server package, ignores this, but
     the playbook run before the upgrade has masked it, unless galera_telemetry
     is enabled.

  5. Switch the apt repositories to the new version. Write the same files the
     galera role writes, so the next full playbook run doesn't change them.
     From 5.7 to 8.0:

  ::

    $ rm /etc/apt/sources.list.d/percona.list
    $ . /etc/os-release
    $ echo "deb [signed-by=/etc/apt/keyrings/9334A25F8507EFA5.asc] http://repo.percona.com/pxc-80/apt $VERSION_CODENAME main" > /etc/apt/sources.list.d/percona-pxc-80.list
    $ echo "deb [signed-by=/etc/apt/keyrings/9334A25F8507EFA5.asc] http://repo.percona.com/pxb-80/apt $VERSION_CODENAME main" > /etc/apt/sources.list.d/percona-pxb-80.list
    $ echo "deb [signed-by=/etc/apt/keyrings/9334A25F8507EFA5.asc] http://repo.percona.com/telemetry/apt $VERSION_CODENAME main" > /etc/apt/sources.list.d/percona-telemetry.list
    $ apt-get update

     From 8.0 to 8.4:

  ::

    $ rm /etc/apt/sources.list.d/percona-pxc-80.list /etc/apt/sources.list.d/percona-pxb-80.list
    $ . /etc/os-release
    $ echo "deb [signed-by=/etc/apt/keyrings/9334A25F8507EFA5.asc] http://repo.percona.com/pxc-84-lts/apt $VERSION_CODENAME main" > /etc/apt/sources.list.d/percona-pxc-84-lts.list
    $ echo "deb [signed-by=/etc/apt/keyrings/9334A25F8507EFA5.asc] http://repo.percona.com/pxb-84-lts/apt $VERSION_CODENAME main" > /etc/apt/sources.list.d/percona-pxb-84-lts.list
    $ apt-get update

  6. Install the new packages. From 5.7 to 8.0, remove the old ones first, the
     common packages of the two versions have files in common, and apt doesn't
     know about it:

  ::

    $ dpkg -r percona-xtradb-cluster-server-5.7 percona-xtradb-cluster-client-5.7 percona-xtradb-cluster-common-5.7
    $ PERCONA_TELEMETRY_DISABLE=1 apt-get install percona-xtradb-cluster-server percona-xtrabackup-80

     From 8.0 to 8.4:

  ::

    $ PERCONA_TELEMETRY_DISABLE=1 apt-get install percona-xtradb-cluster-server percona-xtrabackup-84

     Leave out PERCONA_TELEMETRY_DISABLE=1 if galera_telemetry is enabled.

     The data directory is kept. mysql_upgrade is gone from 8.0 on, the server
     upgrades the data dictionary itself when it starts. Never purge the 5.7
     packages, that offers to delete the data directory.

  7. Allow service starts again:

  ::

    $ rm /usr/sbin/policy-rc.d

  8. Write the configuration of the new version. The role detects the version
     from the packages installed in step 6, and the config tag limits the run to
     the configuration files, so it doesn't need a running mysqld. It also
     masks the mysql service, because the units of the OpenStack services want
     it and would start it at boot, only Pacemaker may start it:

  ::

    $ ansible-playbook galera.yml --limit <node> --tags config

  9. Give the node back to Pacemaker, it starts mysqld with the new
     configuration. The cleanup clears the monitor failures of the time when
     mysqld was not installed, Pacemaker wouldn't start it on the node otherwise:

  ::

    $ crm resource cleanup p_galera <node>
    $ crm resource manage p_galera

  10. Wait until the node is synced with the cluster:

  ::

    $ mysql -nNs -e 'show status like "wsrep_local_state_comment"'

     When it says Synced, continue with the next node. Put the node back into
     HAProxy (on every haproxy host) only when the first galera host is next, and
     the first host itself when it is synced:

  ::

    $ echo "enable server galera-back/<node>" | socat /run/haproxy/admin.sock stdio

- When every node runs the new version, run the playbook for the whole cluster.
  It should only report changes for the repository files of the nodes, if any:

  ::

    $ ansible-playbook galera.yml

- If a node doesn't come back, the others keep serving. Check
  /var/log/mysql/error.log on the node, and don't continue with the next one. A
  data directory that was opened by the new version can't be used by the old one
  anymore. While there is a node left with the old version, reinstall the old
  packages with an empty data directory, and the node gets a full copy (SST) from
  it. After the last node is upgraded, only the backup can be used to go back.

- What the role configures differently from 5.7 on 8.0 and 8.4:

  - Cluster traffic encryption (pxc_encrypt_cluster_traffic) is enabled by
    default from 8.0 on, and it needs the same certificates on every node. The
    role turns it off, so replication and SST work the way they did with 5.7.

  - The accounts of the OpenStack services were created with
    mysql_native_password. 8.0 creates new accounts with caching_sha2_password,
    and 8.4 doesn't even load the old plugin, so the role enables it
    (mysql_native_password=ON) and keeps it the default for new accounts.
    Existing accounts keep working.

  - SST doesn't use the wsrep account from 8.0 on, it creates an internal one of
    its own. The wsrep account is left in the database, it is simply unused.

  - query_cache_size, query_cache_limit, ignore-db-dir and thread_stack are not
    written anymore, they are gone from 8.0. expire_logs_days is replaced by
    binlog_expire_logs_seconds, and innodb_log_file_size by
    innodb_redo_log_capacity.

  - The X protocol of 8.0 and 8.4 would listen on port 33060 on every interface.
    OpenStack doesn't use it, so the role turns it off.

  - The packages of 8.0 and 8.4 don't have /etc/mysql/percona-xtradb-cluster.cnf
    anymore, their configuration is /etc/mysql/mysql.cnf, and that is what the
    role points the my.cnf alternative to.

  - The role keeps its own files in /etc/mysql/percona-xtradb-cluster.conf.d/ on
    every version. The packages of 8.0 and 8.4 don't create that directory, but
    they add it to /etc/mysql/mysql.cnf when it is already there, which is the
    case on an upgraded node. The role creates the directory and adds the
    include line itself when it is missing, on a new installation. The include
    is the last one in /etc/mysql/mysql.cnf, so these files override the
    /etc/mysql/mysql.conf.d/mysqld.cnf template of the package, which is left
    alone.

Ubuntu 24.04 -> 26.04 specific instructions
===========================================

- There are no Percona XtraDB Cluster 8.0 packages for Ubuntu 26.04, upgrade the
  cluster to 8.4 first, see `Percona XtraDB Cluster major version upgrade`_.

- Ubuntu 26.04 has RabbitMQ 4.0, which can only be upgraded from 3.13, but Ubuntu
  24.04 has 3.12. The RabbitMQ cluster has to be recreated, plan an outage for it.

- RabbitMQ 4.0 ignores the ha-mode policy, the mirrored classic queues are left
  with a single replica. Set rabbitmq_quorum_queues to True (from the epoxy branch
  on) to have replicated queues. Existing queues cannot be converted, so switch it
  on when the RabbitMQ cluster is recreated.

Caracal -> Epoxy specific instructions
======================================

- Dalmatian can be skipped, Caracal can be upgraded directly to Epoxy. The hosts
  have to run Ubuntu 24.04 before the upgrade.

- There are no Percona XtraDB Cluster 5.7 packages for Ubuntu 24.04. Upgrade the
  cluster to 8.0 or 8.4 before the hosts are upgraded to 24.04, see `Percona
  XtraDB Cluster major version upgrade`_.

- os_upgrade.yml upgrades Open vSwitch to 3.5, too. The package stops it while it
  is being replaced, so the instances of the host lose their network for a short
  time, and also the host itself, if its management address is on an OVS bridge.
  The Neutron agent restores the flows by itself after the restart. All the
  controllers but the first one are upgraded together, so the cluster can lose
  the quorum during this.

- Neutron removed the linuxbridge driver in Epoxy, and the default of
  neutron_physical_interface_driver is openvswitch from the epoxy branch on.
  Convert every host with the caracal branch, before switching to the epoxy
  branch. A cluster that doesn't set the driver uses linuxbridge on Caracal, so it
  has to be converted, too. os_upgrade.yml asks for confirmation when it finds
  hosts using linuxbridge.

  The instances can stay on the host, but they have to be stopped during the
  conversion. Converted and not yet converted hosts can work together on VLAN
  networks, so it can be done host by host. Convert the controllers last.

  - Before the first host, enable both drivers in the configuration, and run the
    playbook on the controllers. If neutron_physical_interface_driver is changed to
    openvswitch for the whole cluster, set neutron_physical_interface_drivers to
    linuxbridge in the inventory for the hosts that are not converted yet:

    ::

      neutron_ml2_mechanism_drivers:
        - linuxbridge
        - openvswitch
      neutron_stop_unused_l2_agents: True

    ::

      $ ansible-playbook os_neutron.yml --limit neutron_controller

  - Then on every host:

    1. Stop the instances of the host:

    ::

      $ openstack server list --all-projects --host <host>
      $ openstack server stop <instance>

    2. Change the bridge in neutron_physical_interface_mappings to an OVS bridge.
       Install openvswitch-switch, add this key to the bridge in the netplan
       configuration, and reboot the host. Have a console open if the management
       address is on the bridge:

    ::

      bridges:
        br-vlan:
          openvswitch: {}

    3. Set the driver of the host in the inventory:

    ::

      neutron_physical_interface_drivers:
        - openvswitch

    4. Run the playbooks on the host. This starts the openvswitch agent, and stops
       the linuxbridge one:

    ::

      $ ansible-playbook os_neutron.yml --limit <host>
      $ ansible-playbook os_nova.yml --limit <host>

    5. Bind the ports of the stopped instances again. They are still bound to
       linuxbridge, and Nova doesn't change that when it starts the instance, it
       would have no network. Do it only for the ports with the normal vnic type,
       leave the direct (SR-IOV) ones alone:

    ::

      $ openstack port list --server <instance>
      $ openstack port show <port> -c binding_vnic_type -c binding_vif_type
      $ openstack port unset --host <port>
      $ openstack port set --host <host> <port>

    6. Check that binding_vif_type is ovs now, and start the instances:

    ::

      $ openstack server start <instance>

    7. Delete the linuxbridge agent of the host from Neutron:

    ::

      $ openstack network agent list --host <host>
      $ openstack network agent delete <agent>

  - When every host is converted, remove neutron_ml2_mechanism_drivers from the
    configuration, and run os_neutron.yml on the controllers again.

Newton -> Ocata specific instructions
=====================================

- With Ocata, MySql version 5.7 is installed, so skip Galera upgrade before the OpenStack upgrade.
  Upgrade to Percona XtraDB 5.7 after OpenStack is upgraded. This is a manual process, and don't
  use the galera_upgrade.yml playbook for it.

  The steps required for the upgrade:

  1. Detach galera from Pacemaker:

  ::

    $ crm resource unmanage p_galera

  2. Stop mysqld on one cluster member:

  ::

    $ kill $(cat /var/run/mysqld/mysqld.pid)

  3. Upgrade galera:

  ::

    $ apt-get install percona-xtradb-cluster-server-5.7

  4. Start the new server without authentication:

  ::

    $ mysqld_safe --skip-grant-tables &

  5. Upgrade the data structures:

  ::

    $ mysql_upgrade

  6. Stop mysqld:

  ::

    $ kill $(cat /var/run/mysqld/mysqld.pid)

  7. Put the server back to the cluster to sync with it:

  ::

    $ crm resource manage p_galera

  8. After the synchronization is successful, move to the next member, and repeat the steps 1-7.

- Seems there's an error with the Gnocchi package updates. If the package upgrade fails, finish it
  with

  ::

    $ apt-get install -f

  and restart the upgrade playbook after that.

- Cinder volumes without named backends are no longer supported, so after the upgrade, one has to
  manually change the 'host' field of the 'volumes' table of the cinder database.

  One example with the MySQL command line client:

  ::

     cinder> update volumes set host='controller1@ceph-1#ceph-1' where host='controller1#RBD';

- Nova instances must be mapped to a cell:

  ::

    $ nova-manage cell_v2 list_cells

     +-------+--------------------------------------+
     |  Name |                 UUID                 |
     +-------+--------------------------------------+
     |  None | 669ccdca-c368-46a5-a478-299d001a556f |
     | cell0 | 00000000-0000-0000-0000-000000000000 |
     +-------+--------------------------------------+

    $ nova-manage cell_v2 map_instances --cell_uuid 669ccdca-c368-46a5-a478-299d001a556f

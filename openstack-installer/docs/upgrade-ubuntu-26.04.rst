Ubuntu 24.04 -> 26.04 specific instructions
===========================================

- OpenStack has to be on Gazpacho before the upgrade, see
  `Epoxy -> Gazpacho specific instructions <upgrade-gazpacho.rst>`_.

- There are no Percona XtraDB Cluster 8.0 packages for Ubuntu 26.04, upgrade the
  cluster to 8.4 first, see
  `Percona XtraDB Cluster major version upgrade <upgrade-percona.rst>`_.

- Pacemaker 3 still accepts the existing master-slave galera resource, the hosts
  can be upgraded one by one. New installations use a promotable clone. The older
  versions of the galera OCF agent cannot join a host running Pacemaker 3 to the
  cluster, so run galera.yml before upgrading the first host.

- Percona XtraDB Cluster 8.4 sometimes hangs while it is being stopped, after it
  has already left the cluster. Pacemaker shows the host as demoting, kills mysqld
  after two minutes, and reports a failed demote action. Wait for it, the host
  recovers when it joins the cluster again. Clear the failed action with:

  ::

    $ crm resource cleanup p_galera <host>

- Ubuntu 26.04 has RabbitMQ 4.0, which can only be upgraded from 3.13, but Ubuntu
  24.04 has 3.12. The RabbitMQ cluster has to be recreated, plan an outage for it.
  RabbitMQ 4.0 refuses the ha-mode policy, so rabbitmq_quorum_queues must be True.
  Existing queues cannot be converted, so don't set it before step 3.

  1. Remove RabbitMQ from the first host of the rabbitmq group, then upgrade that
     host to 26.04. do-release-upgrade refuses to start while RabbitMQ 3.12 is
     installed. The others keep serving the cluster:

  ::

    $ apt-get purge rabbitmq-server

  2. The outage starts here. Remove RabbitMQ from the remaining hosts with the same
     command.

  3. Set rabbitmq_quorum_queues to True in the group variables, and create the new
     cluster on the upgraded host. RabbitMQ 4.0 doesn't start while the other
     hosts of its list are down, so the list must have only this host:

  ::

    $ ansible-playbook rabbitmq.yml --limit <host1> -e '{"rabbitmq_hosts": ["<host1>"]}'

  4. Run the playbooks of all the installed OpenStack services which use RabbitMQ,
     on all hosts. They create the vhosts and users, and switch to quorum queues:

  ::

    $ ansible-playbook os_keystone.yml
    $ ansible-playbook os_glance.yml
    $ ansible-playbook os_cinder.yml
    $ ansible-playbook os_neutron.yml
    $ ansible-playbook os_nova.yml
    $ ansible-playbook os_heat.yml

  5. The services that were still running with the old configuration have created
     classic queues in the new vhosts, and the new configuration cannot use them.
     Recreate the vhosts on the upgraded host:

  ::

    $ for v in nova neutron cinder heat; do
        rabbitmqctl delete_vhost $v
        rabbitmqctl add_vhost $v
        rabbitmqctl set_permissions -p $v $v ".*" ".*" ".*"
      done

     Then restart the services on all hosts, some of them have given up connecting.
     The outage ends here:

  ::

    $ systemctl restart $(systemctl list-unit-files --state=enabled --no-legend 'nova-*' 'neutron-*' 'cinder-*' 'heat-*' | awk '{print $1}' | grep -v cleanup)
    $ systemctl restart apache2

     There must be no classic queues in the vhosts:

  ::

    $ rabbitmqctl list_queues -p <vhost> name type

  6. Upgrade the remaining hosts one by one, and add each one to the cluster. List
     the hosts which are already upgraded, the first one first:

  ::

    $ ansible-playbook rabbitmq.yml --limit <host2> -e '{"rabbitmq_hosts": ["<host1>", "<host2>"]}'

     Existing queues don't get a replica on the new host by themselves:

  ::

    $ rabbitmq-queues grow rabbit@<host2> all

     The stream queues need a separate command for each queue:

  ::

    $ for v in nova neutron cinder heat; do
        rabbitmqctl -q list_queues -p $v type name --no-table-headers </dev/null |
          awk '$1 == "stream" {print $2}' |
          while read q; do rabbitmq-streams add_replica --vhost $v "$q" rabbit@<host2> </dev/null; done
      done

     Don't restart the hosts or RabbitMQ while the cluster has only two members,
     quorum queues with two replicas stop when either of them is down.

  7. When all hosts are upgraded, write the final configuration, and restart
     RabbitMQ on the hosts one by one:

  ::

    $ ansible-playbook rabbitmq.yml
    $ systemctl restart rabbitmq-server

- The upgrade leaves the logrotate configuration of the old cloud-init package on
  the hosts, and the logrotate service fails because of the duplicate entry.
  Remove it after the upgrade:

  ::

    $ rm /etc/logrotate.d/cloud-init

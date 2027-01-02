Caracal -> Epoxy specific instructions
======================================

- Dalmatian can be skipped, Caracal can be upgraded directly to Epoxy. The hosts
  have to run Ubuntu 24.04 before the upgrade.

- There are no Percona XtraDB Cluster 5.7 packages for Ubuntu 24.04. Upgrade the
  cluster to 8.0 or 8.4 before the hosts are upgraded to 24.04, see
  `Percona XtraDB Cluster major version upgrade <upgrade-percona.rst>`_.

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

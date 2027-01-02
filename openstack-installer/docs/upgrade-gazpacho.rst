Epoxy -> Gazpacho specific instructions
=======================================

- Flamingo can be skipped, Epoxy can be upgraded directly to Gazpacho.

- Upgrade OpenStack on Ubuntu 24.04 first, and the hosts to Ubuntu 26.04 only
  after that. Ubuntu 26.04 contains Gazpacho, so upgrading an Epoxy host to it
  would upgrade OpenStack, too, without the database migrations and the ordering
  of os_upgrade.yml. See
  `Ubuntu 24.04 -> 26.04 specific instructions <upgrade-ubuntu-26.04.rst>`_.

- The Neutron openvswitch agent of the first controller can be down during the
  upgrade, it cannot work with the Epoxy neutron servers of the other
  controllers. os_upgrade.yml restarts it after all of them are upgraded.

- Some services have changed, update the monitoring if it checks them:

  - Keystone runs in the keystone-uwsgi service instead of Apache
  - the Nova, Nova metadata, Neutron and Heat APIs run in Apache
  - neutron-server is replaced by neutron-rpc-server and neutron-periodic-workers

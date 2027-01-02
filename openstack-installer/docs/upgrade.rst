1. Common upgrade instructions
==============================

Upgrading OpenStack is supported when you try to upgrade to the next release.
General upgrading instructions are below. Check the instructions specific to
the release first:

- `Percona XtraDB Cluster major version upgrade <upgrade-percona.rst>`_
- `Ubuntu 24.04 -> 26.04 specific instructions <upgrade-ubuntu-26.04.rst>`_
- `Epoxy -> Gazpacho specific instructions <upgrade-gazpacho.rst>`_
- `Caracal -> Epoxy specific instructions <upgrade-epoxy.rst>`_
- `Newton -> Ocata specific instructions <upgrade-ocata.rst>`_

The common steps are:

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
  `Percona XtraDB Cluster major version upgrade <upgrade-percona.rst>`_ for that):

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

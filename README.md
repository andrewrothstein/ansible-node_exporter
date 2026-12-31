andrewrothstein.node_exporter
=========
[![Build Status](https://github.com/andrewrothstein/ansible-node_exporter/actions/workflows/build.yml/badge.svg)](https://github.com/andrewrothstein/ansible-node_exporter/actions/workflows/build.yml)

Installs and configures the Prometheus node_exporter

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.node_exporter
  src: https://github.com/andrewrothstein/ansible-node_exporter.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-node_exporter/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.node_exporter
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/requirements.yml](meta/requirements.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.node_exporter
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>

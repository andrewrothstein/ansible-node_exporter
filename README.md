andrewrothstein.node_exporter
=========
[![Build Status](https://github.com/andrewrothstein/ansible-node_exporter/actions/workflows/build.yml/badge.svg)](https://github.com/andrewrothstein/ansible-node_exporter/actions/workflows/build.yml)

Installs and configures the Prometheus node_exporter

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

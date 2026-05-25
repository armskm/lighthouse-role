Lighthouse
=========

Эта роль устанавливает и настраивает [Lighthouse](https://github.com/VKCOM/lighthouse.git) и web server Nginx на Debian 12.

Requirements
------------

ansible_version: 2.12

Role Variables
--------------

| vars | Description | Value | Location |
|------|------------|---|---|
| lighthouse_install_dir | Where to store Lighthouse files | "/var/www/lighthouse" | defaults/main.yml |
| nginx_user | Nginx user | "www-data" | defaults/main.yml |
| lighthouse_version | Версия (ветка репо) Lighthouse | "master" | defaults/main.yml |

Example Playbook
----------------

```yml
---
- name: Install Clickhouse
  hosts: clickhouse
  roles:
    - clickhouse
- name: Install Vector
  hosts: vector
  roles:
    - vector
- name: Install lighthouse
  hosts: lighthouse
  roles:
    - lighthouse
```

License
-------

MIT
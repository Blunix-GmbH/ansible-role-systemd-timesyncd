# systemd-timesyncd Ansible Role (ansible-role-systemd-timesyncd) from Blunix GmbH

This role configures systemd-timesyncd on Debian 13/trixie, sets a provider-specific NTP server set, and applies the system timezone.

The Ansible Role is written and actively maintained by <a href="https://www.blunix.com" target="_blank">Blunix GmbH</a>.
It is used in the Blunix <a href="https://www.blunix.com/linux-managed-hosting.html" target="_blank">Linux Managed Hosting</a> Stack.
Its usage is documented at our <a href="https://www.blunix.com/manual" target="_blank">Linux Managed Hosting Documentation</a>.


## Features

- Installs and enables `systemd-timesyncd`.
- Configures NTP and fallback NTP servers (mandatory inventory variables).
- Sets the system timezone (default: `Europe/Berlin`).


## Requirements

- Ansible: **>= 2.20.0**
- Managed operating systems:
  - Debian **trixie**


## Role variables, inventory and example playbook

Provider NTP values are mandatory and set per provider inventory. See `example/`:

- <a href="https://github.com/Blunix-GmbH/ansible-role-systemd-timesyncd/blob/main/example/inventory/group_vars/hcloud.yml" target="_blank">`example/inventory/group_vars/hcloud.yml`</a> — Hetzner NTP and fallback servers.
- <a href="https://github.com/Blunix-GmbH/ansible-role-systemd-timesyncd/blob/main/example/inventory/group_vars/ionos.yml" target="_blank">`example/inventory/group_vars/ionos.yml`</a> — IONOS NTP and fallback servers.
- <a href="https://github.com/Blunix-GmbH/ansible-role-systemd-timesyncd/blob/main/example/play.yml" target="_blank">`example/play.yml`</a> — minimal play applying the role to all hosts.

Defaults (override in inventory):

- `systemd_timesyncd_timezone`: default `Europe/Berlin`.
- `systemd_timesyncd_ntp_servers`: **mandatory**, no default.
- `systemd_timesyncd_fallback_ntp_servers`: **mandatory**, no default.


## Managed files and templates

- <a href="https://github.com/Blunix-GmbH/ansible-role-systemd-timesyncd/blob/main/templates/etc/systemd/timesyncd.conf.j2" target="_blank"><code>/etc/systemd/timesyncd.conf</code></a> — configured NTP and fallback NTP servers for systemd-timesyncd.


## Author Information

Blunix GmbH Berlin  

`root@Linux:~# Support | Consulting | Hosting | Training`

Blunix GmbH provides 24/7/365 Linux emergency support and consulting, Service Level Agreements for Debian Linux managed hosting using Ansible Configuration Management as well as Linux trainings and workshops.

Learn more at <a href="https://www.blunix.com" target="_blank">https://www.blunix.com</a>.

## Contact Information

Click here to see our <a href="https://www.blunix.com/#contact" target="_blank">Contact Information</a>.

For bug reports and feature requests, please open an issue in this repository’s GitHub issue tracker.


## License

Apache-2.0

Please refer to the `LICENSE` file in the root of this repository.

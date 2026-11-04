
# Ansible Role: ssh_ca_host

[![MIT licensed][mit-badge]][mit-link]
[![Galaxy Collection][collection-badge]][galaxy-link]

Cross-platform Ansible role for configuring SSH host certificate authentication.

This role is part of the `drew1kun.ssh` collection for configuring SSH certificate-based authentication using trusted certificate authorities (CAs).

## Requirements

Ansible fact gathering must be enabled.

Supported operating systems (and derivatives):

- Debian
- CentOS
- macOS
- FreeBSD

## Role Variables

See [`defaults/main.yml`](defaults/main.yml) for available configuration variables and their default values.

## Dependencies

None.

## Example Playbook

Install the collection:

```bash
ansible-galaxy collection install drew1kun.ssh
```

Include the role in your playbook:

```yaml
---
- name: Configure SSH host certificate authentication
  hosts: hosts
  gather_facts: true
  roles:
    - role: drew1kun.ssh.ssh_ca_host
```

## License

[MIT][mit-link]

## Author Information

drew1kun | [e-mail](mailto:10493450+drew1kun@users.noreply.github.com)

[collection-badge]: https://img.shields.io/badge/collection-drew1kun.ssh-green.svg
[galaxy-link]: https://galaxy.ansible.com/drew1kun/ssh/
[mit-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[mit-link]: https://raw.githubusercontent.com/drew1kun/ansible-collection-ssh/master/LICENSE

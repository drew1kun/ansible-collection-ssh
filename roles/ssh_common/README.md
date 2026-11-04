# Ansible Role: ssh_common

[![MIT licensed][mit-badge]][mit-link]
[![Galaxy Collection][collection-badge]][galaxy-link]

Internal Ansible dependency role providing shared variables and handlers for SSH certificate authentication.

This role is part of the `drew1kun.ssh` collection and is used by the `ssh_ca_user` and `ssh_ca_host` roles to avoid code duplication and maintain consistent cross-platform behavior.

**Note:** This role is not intended for standalone use. It is automatically included as a dependency of the corresponding SSH certificate authentication roles.

## Requirements

Ansible fact gathering must be enabled when using the dependent roles.

Supported operating systems (and derivatives):

- Debian
- CentOS
- macOS
- FreeBSD

## Role Variables

This role provides common variables shared by the dependent roles.

See [`vars/main.yml`](vars/main.yml) for shared variable definitions, if applicable.

## Dependencies

None.

This role is used as a dependency by:

- `drew1kun.ssh.ssh_ca_user`
- `drew1kun.ssh.ssh_ca_host`

## Example Playbook

Install the collection:

```bash
ansible-galaxy collection install drew1kun.ssh
```

Include one of the dependent roles in your playbook:

```yaml
---
- name: Configure SSH certificate authentication
  hosts: hosts
  gather_facts: true
  roles:
    - role: drew1kun.ssh.ssh_ca_user
    - role: drew1kun.ssh.ssh_ca_host
```

The `ssh_common` role is loaded automatically through the dependencies of these roles and does not need to be included explicitly.

## License

[MIT][mit-link]

## Author Information

drew1kun | [e-mail](mailto:10493450+drew1kun@users.noreply.github.com)

[collection-badge]: https://img.shields.io/badge/collection-drew1kun.ssh-green.svg
[galaxy-link]: https://galaxy.ansible.com/drew1kun/ssh/
[mit-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[mit-link]: https://raw.githubusercontent.com/drew1kun/ansible-collection-ssh/master/LICENSE


# Ansible Role: ssh_keygen

[![MIT licensed][mit-badge]][mit-link]
[![Galaxy Collection][collection-badge]][galaxy-link]

Cross-platform Ansible role for generating SSH key pairs.

This role is part of the `drew1kun.ssh` collection for SSH key and certificate management.

## Requirements

Ansible fact gathering must be enabled.

Supported operating systems (and derivatives):

- Debian
- CentOS
- macOS
- FreeBSD

### Python Dependencies

On macOS, the following Python packages may be required, depending on the SSH key generation backend:

- `bcrypt`
- `cryptography`

Install these packages in the Python environment used to execute the relevant Ansible module.

For example, to create a dedicated Python virtual environment on the Ansible control node:

```bash
python3 -m venv ~/.venvs/ansible-env
source ~/.venvs/ansible-env/bin/activate
python -m pip install --upgrade pip
python -m pip install bcrypt cryptography
```

**Note:** If key generation is performed on the managed host, the required packages must be available in the Python environment used by Ansible on that host. Installing them on the control node alone is insufficient.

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
- name: Generate SSH key pairs
  hosts: hosts
  gather_facts: true
  roles:
    - role: drew1kun.ssh.ssh_keygen
```

## License

[MIT][mit-link]

## Author Information

drew1kun | [e-mail](mailto:10493450+drew1kun@users.noreply.github.com)

[collection-badge]: https://img.shields.io/badge/collection-drew1kun.ssh-green.svg
[galaxy-link]: https://galaxy.ansible.com/drew1kun/ssh/
[mit-badge]: https://img.shields.io/badge/license-MIT-blue.svg
[mit-link]: https://raw.githubusercontent.com/drew1kun/ansible-collection-ssh/master/LICENSE

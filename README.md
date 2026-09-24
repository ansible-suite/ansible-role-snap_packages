# snap_packages Role

Role for installing Snap packages on Debian/Ubuntu systems.

## Example `requirements.yml` for Ansible site

```yaml
roles:
  - name: ansible-suite.snap_packages
    src: git+https://github.com/ansible-suite/ansible-role-snap_packages.git
```

## Example defaults

```yaml
---
snap_packages:
  - code
  - postman
```

## Example playbook

```yaml
- name: Install Snap packages
  hosts: workstations
  roles:
    - role: ansible-suite.snap_packages
      vars:
        snap_packages:
          - code
          - postman
```

## Supported Systems
- Ubuntu
- Debian

On other systems, the role exits automatically without an error.

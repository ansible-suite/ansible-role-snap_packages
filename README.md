# snap_packages

1. [Overview](#overview)
1. [Supported platforms](#supported-platforms)
1. [Requirements](#requirements)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
1. [Example playbook](#example-playbook)
1. [Default variables](#default-variables)
1. [Development](#development)
1. [License](#license)

# Role: ansible-suite.snap_packages

## Overview

This role installs Snap packages on Debian-based systems. It:

- installs `snapd`,
- starts and enables `snapd.socket`,
- installs the snaps listed in `snap_packages`.

On other OS families all tasks are skipped without an error.

The role only installs snaps, it does not remove them. Snaps that require
classic confinement (for example `code`) are not supported.

## Supported platforms

- Debian: Bullseye, Bookworm
- Ubuntu: Jammy, Noble

## Requirements

- Ansible 2.15 or newer
- `become` privileges
- the `community.general` collection for the `snap` module

The collection is listed in `meta/requirements.yml`. Installing the role does
not install it, so add it to your `requirements.yml` or install it separately:

```bash
ansible-galaxy collection install community.general
```

## Example `requirements.yml` for Ansible site

```yaml
---
roles:
  - name: ansible-suite.snap_packages
    src: git+https://github.com/ansible-suite/ansible-role-snap_packages.git

collections:
  - name: community.general
```

Install both with `ansible-galaxy install -r requirements.yml`.

## Example playbook

```yaml
---
- name: Install Snap packages
  hosts: workstations
  become: true
  roles:
    - role: ansible-suite.snap_packages
      vars:
        snap_packages:
          - postman
          - vlc
```


## Default variables

#### snap_packages
**List**. Names of the Snap packages to install.

``` yml
snap_packages: []
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

The following rules apply to `defaults/main.yml` and `vars/`:
- Code comments must be in English.
- Give every variable its own block, the easiest approach is to copy
  an existing variable block.
- Write documentation in the comment above the variable. Manually maintained
  sections of the README are in `docs/` (`00`–`02`, `70`–`80`).

## License

[MIT](LICENSE)


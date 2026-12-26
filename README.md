# ansible-role-openlitespeed

An Ansible role for installing and configuring the [OpenLiteSpeed](https://openlitespeed.org/) web server — an open source, event-driven alternative to Apache, built for high performance under load.

## What it does

1. Adds the official LiteSpeed repository via the universal bootstrap script (`repo.litespeed.sh`), which auto-detects the OS family.
2. Installs `openlitespeed` and, optionally, LSPHP packages.
3. Configures the default HTTP listener and the WebAdmin listener from Ansible variables while preserving existing bind addresses and other listener settings.
4. Controls WebAdmin Console availability and restricts access to an explicit IP/CIDR allowlist.
5. Sets an optional WebAdmin password without exposing it in Ansible output, and protects credential files with restrictive permissions.
6. Validates the OpenLiteSpeed configuration, enables and starts the `lshttpd` systemd service, and waits for both listeners.

## Requirements

- Ansible >= 2.14
- Target OS: Ubuntu 22.04/24.04, Debian 11/12, RHEL/Rocky/Alma 8/9 (systemd)
- Internet access on the target host (to install the package)
- OpenLiteSpeed >= 1.9.4 for native WebAdmin enable/disable and IP allowlist management

**Not supported:** openSUSE / SUSE — it is not in OpenLiteSpeed's supported repository-install list, and the repository bootstrap script is built for apt/yum-based systems.

## Role Variables

See the full list with defaults in [`defaults/main.yml`](defaults/main.yml).

| Variable | Default | Description |
|---|---:|---|
| `openlitespeed_admin_user` | `admin` | WebAdmin Console username |
| `openlitespeed_admin_password` | `""` | Optional WebAdmin password. Empty leaves package-generated credentials unchanged. A supplied password must be at least 12 characters. |
| `openlitespeed_webadmin_enabled` | `false` | Whether to enable the WebAdmin Console. Disabled by default. |
| `openlitespeed_webadmin_allowed_ips` | `[]` | Required IP addresses/CIDRs when WebAdmin is enabled. Empty allowlists are rejected to prevent accidentally allowing every IP. |
| `openlitespeed_php_packages` | `[]` | LSPHP packages to install, e.g. `['lsphp84']` |
| `openlitespeed_service_name` | `lshttpd` | systemd service name |
| `openlitespeed_http_port` | `8088` | Default HTTP listener port |
| `openlitespeed_http_wait_host` | `127.0.0.1` | Address used by the role to check the HTTP listener |
| `openlitespeed_admin_port` | `7080` | WebAdmin Console port |
| `openlitespeed_admin_wait_host` | `127.0.0.1` | Address used by the role to check the WebAdmin listener |
| `openlitespeed_repo_install_url` | `https://repo.litespeed.sh` | Official repository bootstrap URL |

## WebAdmin Security

Starting with OpenLiteSpeed 1.9.4, the WebAdmin Console is disabled unless `/usr/local/lsws/admin/conf/enable_webadmin` exists. This role manages that file:

- With `openlitespeed_webadmin_enabled: false` (default), the role removes the file and disables the WebAdmin Console.
- To enable WebAdmin, set `openlitespeed_webadmin_enabled: true` and provide one or more IP addresses/CIDRs in `openlitespeed_webadmin_allowed_ips`.
- An empty allowlist is deliberately rejected. In OpenLiteSpeed, an empty `enable_webadmin` file allows access from any IP.
- Clients outside the allowlist receive HTTP `403 Forbidden`.

Example:

```yaml
openlitespeed_webadmin_enabled: true
openlitespeed_webadmin_allowed_ips:
  - 192.0.2.10/32
  - 2001:db8:1234::/48
```

Replace the documentation-only addresses above with the actual administrator IPs or networks. This setting controls WebAdmin application access; it does not configure the host firewall or close the TCP listener. Restrict the WebAdmin port in the firewall/security group as an additional layer.

The role protects credential files as follows:

- `/usr/local/lsws/adminpasswd`: `root:root`, mode `0600`.
- `/usr/local/lsws/admin/conf/htpasswd`: `lsadm:lsadm`, mode `0600` so the WebAdmin process can read it.
- `/usr/local/lsws/admin/conf/.ansible_managed_password`: `root:root`, mode `0600`.

A supplied `openlitespeed_admin_password` is applied once. A marker prevents subsequent role runs from overwriting a password changed manually through WebAdmin. To intentionally apply a new Ansible-managed password, remove `/usr/local/lsws/admin/conf/.ansible_managed_password` before the next role run and update the vaulted variable.

Store production passwords in Ansible Vault rather than in plaintext inventory files.

## Example Playbook

```yaml
- hosts: web_servers
  become: true
  vars:
    openlitespeed_admin_password: "{{ vault_openlitespeed_admin_password }}"
    openlitespeed_webadmin_enabled: true
    openlitespeed_webadmin_allowed_ips:
      - "192.0.2.10/32"  # Replace with your administrator's public IP.
  roles:
    - role: halif.openlitespeed
      vars:
        openlitespeed_php_packages:
          - lsphp84
          - lsphp84-common
          - lsphp84-mysql
```

After the role runs:

- The default demo site is at `http://<server-ip>:8088`.
- The WebAdmin Console is at `https://<server-ip>:7080` only when explicitly enabled and the client IP is allowlisted.
- If `openlitespeed_admin_password` is empty, the package-generated credentials are left unchanged. The generated password file is readable only by `root`.

## Testing

The role is tested with [Molecule](https://molecule.readthedocs.io/) on Ubuntu 22.04 and Rocky Linux 9. The scenario uses non-default listener ports and verifies WebAdmin allowlisting, successful and unsuccessful login attempts, credential-file permissions, HTTP response and service state.

```bash
pip install ansible molecule "molecule-plugins[docker]" docker
molecule test
```

## License

MIT

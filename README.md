# ansible-role-openlitespeed

An Ansible role for installing and configuring the
[OpenLiteSpeed](https://openlitespeed.org/) web server.

The role installs OpenLiteSpeed from the official LiteSpeed repository,
configures HTTP and WebAdmin listeners, manages WebAdmin access controls,
and protects administrator credentials.

## Features

1. Installs OpenLiteSpeed using the official LiteSpeed repository.
2. Optionally installs LSPHP packages.
3. Configures HTTP and WebAdmin listener ports while preserving existing
   bind addresses and other listener settings.
4. Validates the OpenLiteSpeed configuration syntax.
5. Enables and starts the systemd service.
6. Uses the appropriate systemd service name:
   - `lshttpd` on Ubuntu and RHEL-compatible distributions.
   - `lsws` on Debian.
7. Enables or disables the WebAdmin Console.
8. Restricts WebAdmin access using an explicit IP/CIDR allowlist.
9. Configures the WebAdmin password once and preserves subsequent manual
   password changes.
10. Applies restrictive permissions to administrator credential files.

## Requirements

- Ansible >= 2.14.
- A systemd-based target system.
- Internet access from the target host to download packages and the
  LiteSpeed repository bootstrap script.
- OpenLiteSpeed >= 1.9.4 for WebAdmin enable/disable and IP allowlist
  management.

### Supported platforms

The role metadata declares support for:

- Ubuntu 22.04 and 24.04.
- Debian 11 and 12.
- RHEL-compatible distributions, versions 8 and 9
  (including Rocky Linux and AlmaLinux).

The current GitHub Actions Molecule matrix tests:

- Ubuntu 22.04
- Ubuntu 24.04
- Debian 12
- Rocky Linux 8
- Rocky Linux 9

Debian 11 is declared in the role metadata but is not currently included
in the automated Molecule matrix.

openSUSE and SUSE Linux Enterprise are not currently supported.

## Installation

Install the role from Ansible Galaxy:

```bash
ansible-galaxy role install halif.openlitespeed
```

## Role Variables

See [`defaults/main.yml`](defaults/main.yml) for the complete list
of default values.

| Variable | Default | Description |
|---|---|---|
| `openlitespeed_admin_user` | `admin` | WebAdmin Console username. |
| `openlitespeed_admin_password` | `""` | Optional WebAdmin password. Empty leaves package-generated credentials unchanged. A supplied password must contain at least 12 characters. |
| `openlitespeed_webadmin_enabled` | `false` | Enables the WebAdmin Console. Disabled by default. |
| `openlitespeed_webadmin_allowed_ips` | `[]` | List of allowed IP addresses or CIDR networks. Required when WebAdmin is enabled. |
| `openlitespeed_php_packages` | `[]` | Optional LSPHP packages, for example `lsphp84`. |
| `openlitespeed_service_name` | `lshttpd` | systemd service name for non-Debian systems. |
| `openlitespeed_service_name_debian` | `lsws` | systemd service name used on Debian. |
| `openlitespeed_http_port` | `8088` | HTTP listener port. |
| `openlitespeed_http_wait_host` | `127.0.0.1` | Address used to check the HTTP listener. |
| `openlitespeed_admin_port` | `7080` | WebAdmin listener port. |
| `openlitespeed_admin_wait_host` | `127.0.0.1` | Address used to check the WebAdmin listener. |
| `openlitespeed_repo_install_url` | `https://repo.litespeed.sh` | Official LiteSpeed repository bootstrap URL. |

The role selects the systemd service name based on the target distribution.
On Debian, `openlitespeed_service_name_debian` is used. On other supported
distributions, `openlitespeed_service_name` is used.

## WebAdmin Security

The WebAdmin Console is disabled by default.

Starting with OpenLiteSpeed 1.9.4, WebAdmin access is controlled through
the following file:

```text
/usr/local/lsws/admin/conf/enable_webadmin
```

The role manages this file automatically.

- When `openlitespeed_webadmin_enabled` is `false`, the role removes the
  file and disables the WebAdmin Console.
- When enabled, the role creates the file using the configured IP/CIDR
  allowlist.
- An empty allowlist is rejected.
- Requests from clients outside the allowlist receive HTTP `403 Forbidden`.

Example:

```yaml
openlitespeed_webadmin_enabled: true

openlitespeed_webadmin_allowed_ips:
  - "192.0.2.10/32"
  - "2001:db8:1234::/48"
```

Replace the documentation-only addresses with the actual administrator
IP addresses or networks.

**Important:** The allowlist controls access to the WebAdmin application.
It does not configure the host firewall or security groups. Restrict
access to the WebAdmin port at the network level as an additional
security measure.

### Credential file permissions

The role applies the following ownership and permissions:

| File | Owner | Mode |
|---|---|---|
| `/usr/local/lsws/adminpasswd` | `root:root` | `0600` |
| `/usr/local/lsws/admin/conf/htpasswd` | `lsadm:lsadm` | `0600` |
| `/usr/local/lsws/admin/conf/.ansible_managed_password` | `root:root` | `0600` |

### Password management

When `openlitespeed_admin_password` is provided, the role applies it once.

A marker file prevents subsequent role runs from overwriting a password
that has been changed manually through WebAdmin.

To intentionally apply a new Ansible-managed password:

1. Update the password stored in Ansible Vault.
2. Remove the marker file:

   ```text
   /usr/local/lsws/admin/conf/.ansible_managed_password
   ```

3. Run the role again.

The password-setting task does not expose the password in Ansible output.

Store production passwords in Ansible Vault rather than in plaintext
inventory files.

## Example Playbook

```yaml
---
- name: Deploy OpenLiteSpeed
  hosts: web_servers
  become: true

  vars:
    openlitespeed_admin_password: "{{ vault_openlitespeed_admin_password }}"

    openlitespeed_webadmin_enabled: true
    openlitespeed_webadmin_allowed_ips:
      - "192.0.2.10/32"

    openlitespeed_php_packages:
      - lsphp84
      - lsphp84-common
      - lsphp84-mysql

  roles:
    - role: halif.openlitespeed
```

## Default Ports

Unless overridden, the role configures:

| Service | Port |
|---|---:|
| HTTP listener | `8088` |
| WebAdmin listener | `7080` |

After a successful run:

- The default Example website is available at
  `http://<server-ip>:8088`.
- The WebAdmin Console is available at
  `https://<server-ip>:7080` only when explicitly enabled and the
  connecting client is allowed by the IP/CIDR allowlist.

The role does not configure the host firewall.

## Testing

The role uses [Molecule](https://molecule.readthedocs.io/) with the Docker
driver.

The GitHub Actions workflow runs separate jobs for:

- Ubuntu 22.04
- Ubuntu 24.04
- Debian 12
- Rocky Linux 8
- Rocky Linux 9

A separate Lint job runs `yamllint` and `ansible-lint`.

The Molecule scenario verifies:

- OpenLiteSpeed installation and executable server binary.
- systemd service state and boot enablement.
- OpenLiteSpeed configuration syntax.
- HTTP and WebAdmin listener ports.
- HTTP response.
- WebAdmin IP allowlist enforcement.
- Successful and unsuccessful WebAdmin authentication.
- Credential file ownership and permissions.
- Idempotency.
- Recovery from manual listener configuration drift.
- Preservation of manually rotated WebAdmin passwords.

### Running Molecule locally

Requirements:

- Python and pip.
- Docker Engine running.
- Ansible.
- Molecule with the Docker driver.

Install the test dependencies:

```bash
pip install ansible molecule "molecule-plugins[docker]" docker
```

Run the default Molecule scenario:

```bash
molecule test
```

By default, the Molecule configuration selects the Ubuntu 22.04 test
image. The GitHub Actions workflow overrides the platform and image
through environment variables for each operating system.

## License

MIT

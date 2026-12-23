# ansible-role-openlitespeed

Ansible role for installing and configuring the [OpenLiteSpeed](https://openlitespeed.org/) web server — an open source, event-driven alternative to Apache, built for high performance under load.

## What it does

1. Adds the official LiteSpeed repository via the universal bootstrap script (`repo.litespeed.sh`), which auto-detects the OS family.
2. Installs `openlitespeed` and, optionally, LSPHP packages.
3. Configures the default HTTP listener and the WebAdmin listener from Ansible variables.
4. Validates the OpenLiteSpeed configuration, enables and starts the `lshttpd` systemd service, and waits for both listeners.
5. Optionally sets a known WebAdmin Console password (instead of the randomly generated one the package creates by default).

## Requirements

- Ansible >= 2.14
- Target OS: Ubuntu 22.04/24.04, Debian 11/12, RHEL/Rocky/Alma 8/9 (systemd)
- Internet access on the target host (to install the package)

Not supported: openSUSE / SUSE — it is not in OpenLiteSpeed's official list of supported distributions, and the repository bootstrap script is built for apt/yum-based systems only.

## Role Variables

See the full list with defaults in [`defaults/main.yml`](defaults/main.yml).

| Variable | Default | Description |
|---|---|---|
| `openlitespeed_admin_user` | `admin` | WebAdmin Console username |
| `openlitespeed_admin_password` | `""` | WebAdmin Console password (empty = leave auto-generated) |
| `openlitespeed_php_packages` | `[]` | LSPHP packages to install, e.g. `['lsphp84']` |
| `openlitespeed_service_name` | `lshttpd` | systemd service name |
| `openlitespeed_http_port` | `8088` | Default HTTP listener port |
| `openlitespeed_http_wait_host` | `127.0.0.1` | Address used by the role to check the HTTP listener; change when it binds to a specific interface |
| `openlitespeed_admin_port` | `7080` | WebAdmin Console port |
| `openlitespeed_admin_wait_host` | `127.0.0.1` | Address used by the role to check the WebAdmin listener; change when it binds to a specific interface |

The role changes only the port portion of the `Default` HTTP listener and `adminListener` WebAdmin listener address directives. Existing bind addresses and all other OpenLiteSpeed configuration sections are preserved. A configuration syntax check is run before the service is restarted. When either listener is bound to a specific interface rather than all interfaces, set the corresponding `*_wait_host` variable to an address reachable on that interface.

## Example Playbook

```yaml
- hosts: web_servers
  become: true
  roles:
    - role: halif.openlitespeed
      vars:
        openlitespeed_admin_password: "change-me"
        openlitespeed_http_port: 8088
        openlitespeed_admin_port: 7080
        openlitespeed_php_packages:
          - lsphp84
          - lsphp84-common
          - lsphp84-mysql
```

After the role runs:

- The default demo site is at `http://<server-ip>:8088`
- The WebAdmin Console is at `https://<server-ip>:7080`

If you don't set `openlitespeed_admin_password`, the package generates a random one on first install, stored in `/usr/local/lsws/adminpasswd` (readable only by `root`). The role never overwrites an existing password on later runs (see `tasks/admin.yml`) — so changing it through the web UI afterward is safe from being silently reverted.

## Testing

The role is tested with [Molecule](https://molecule.readthedocs.io/) on Ubuntu 22.04 and Rocky Linux 9. The scenario uses non-default listener ports to verify that the role updates the actual OpenLiteSpeed configuration:

```bash
pip install ansible molecule "molecule-plugins[docker]" docker
molecule test
```

## License

MIT

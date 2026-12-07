# Zabbix Agent Ansible role

Installs and configures the classic Zabbix Agent (`zabbix-agent`) from the Zabbix
6.0 repository on Ubuntu 20.04 (Focal) and 22.04 (Jammy).

## Requirements

- `ansible-core` 2.19 or later, with support for the target's Python version. CI
  uses 2.19 on both releases; Ubuntu 20.04 ships Python 3.8.
- Gathered Ansible facts and privilege escalation on the target.
- Standard Ubuntu APT sources, `python3-apt`, `ca-certificates`, `xz-utils`, and
  network access to the configured APT repositories.

## Example

Place the role in `roles/zabbix_agent` or another directory on the Ansible role
search path:

```yaml
---
- name: Deploy Zabbix Agent
  hosts: monitored
  become: true
  roles:
    - role: zabbix_agent
      vars:
        zabbix_passive_servers:
          - "192.0.2.10"
        zabbix_active_servers:
          - "zabbix-proxy.example.net:10051"
        zabbix_hostname: "{{ inventory_hostname }}"
```

For active checks, `zabbix_hostname` must match the host name configured in
Zabbix, including case.

## Role variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `zabbix_servers` | `[zabbix, zabbix-proxy]` | Legacy fallback for either list below when that list is unset. Set real addresses in inventory. |
| `zabbix_passive_servers` | `zabbix_servers` | Allowed sources for inbound passive checks (`Server`): addresses, CIDR ranges, or DNS names. Set `[]` for active-only mode. |
| `zabbix_active_servers` | `zabbix_servers` | Destination servers or proxies for outbound active checks (`ServerActive`). Set `[]` for passive-only mode. |
| `zabbix_hostname` | Hostname from Ansible facts | Agent identity in Zabbix. |
| `zabbix_version` | `6.0` | Repository branch. Only the 6.0 package layout is tested. |
| `zabbix_ubuntu_release` | Ubuntu release from Ansible facts, prefixed with `ubuntu` | Release suffix in the repository bootstrap package name. |
| `zabbix_repo_deb_url` | Official `zabbix-release_latest_6.0` package for the target release | Repository bootstrap package. Override with a pinned package URL or a mirror. |
| `zabbix_apt_cache_valid_time` | `3600` | Cache lifetime in seconds on already provisioned hosts. |
| `zabbix_agent_conf` | `/etc/zabbix/zabbix_agentd.conf` | Existing config to manage. If overridden, make sure the service reads that file. |
| `zabbix_agent_validate_command` | `/usr/sbin/zabbix_agentd -c %s -t agent.ping` | Validates the proposed config using the installed binary. `%s` is the candidate path. |
| `zabbix_service_name` | `zabbix-agent` | Service to enable, start, and restart on config changes. |
| `zabbix_dir`, `zabbix_user`, `zabbix_group`, `zabbix_dir_mode` | `/var/lib/zabbix`, `zabbix`, `zabbix`, `0755` | Directory path, ownership, and permissions. |

Use at least one non-empty server list. See the [Zabbix 6.0 agent reference][config]
for the supported address and HA formats.

Changing the repository branch or bootstrap package does not upgrade an already
installed agent. The role installs the `zabbix-agent` package only if it is
absent; manage planned version changes through your package upgrade process.

The role replaces `Server`, `ServerActive`, and `Hostname` in the main config
and keeps other directives and `Include` entries. The role's block is placed
after local settings and includes. In active-only mode it adds `StartAgents=0`;
re-enabling the passive server list restores any pre-existing `StartAgents`
setting, which must be nonzero to accept passive checks. Zabbix 6.0's `-t`
command checks configuration parsing; listener, runtime, and connectivity
checks still depend on starting the service.

## Tags

`zabbix` runs the whole role. `install` installs the repository and agent
without starting the agent during package installation; `directory`,
`configure`, and `service` can be run separately after package installation.
`configure` restarts the service if the validated configuration changes.
Use `--check` on an already provisioned host, where the config and service
from the agent package are available.

[config]: https://www.zabbix.com/documentation/6.0/en/manual/appendix/config/zabbix_agentd

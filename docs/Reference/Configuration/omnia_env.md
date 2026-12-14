# omnia.env

`omnia.env` is the shared environment configuration used by `omnia.sh`, module
initialization scripts, and Ansible playbooks. Edit `src/main/omnia.env` before
the first OIM setup. After installation, `/etc/omnia/omnia.env` is authoritative
and is preserved by subsequent setup runs.

## Location

```text
Source:    src/main/omnia.env
Installed: /etc/omnia/omnia.env
```

Source the installed environment before running Omnia commands directly:

```bash
set -a
source /etc/omnia/omnia.env
set +a
```

For normal changes after setup, edit `/etc/omnia/omnia.env`. To intentionally
replace the installed environment with the source template, run
`./omnia.sh --setup-venv --force-env`.

## Variables

| Variable | Requirement | Source value | Purpose |
|---|---|---|---|
| `SYSTEM_ADMIN_NIC_IPV4` | Required | `172.16.107.254` | OIM admin-network IPv4 address used by platform services. |
| `SYSTEM_ADMIN_NIC_IPV6` | Optional | Commented out | OIM admin-network IPv6 address. Leave it empty or absent for an IPv4-only OIM. Set it to enable dual-stack. See [Dual-stack (IPv6) settings](#dual-stack-ipv6-settings). |
| `OMNIA_DATA_PATH` | Optional | `/opt/omnia` | Root for persistent module data. |
| `OMNIA_PROJECT_NAME` | Optional | `project_default` | Selects each module's input and output project directory. |
| `SYSTEM_HOSTNAME` | Optional | `oim` | Short hostname of the OIM host. |
| `SYSTEM_DOMAIN_NAME` | Optional | `omnia.cluster` | Domain name of the OIM host. |
| `SYSTEM_OIM_HOSTNAME` | Derived | Not in the file | OIM name in the form `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>`. Omnia derives and exports it. Do not set it. |
| `OMNIA_VENV_PATH` | Optional | `/opt/omnia/venv` | Shared Python virtual environment created during setup. |
| `OMNIA_VERSION` | Optional | `2.3.0.0` | Omnia release version. |
| `CATALOG_FILE_PATH` | Optional | `${OMNIA_DATA_PATH}/catalog/catalog_rhel.json` | Shared catalog path consumed by catalog-aware modules. |

All domain data paths derive from `OMNIA_DATA_PATH`:

```text
${OMNIA_DATA_PATH}/repo_manager
${OMNIA_DATA_PATH}/image_build_manager
${OMNIA_DATA_PATH}/discovery
${OMNIA_DATA_PATH}/orchestrator
${OMNIA_DATA_PATH}/telemetry
${OMNIA_DATA_PATH}/build_stream
${OMNIA_DATA_PATH}/utils
```

For an existing deployment that stores domain data outside the common
hierarchy, move that data beneath the corresponding domain directory before
running that domain. Changing `OMNIA_DATA_PATH` changes the common data root
for every domain.

For an existing deployment that stores Telemetry data outside the common
hierarchy, move that data into `${OMNIA_DATA_PATH}/telemetry` before running
Telemetry.

Do not add credentials to `omnia.env`; module credential playbooks create their
own encrypted credential files.

## Dual-stack (IPv6) settings

Set `SYSTEM_ADMIN_NIC_IPV6` to run the OIM as a dual-stack host. Without it, the OIM runs IPv4 only. Omnia does not assign the address. Assign it to the admin network interface before you run setup.

```bash title="File: /etc/omnia/omnia.env"
SYSTEM_ADMIN_NIC_IPV4=172.16.107.254
SYSTEM_ADMIN_NIC_IPV6=fd00:41:13::150
SYSTEM_HOSTNAME=oim
SYSTEM_DOMAIN_NAME=omnia.cluster
```

### IPv6 address rules

Setup validates the value before it changes the OIM. Use a global unicast or unique-local address. The following rules apply:

| Rule | Behavior |
|---|---|
| Syntax | The value must be a valid IPv6 address. |
| Rejected addresses | Setup rejects link-local, loopback, multicast, unspecified, IPv4-mapped, and reserved addresses. |
| Canonical form | Omnia converts the value to the compressed, lowercase form (RFC 5952) and exports that form. |
| Interface | The address must be assigned to the interface that holds `SYSTEM_ADMIN_NIC_IPV4`. |
| Subnet overlap | The /64 network of the address must not overlap the Podman IPv6 subnet `fd00:88::/64`. |

Each error names `SYSTEM_ADMIN_NIC_IPV6` and the value. For the messages and fixes, see [Set up the OIM](../../HowTo/main/setup_oim.md#troubleshooting).

### OIM name

Omnia sets `SYSTEM_OIM_HOSTNAME` to `<SYSTEM_HOSTNAME>.<SYSTEM_DOMAIN_NAME>` on every run, with or without an IPv6 address. A value in `omnia.env` is replaced. Setup fails when the name is longer than 253 characters, contains an empty label, or contains an invalid label. A valid label has 1 to 63 letters, digits, or hyphens, and starts and ends with a letter or digit (RFC 1123).

### Managed hosts entries

Setup writes managed lines to `/etc/hosts` so that the OIM resolves its own name. Each managed line ends with the marker `# Omnia OIM dual-stack hostname`:

```text
<admin_ipv4>  <oim_name> <short_hostname>  # Omnia OIM dual-stack hostname
<admin_ipv6>  <oim_name> <short_hostname>  # Omnia OIM dual-stack hostname
```

Setup writes the IPv6 line only when `SYSTEM_ADMIN_NIC_IPV6` is set. The following rules apply:

- Setup removes every line that contains the marker and writes the managed lines again. A rerun does not duplicate them, and removing the IPv6 value removes the IPv6 line.
- Setup keeps an unmarked line that maps the OIM name to the declared IPv4 or IPv6 address. Setup does not add the matching managed line.
- Setup stops when an unmarked line maps the OIM name to any other address. The error names each line, and setup does not change `/etc/hosts`.

### Podman IPv6 subnet

The OIM uses the fixed Podman IPv6 subnet `fd00:88::/64`. No setting changes it. When `SYSTEM_ADMIN_NIC_IPV6` is set and the default Podman network has no IPv6, setup asks `Enable IPv6 on the default Podman network? [y/N]`.

Enter `y` to add the subnet to `/etc/containers/networks/podman.json`. Setup keeps the IPv4 subnet, enables IPv6 on the network, and creates the file when it does not exist. Any other answer, or no input, skips the change. The setup summary then shows `Podman IPv6: not enabled (operator declined)`.

Setup does not remove the subnet when you remove the IPv6 value. Remove it manually. For more information, see [Enable or disable dual-stack](../../HowTo/main/configure_environment.md#enable-or-disable-dual-stack-optional).

### Exported values

Omnia exports `SYSTEM_OIM_HOSTNAME`, `SYSTEM_ADMIN_NIC_IPV4`, and `SYSTEM_ADMIN_NIC_IPV6` to Omnia commands. `SYSTEM_ADMIN_NIC_IPV6` is empty when you do not set it. The `omnia-cli` command validates the IPv6 value on every run and stops when the value is not valid.

## Related configuration

- [Repository Manager configuration](repo_manager_config.md)
- [Image Build configuration](image_build_manager_config.md)
- [Orchestrator configuration](orchestrator_config.md)

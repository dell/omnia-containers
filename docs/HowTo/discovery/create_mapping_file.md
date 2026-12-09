# Create a mapping file

## Overview

Orchestrator provisions nodes from `pxe_mapping_file.csv`. Each row identifies
a node, its physical group, functional role, hostname, and network interfaces.

The mapping is an Orchestrator-owned input. Create it in either of these ways:

- Run Discovery against OME or directly against iDRACs (Magellan), review its
  generated `bmc_pxe_mapping_file.csv`, and copy the reviewed file to
  Orchestrator.
- Collect the node information and create the Orchestrator input directly.
  This manual method does not run Discovery.

## Prerequisites

- Complete [OIM setup](../main/setup_oim.md).
- Collect the service tag, admin/PXE NIC MAC and IP, and any BMC and
  InfiniBand information required for each target node.
- Plan the functional-group and physical-group assignments.
- Ensure that an image exists for every functional group that Orchestrator
  will provision.

## Create the file manually

Create the file at the project-scoped Orchestrator input path:

```text
$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/pxe_mapping_file.csv
```

Source `/etc/profile.d/omnia-env.sh` before resolving the path. The
Orchestrator data root is `$OMNIA_DATA_PATH/orchestrator`. To use another
absolute mapping-file path, set `pxe_mapping_file_path` in the project-scoped
`orchestrator_config.yml`.

Use the following header and retain all columns, including optional columns:

```text
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
```

| Column | Required | Description |
| --- | --- | --- |
| `FUNCTIONAL_GROUP_NAME` | Yes | Supported role name ending in `_x86_64` or `_aarch64`. Every role starting with `service_kube_`, `slurm_`, `login_node_`, `login_compiler_node_` or `os_` must use the version-qualified form `<role>_<os>_<major>_<minor>_<arch>` from the selected catalog. Example: `slurm_control_node_rhel_10_2_x86_64`. |
| `GROUP_NAME` | Yes | Scalable Unit or logical group identifier. |
| `SERVICE_TAG` | No | Dell server service tag. When supplied, it must be alphanumeric and unique. Leave it empty when the inventory does not provide a service tag. |
| `PARENT_SERVICE_TAG` | No | Optional parent-node service tag. Orchestrator does not require this value or validate it against `GROUP_NAME`. |
| `HOSTNAME` | Yes | Unique node hostname without a domain suffix. |
| `ADMIN_MAC` | Yes | Unique MAC address of the PXE NIC on the admin network. |
| `ADMIN_IP` | Yes | Unique static IPv4 address in a configured admin subnet. |
| `BMC_MAC` | No | MAC address of the BMC/iDRAC interface. |
| `BMC_IP` | No | Static IPv4 address of the BMC/iDRAC interface. |
| `IB_NIC_NAME` | No | InfiniBand NIC FQDD, such as `InfiniBand.Slot.7-1`. |
| `IB_IPV4` | No | Static InfiniBand IPv4 address. Leave empty when no InfiniBand IPv4 is used. |
| `IB_IPV6` | No | Static InfiniBand IPv6 address. Leave empty when no InfiniBand IPv6 is used. |
| `XNAME` | No | Location-based node identifier. When present, Orchestrator uses it for node identity. Discovery derives it from physical location; operators may also set it manually. Format: `x<cabinet>c<chassis 0-7>s<slot>b<bmc>n0`. |

Orchestrator accepts the mapping with or without the optional trailing `XNAME`
column. When you create the file manually, the column is optional. Discovery
always writes it. To include it, append `XNAME` as the 13th column:

```text
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6,XNAME
```

In Omnia 2.3, Discovery uses functional group names directly from OME static
groups. OME static groups must follow the version-qualified pattern:

```text
<prefix>_rhel_<major>_<minor>_<arch>
```

Discovery generates these version-qualified role-and-architecture names when
OME static groups follow the pattern:

- `service_kube_control_plane_rhel_10_0_x86_64`
- `service_kube_node_rhel_10_0_x86_64`
- `login_node_rhel_10_0_x86_64`
- `login_node_rhel_10_0_aarch64`
- `login_compiler_node_rhel_10_0_x86_64`
- `login_compiler_node_rhel_10_0_aarch64`
- `slurm_control_node_rhel_10_0_x86_64`
- `slurm_node_rhel_10_0_x86_64`
- `slurm_node_rhel_10_0_aarch64`
- `os_rhel_10_0_x86_64`
- `os_rhel_10_0_aarch64`

Ensure OME static groups follow the Omnia 2.3 pattern and match the functional
groups defined in the catalog used by Orchestrator. For RHEL 10.2, use the
corresponding version (e.g., `slurm_node_rhel_10_2_x86_64`). Use the same minor
version for all Kubernetes rows.

The default hybrid catalog uses RHEL 10.2 for x86_64 roles and RHEL 10.0 for
aarch64 roles:

- `os_rhel_10_2_x86_64` (`os_rhel_10_0_x86_64` is also available as an option)
- `slurm_control_node_rhel_10_2_x86_64`
- `login_node_rhel_10_2_x86_64`
- `service_kube_control_plane_rhel_10_2_x86_64`
- `service_kube_node_rhel_10_2_x86_64`
- `os_rhel_10_0_aarch64`
- `slurm_node_rhel_10_0_aarch64`
- `login_compiler_node_rhel_10_0_aarch64`

The source templates also support `login_node_rhel_10_0_aarch64`,
`login_compiler_node_rhel_10_0_x86_64`, and `slurm_node_rhel_10_0_x86_64` roles.
To select one of those role-and-architecture combinations, use a catalog that
defines it and build the corresponding image before provisioning.

For all roles, Orchestrator input must use the version-qualified form that
matches the active catalog. Other catalog variants can use different
operating-system and version segments. Confirm that Image Build Manager
produced an image for every selected role and architecture.

## Sample x86_64 mapping for a custom catalog (e.g., `src/main/samples/catalogs/rhel/10.2/slurm_service_k8s_x86_64.json`)

This sample illustrates the source-supported x86_64 roles. The active catalog
must define every listed role-and-architecture combination; the shipped
default catalog does not include x86_64 Slurm compute or compiler-login
layers.

```csv title="File: $OMNIA_DATA_PATH/orchestrator/input/<OMNIA_PROJECT_NAME>/pxe_mapping_file.csv"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100
service_kube_node_rhel_10_2_x86_64,grp2,ABFL82,,nid002,02:00:00:00:01:02,172.16.107.56,02:00:00:00:02:02,172.17.107.56,,,
slurm_node_rhel_10_2_x86_64,grp1,ABCD34,,nid003,02:00:00:00:01:03,172.16.107.43,02:00:00:00:02:03,172.17.107.43,InfiniBand.Slot.7-1,192.168.0.101,fd00:1b::101
login_compiler_node_rhel_10_2_x86_64,grp8,ABCD78,,nid004,02:00:00:00:01:04,172.16.107.41,02:00:00:00:02:04,172.17.107.41,InfiniBand.Slot.7-1,192.168.0.103,fd00:1b::103
service_kube_control_plane_rhel_10_2_x86_64,grp3,ABFG79,,nid005,02:00:00:00:01:05,172.16.107.53,02:00:00:00:02:05,172.17.107.53,,,
os_rhel_10_2_x86_64,grp6,ABEF56,,nid006,02:00:00:00:01:06,172.16.107.60,02:00:00:00:02:06,172.17.107.60,,,
```

This sample uses the `rhel/10.2/slurm_service_k8s_x86_64.json` catalog. If
using a different catalog, adjust the version numbers to match.

## Sample default mixed-architecture mapping

The following sample uses only role-and-architecture combinations supplied by
the default hybrid catalog (RHEL 10.2 for x86_64 roles, RHEL 10.0 for aarch64 roles).

```csv title="File: $OMNIA_DATA_PATH/orchestrator/input/<OMNIA_PROJECT_NAME>/pxe_mapping_file.csv"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:11:01,172.16.107.52,02:00:00:00:12:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100
service_kube_node_rhel_10_2_x86_64,grp2,ABFL82,,nid002,02:00:00:00:11:02,172.16.107.56,02:00:00:00:12:02,172.17.107.56,,,
slurm_node_rhel_10_0_aarch64,grp1,ABCD34,,nid003,02:00:00:00:11:03,172.16.107.43,02:00:00:00:12:03,172.17.107.43,InfiniBand.Slot.7-2,192.168.0.101,fd00:1b::101
login_compiler_node_rhel_10_0_aarch64,grp8,ABCD78,,nid004,02:00:00:00:11:04,172.16.107.41,02:00:00:00:12:04,172.17.107.41,InfiniBand.PCIe.Slot.8-1,192.168.0.103,fd00:1b::103
login_node_rhel_10_2_x86_64,grp9,ABFG78,,nid005,02:00:00:00:11:05,172.16.107.42,02:00:00:00:12:05,172.17.107.42,NIC.InfiniBand.1-1,192.168.0.104,fd00:1b::104
service_kube_control_plane_rhel_10_2_x86_64,grp3,ABFG79,,nid006,02:00:00:00:11:06,172.16.107.53,02:00:00:00:12:06,172.17.107.53,,,
os_rhel_10_0_aarch64,grp7,ABEF78,,nid007,02:00:00:00:11:07,172.16.107.61,02:00:00:00:12:07,172.17.107.61,,,
```

## Hostname format examples

### Default (dns_enabled: true)

By default, Cluster DNS is enabled and requires the `nidNNN` format (three-digit
suffix from `nid001` through `nid999`):

```csv title="Example: Cluster DNS enabled (default)"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,nid001,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100
slurm_node_rhel_10_2_x86_64,grp1,ABCD34,,nid002,02:00:00:00:01:02,172.16.107.43,02:00:00:00:02:02,172.17.107.43,InfiniBand.Slot.7-1,192.168.0.101,fd00:1b::101
login_node_rhel_10_2_x86_64,grp2,ABCD56,,nid003,02:00:00:00:01:03,172.16.107.41,02:00:00:00:02:03,172.17.107.41,,,
```

### Custom hostnames (dns_enabled: false)

To use custom descriptive hostnames, set `dns_enabled: false` in
`orchestrator_config.yml`:

```csv title="Example: Cluster DNS disabled (custom hostnames)"
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IPV4,IB_IPV6
slurm_control_node_rhel_10_2_x86_64,grp0,ABCD12,,slurm-ctrl-01,02:00:00:00:01:01,172.16.107.52,02:00:00:00:02:01,172.17.107.52,InfiniBand.Slot.7-1,192.168.0.100,fd00:1b::100
slurm_node_rhel_10_2_x86_64,grp1,ABCD34,,slurm-gpu-01,02:00:00:00:01:02,172.16.107.43,02:00:00:00:02:02,172.17.107.43,InfiniBand.Slot.7-1,192.168.0.101,fd00:1b::101
login_node_rhel_10_2_x86_64,grp2,ABCD56,,login-01,02:00:00:00:01:03,172.16.107.41,02:00:00:00:02:03,172.17.107.41,,,
```

For more details on hostname requirements, see [Hostname Requirements](../../Reference/Appendices/hostname_requirements.md).

## Mapping rules

- Retain the exact uppercase header names and column order shown above. The
  trailing `XNAME` column is optional.
- Keep nonempty `SERVICE_TAG`, `HOSTNAME`, normalized `ADMIN_MAC`, `ADMIN_IP`,
  nonempty `IB_IPV4`, and nonempty `IB_IPV6` values unique. Colon- and hyphen-delimited forms of the
  same admin MAC are treated as duplicates.
- By default, use the three-digit `nidxxx` format, such as `nid001`. Custom
  lowercase hostnames are supported only when `dns_enabled` is set to `false`.
- Do not include a domain suffix in `HOSTNAME`.
- Leave an optional value empty by using consecutive commas; do not remove its
  column. `IB_NIC_NAME` requires at least one IB address (`IB_IPV4` or
  `IB_IPV6`). `IB_IPV6` requires `IB_NIC_NAME` to be present.
- Keep every `ADMIN_IP` within the primary or additional admin subnets in the
  Orchestrator `network_spec.yml`.
- Assign each node its intended `GROUP_NAME`. Populate `PARENT_SERVICE_TAG`
  only when parent metadata is required; otherwise leave it empty.
- Verify BMC addresses, service tags, optional parent metadata, and InfiniBand
  values manually. Validation does not prove that those values match the
  physical server.
- Configure each target to boot from the NIC identified by `ADMIN_MAC`.

Orchestrator requires the exact 12-column header, optionally followed by the
`XNAME` column, and checks required cell
values, names, optional service-tag syntax, MAC and IPv4 syntax, IPv6 syntax for
`IB_IPV6` when present, duplicate identities, supported logical-group combinations, Slurm/compiler architecture
compatibility, catalog-managed roles, paired IB fields, and admin-subnet
membership. Later provisioning steps use the physical inventory, so a file can
still fail when otherwise valid values do not describe the target hardware.

## Generate the file with OME

For OME-based generation, follow [Discover nodes using
OME](discover_nodes.md). Discovery assigns functional groups from supported
OME static groups, derives `GROUP_NAME` from the OME-reported iDRAC hostname,
generates `nid` hostnames with three digits, and selects admin and InfiniBand
interfaces from OME inventory.

Always review the generated mapping. In particular, confirm its functional
groups, group names, optional parent metadata, selected NICs, and derived IP
addresses before copying it to Orchestrator. Discovery-style role names MUST be
replaced with version-qualified names that match the active catalog. Unversioned
names are rejected by validation.

## Generate the file with Magellan

For direct iDRAC discovery without OME, follow [Discover nodes using
Magellan](discover_nodes_magellan.md). Magellan assigns functional groups and
group names from the operator-supplied `admin_inventory.csv`, derives XNAMEs
from physical location columns, and collects NIC information directly from
each iDRAC.

Always review the generated mapping before copying it to Orchestrator.

## Verification

Run the Orchestrator input-validation flow:

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run orchestrator --tags validate
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
    ansible-playbook orchestrator.yml --tags validate
    ```

Resolve validation errors before provisioning. Then inspect the final file:

```bash title="Run on: OIM host"
source /etc/profile.d/omnia-env.sh
orchestrator_path="${OMNIA_DATA_PATH}/orchestrator"
cat "${orchestrator_path}/input/${OMNIA_PROJECT_NAME}/pxe_mapping_file.csv"
```

!!! note
    `IB_IPV6` address correlation is not supported because `ADMIN_IP` and
    `BMC_IP` are IPv4-only. Discovery derives `IB_IPV4` from the last two
    octets of `BMC_IP` combined with the `ib_subnet` prefix, but no equivalent
    IPv6 derivation exists. Supply `IB_IPV6` directly when required.

## Next steps

- [Provision nodes](../orchestrator/provision_nodes.md)
- [Orchestrator contract](../../Reference/domain_contracts/orchestrator_contract.md)
- [PXE mapping file reference](../../Reference/SampleFiles/pxe_mapping_file.md)

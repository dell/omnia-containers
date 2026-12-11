# Discovery Domain Contract

**Deployment module**: Discovery | **CLI identifier**: `discovery`

## Upstream domain contract

Discovery does not require another deployment domain's status output.

## External connectivity contract

| Connection | Requirement |
|---|---|
| OIM to OME | HTTPS on TCP port 443 must be routable from the OIM to `ome_ip` (when the mechanism is `ome`). |
| OIM to OMRS | HTTPS on TCP port 443 must be routable from the OIM to `omrs_ip` (when the mechanism is `omrs`). |
| OIM to target iDRAC | HTTPS on TCP port 443 must be routable from the OIM to each iDRAC listed in `admin_inventory.csv` (when the mechanism is `magellan`). |
| OME to target BMC/iDRAC | Every target BMC/iDRAC must have working network connectivity and must already be discovered and managed by OME as a server device (OME mechanism only). |
| OIM to target BMC/iDRAC (OME mechanism) | The OME mechanism does not use a direct connection. It reads BMC/iDRAC management and NIC inventory through OME. Other Omnia workflows can require this connectivity. |

The OME account must have administrative access or equivalent permissions to
create an API session and read devices, static groups and their members,
device-management details, and server network-interface inventory. Discovery
does not add devices to OME or configure BMC/iDRAC networking.

## Input contract

### Common inputs

| Input | Required | Description |
|---|---|---|
| `discovery_config.yml` | Yes | Contains `discovery_mechanism` and mechanism-specific settings. |
| `network_spec.yml` | Yes | Admin and InfiniBand subnet values for IP derivation. |

### Magellan-specific inputs

| Input | Required | Description |
|---|---|---|
| `admin_inventory.csv` | Yes (Magellan) | Sparse CSV listing target servers, groups, IP ranges, and optional location. |
| `bmc_redfish_config.csv` | Yes (Magellan) | Key-value CSV with Redfish endpoint paths and field names. |
| `discovery_credentials.yml` | Created automatically | Contains `bmc_username` and `bmc_password` (Vault-encrypted). |

### OMRS-specific inputs

| Input | Required | Description |
|---|---|---|
| `omrs_ip` in `discovery_config.yml` | Yes (OMRS) | OMRS IPv4 address. |
| `discovery_credentials.yml` | Created automatically | Contains `omrs_username` and `omrs_password` (Vault-encrypted). |

### OME-specific inputs

| Input | Required | Description |
|---|---|---|
| `ome_ip` in `discovery_config.yml` | Yes (OME) | OME IPv4 address. |
| `discovery_credentials.yml` | Created automatically | Contains `ome_username` and `ome_password` (Vault-encrypted). |

## Output contract

Discovery writes its customer-readable artifacts to:

```text
$OMNIA_DATA_PATH/discovery/output/$OMNIA_PROJECT_NAME/
```

| Output | Purpose |
|---|---|
| `bmc_pxe_mapping_file_<timestamp>.csv` | Timestamped mapping generated from OME inventory. |
| `bmc_pxe_mapping_file.csv` | Symbolic link to the latest timestamped mapping. |
| `bmc_discovery_report_<timestamp>.csv` | Informational server and NIC discovery report. |
| `discovery_status.yml` | Machine-readable execution result. |

### Mapping-file schema

The generated CSV uses these columns:

```text
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IP,XNAME
```

The `XNAME` column contains a location-based node identifier derived from
physical location data. For Magellan, it is derived from the `ROW`, `RACK`, and
`USLOT` columns of the admin inventory. For OME, it is derived from
OME-reported aisle, rack, and rackslot attributes. Rows without valid location
data have an empty `XNAME` cell. Orchestrator fills empty cells with sequential
fallback XNAMEs during mapping validation.

For OME discovery, `FUNCTIONAL_GROUP_NAME` is derived from the server's
supported, case-sensitive OME static-group name. OME static groups must follow
the version-qualified pattern `<prefix>_rhel_<major>_<minor>_<arch>`. A server
without a static group uses the default functional group
`slurm_node_rhel_10_0_aarch64`; a server in an unsupported nonempty group is
also placed in the default functional group with a warning; and membership in
multiple processed groups causes Discovery to stop. See [Create OME static
groups](../../HowTo/discovery/discover_nodes.md#create-ome-static-groups) for
the supported names and OME procedure.

Discovery derives `GROUP_NAME` from the `SU` sequence in the OME-reported
iDRAC hostname and uses `grp0` when no recognized sequence is present. For the
recommended hostname convention and the sequence recognized by the current
mapping generator, see [Plan iDRAC
hostnames](../../HowTo/discovery/discover_nodes.md#plan-idrac-hostnames).

Discovery generates `HOSTNAME` as `nid` followed by a three-digit sequence.
The supported range is `nid000` through `nid999`, and automatic generation
normally begins with `nid001`.

Review and correct the generated values before copying the file to:

```text
$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/pxe_mapping_file.csv
```

For `slurm_node_rhel_10_0_x86_64` and `slurm_node_rhel_10_0_aarch64`, Discovery
may populate optional `PARENT_SERVICE_TAG` metadata in generated rows. It
otherwise leaves the field empty. This is Discovery generation behavior, not
an Orchestrator input constraint. Orchestrator does not require a parent value
or validate it against `GROUP_NAME`; review both values before handing the
mapping to Orchestrator.

### `discovery_status.yml`

| Field | Purpose |
|---|---|
| `overall_status` | `success` or `failed`. |
| `discovery_mechanism` | Records `ome`, `omrs`, or `magellan` for the executed flow. |
| `bmc_pxe_mapping_file` | Absolute path to the timestamped mapping output. |
| `servers_discovered` | Number of servers returned by discovery. |
| `timestamp` | Execution timestamp. |
| `failed_task` | Present after a failed execution. |
| `failure_reason` | Present after a failed execution. |

The status file is written only after the OME discovery role starts. Setup,
input-validation, and credential failures can leave it absent or unchanged
from an earlier run.

## Execution contract

Run the domain from `src/main` with `./omnia.sh --run discovery`. The supported
tags are `precheck`, `validate`, `credentials`, `prepare`, `execute`,
`discovery`, `cleanup`, and `cleanup_credentials`. Use one tag at a time,
except for the supported `cleanup,cleanup_credentials` combination.

The operational tags are:

| Tag | Behavior |
|---|---|
| *(none)* | Runs validation, credentials, and OME execution. |
| `precheck` | Validates the resolved data path, warns if `/etc/omnia/omnia.env` is absent, and, when BMC discovery is enabled, checks TCP connectivity to the configured OME endpoint on port 443. It does not authenticate to OME or query its API. |
| `validate` | Validates the Discovery domain settings without credential prompting. |
| `credentials` | Creates or updates the encrypted OME credential file. |
| `execute` | Runs the OME discovery flow. |
| `discovery` | Alias of `execute`. |
| `cleanup` | Empties the current project's Discovery output directory and removes credentials by default. |
| `cleanup_credentials` | Removes only the Discovery credential file and Vault key. |

`prepare` is an accepted placeholder in the current source. It does not perform
the named lifecycle operation.

Full cleanup preserves the current project output directory but removes every
entry inside it, including timestamped mappings, the latest-mapping symbolic
link, discovery reports, and the status file. It also removes
`discovery_credentials.yml` and `.discovery_credentials_key` by default. Pass
`-e cleanup_credentials=false` with the `cleanup` tag to preserve both
credential artifacts. Discovery logs and all other input files are preserved.

Copy any mapping required by Orchestrator to the Orchestrator input project
directory before cleanup. See [Clean up Discovery
data](../../HowTo/discovery/index.md#clean-up-discovery-data) for the supported
commands and warning.

## Related documentation

- [Discovery](../../HowTo/discovery/index.md)
- [Discover nodes using OME](../../HowTo/discovery/discover_nodes.md)
- [Discovery configuration](../Configuration/discovery_config.md)
- [PXE mapping file](../SampleFiles/pxe_mapping_file.md)

# Discover nodes using Magellan (direct iDRAC Redfish)

## Overview

The Magellan Discovery mechanism connects directly to Dell iDRACs over Redfish
from the Omnia Infrastructure Manager (OIM), collects server and
network-interface inventory, and generates the node mapping used by the
Orchestrator module. Unlike OME discovery, Magellan does not require Dell
OpenManage Enterprise (OME).

A complete Magellan run:

1. Validates `discovery_config.yml` (the mechanism is `magellan`).
2. Validates and expands `admin_inventory.csv`.
3. Validates `bmc_redfish_config.csv`.
4. Creates or loads the iDRAC credentials stored for the selected project.
5. Collects inventory from each listed iDRAC over Redfish.
6. Generates a timestamped PXE mapping file (with the `XNAME` column) and a
   NIC-status report.
7. Generates the discovery report.
8. Creates a symbolic link to the latest mapping (only after the report
   succeeds).
9. Writes `discovery_status.yml` with the result.

Output files are under
`$OMNIA_DATA_PATH/discovery/output/$OMNIA_PROJECT_NAME/`:

| File | Purpose |
|------|---------|
| `bmc_pxe_mapping_file_<timestamp>.csv` | Timestamped node mapping with the `XNAME` column. |
| `bmc_pxe_mapping_file.csv` | Symbolic link to the latest timestamped mapping (created only after report generation succeeds). |
| `bmc_discovery_report_<timestamp>.csv` | Point-in-time report of BMC and NIC status. |
| `discovery_status.yml` | Execution status with `discovery_mechanism: magellan`. |

## Prerequisites

- Run Discovery on the OIM with permission to create files under the Omnia data
  path and `/var/log/omnia/discovery/discovery.log`.
- Complete [OIM setup](../main/setup_oim.md).
- If Discovery was skipped during main setup, initialize it with
  `./omnia.sh --init discovery` from `src/main`.
- Every target server must have its BMC/iDRAC interface configured with network
  connectivity and must be reachable from the OIM over HTTPS on TCP port 443.
- iDRAC credentials (a shared `bmc_username` and `bmc_password`) must be
  available. Discovery prompts for missing credentials.

### Network connectivity requirements

| Connection | Requirement |
|------------|-------------|
| OIM to target iDRAC | The OIM must be able to route to each iDRAC address listed in `admin_inventory.csv` and establish HTTPS on TCP port 443. |

### TLS verification

TLS certificate verification (`verify_ssl`) defaults to `false`. Magellan
connects to iDRACs using `https://` with certificate verification disabled by
default, which matches the OME discovery behavior.

## Input files

### discovery_config.yml

Set `discovery_mechanism` to `magellan`:

```yaml title="File: $OMNIA_DATA_PATH/discovery/input/<OMNIA_PROJECT_NAME>/discovery_config.yml"
discovery_mechanism: "magellan"
```

When `discovery_mechanism` is `magellan`, the `ome_ip` field is not required
and OME credentials are not prompted.

### admin_inventory.csv

The admin inventory is a **sparse CSV** that lists the target servers. A blank
cell carries forward the value from the previous row in the same column.

Place this file at:

```text
$OMNIA_DATA_PATH/discovery/input/$OMNIA_PROJECT_NAME/admin_inventory.csv
```

#### Columns

| Column | Required | Description |
|--------|----------|-------------|
| `SERVICE_TAG` | Yes | Dell service tag. Must be alphanumeric. |
| `GROUP_NAME` | Yes (carry-forward) | Scalable Unit or logical group identifier, such as `SU1`. |
| `FUNCTIONAL_GROUP_NAME` | Yes (carry-forward) | Version-qualified role name, such as `slurm_node_rhel_10_0_x86_64`. |
| `RANGE` | Yes (carry-forward) | iDRAC IP address range for the group, such as `172.17.107.60-172.17.107.79`. |
| `ROW` | No | Physical row number (0 to 8999). Used for XNAME derivation. |
| `RACK` | No | Physical rack number (0 to 2047). Used for XNAME derivation. |
| `USLOT` | No | Physical U-slot position (0 to 255). Used for XNAME derivation. |

#### Sample admin_inventory.csv

```csv title="admin_inventory.csv"
SERVICE_TAG,GROUP_NAME,FUNCTIONAL_GROUP_NAME,RANGE,ROW,RACK,USLOT
ABC1234,SU1,slurm_node_rhel_10_0_x86_64,172.17.107.60-172.17.107.79,0,0,1
DEF5678,,,,0,0,2
GHI9012,,,,0,1,1
JKL3456,SU2,slurm_control_node_rhel_10_0_x86_64,172.17.107.80-172.17.107.89,1,0,1
```

In this example:

- Rows 2 and 3 inherit `GROUP_NAME=SU1`,
  `FUNCTIONAL_GROUP_NAME=slurm_node_rhel_10_0_x86_64`, and
  `RANGE=172.17.107.60-172.17.107.79` from row 1.
- Each server has a unique `ROW`, `RACK`, and `USLOT` combination for XNAME
  derivation.
- Row 4 starts a new group, `SU2`, with its own range.

#### Validation rules

- `SERVICE_TAG` must be alphanumeric.
- `FUNCTIONAL_GROUP_NAME` must match the Omnia pattern
  `<prefix>_<os>_<major>_<minor>_<arch>`.
- `ROW` must be 0 to 8999.
- `RACK` must be 0 to 2047.
- `USLOT` must be 0 to 255.
- A range with fewer usable addresses than entries fails before any iDRAC is
  contacted.
- Duplicate slots in a (`ROW`, `RACK`) are rejected.
- Duplicate XNAMEs derived from identical row, rack, and slot locations are
  rejected, naming the conflicting rows and `SERVICE_TAG` values.

### bmc_redfish_config.csv

A key-value CSV that contains Redfish endpoint paths and field names. The
shipped default covers Dell iDRAC9 and iDRAC10. Customize it for other models
or vendors.

Place this file at:

```text
$OMNIA_DATA_PATH/discovery/input/$OMNIA_PROJECT_NAME/bmc_redfish_config.csv
```

#### Required keys

| Key | Description | Example value |
|-----|-------------|---------------|
| `vendor_profile` | Vendor identifier. | `dell_idrac` |
| `system_endpoint` | Redfish Systems endpoint. | `/redfish/v1/Systems/System.Embedded.1` |
| `manager_attributes_endpoint` | Redfish Manager Attributes endpoint. | `/redfish/v1/Managers/iDRAC.Embedded.1/Attributes` |
| `service_tag_field` | JSON field name for the service tag. | `SKU` |

Additional optional keys configure network adapter endpoints, Ethernet
interface endpoints, static address keys, location field names, and the iDRAC
name key and format.

### network_spec.yml

This file is the same as for OME discovery. Discovery reads
`admin_network.subnet` and `ib_network.subnet` for IP derivation. The
InfiniBand subnet is optional; when it is absent, InfiniBand details are not
collected.

## Procedure

1. [Configure the Main environment](../main/configure_environment.md).

2. Complete OIM setup. If Discovery was skipped, initialize it:

    ```bash title="Run on: OIM host"
    cd src/main
    ./omnia.sh --init discovery
    ```

3. Edit `discovery_config.yml` and set the mechanism:

    ```yaml title="File: $OMNIA_DATA_PATH/discovery/input/<OMNIA_PROJECT_NAME>/discovery_config.yml"
    discovery_mechanism: "magellan"
    ```

4. Create `admin_inventory.csv` with the target servers, groups, IP ranges,
   and optional physical location columns.

5. Review and customize `bmc_redfish_config.csv` if the default Dell iDRAC
   profile does not match the target servers.

6. Edit `network_spec.yml` with the admin and InfiniBand subnets.

7. Validate the configuration:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run discovery --tags validate
    ```

8. Run the complete Magellan discovery:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run discovery
    ```

    When the credential file does not exist, Discovery creates it and prompts
    for the iDRAC username and password.

### Expected completion output

A successful Magellan run prints a completion summary:

```text
============================================================
Magellan Discovery Complete
============================================================
BMC PXE mapping file generated: <path>/bmc_pxe_mapping_file_<timestamp>.csv
BMC discovery report generated: <path>/bmc_discovery_report_<timestamp>.csv
Total servers discovered: <count>

Output directory: <path>

Next Steps:
1. Review and edit the generated PXE mapping file.
2. Review the discovery report for NIC link statuses.
3. Update HOSTNAME, FUNCTIONAL_GROUP_NAME, GROUP_NAME as needed.
4. Copy the mapping file to the Orchestrator input directory.
============================================================
```

## XNAME column

The Magellan mapping includes an `XNAME` column derived from the physical
location columns (`ROW`, `RACK`, and `USLOT`) in the admin inventory.

### XNAME derivation formula

```text
XNAME = x<1000+ROW>c<RACK mod 8>s<RACK div 8>b<USLOT>n0
```

| Input | XNAME |
|-------|-------|
| ROW=0, RACK=0, USLOT=1 | `x1000c0s0b1n0` |
| ROW=2, RACK=9, USLOT=3 | `x1002c1s1b3n0` |
| ROW=2, RACK=2047, USLOT=255 | `x1002c7s255b255n0` |
| ROW=2, RACK=80, USLOT=10 | `x1002c0s10b10n0` |

### XNAME format

```text
x<cabinet 1-4 digits>c<chassis 0-7>s<slot digits>b<BMC digits>n0
```

- **Cabinet**: 1000 + `ROW` (supports `ROW` 0 to 8999).
- **Chassis**: `RACK` mod 8 (always 0 to 7).
- **Slot**: `RACK` div 8 (up to 255).
- **BMC**: `USLOT` (up to 255).

### Rows without location data

Rows without valid `ROW`, `RACK`, and `USLOT` values receive an empty XNAME.
Orchestrator fills empty cells with sequential fallback XNAMEs during mapping
validation. The sequential allocator keeps the chassis field within 0-7 and
supports at least 2,000 nodes.

### Duplicate XNAME rejection

If two servers derive the same XNAME (identical `ROW`, `RACK`, and `USLOT`),
Discovery fails immediately with an error that names the conflicting rows and
`SERVICE_TAG` values. This indicates incorrect physical location data in the
admin inventory. Fix it before you rerun Discovery.

### OME discovery and XNAMEs

OME discovery also writes the `XNAME` column. The XNAME is derived from
OME-reported location attributes: aisle (as `ROW`), rack, and rackslot (as
`USLOT`). Location values such as "Aisle3" or "Rack12" are reduced to their
numeric component. Servers without OME location data receive an empty XNAME.

## Verification

Verify the result in the same way as for OME discovery: check the status file,
the symbolic link, and the mapping contents. Additionally, verify the
following:

1. The mapping contains a 12th column, `XNAME`, after `IB_IP`.
2. Each XNAME, when present, matches the format
   `x<digits>c<0-7>s<digits>b<digits>n0`.
3. No two rows have the same XNAME.
4. `discovery_status.yml` shows `discovery_mechanism: "magellan"`.

## Next steps

As with OME discovery, review the mapping and copy it to the Orchestrator input
directory:

```bash title="Run on: OIM host"
source /etc/profile.d/omnia-env.sh
discovery_path="${OMNIA_DATA_PATH}/discovery"
orchestrator_path="${OMNIA_DATA_PATH}/orchestrator"
cp "${discovery_path}/output/${OMNIA_PROJECT_NAME}/bmc_pxe_mapping_file.csv" \
  "${orchestrator_path}/input/${OMNIA_PROJECT_NAME}/pxe_mapping_file.csv"
```

Orchestrator accepts the mapping with or without the `XNAME` column. When the
column is present, it keeps valid XNAMEs and fills empty cells sequentially.

## Related guides

- [Discovery](index.md)
- [Discover nodes using OME](discover_nodes.md)
- [Create a mapping file](create_mapping_file.md)
- [Discovery configuration](../../Reference/Configuration/discovery_config.md)
- [Discovery contract](../../Reference/domain_contracts/discovery_contract.md)
- [Troubleshoot Magellan discovery](../../Troubleshooting/discovery/discovery.md)

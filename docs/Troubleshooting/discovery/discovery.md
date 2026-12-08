# Discovery issues

Use the Ansible output and `/var/log/omnia/discovery/discovery.log` for every
Discovery failure. The OME execution role also writes
`$OMNIA_DATA_PATH/discovery/output/$OMNIA_PROJECT_NAME/discovery_status.yml`.
Failures during setup, validation, or credential handling occur before that
status file is updated, so an existing file can describe an earlier run.

## Configuration validation fails

???+ note "Symptom"

    Discovery reports an invalid or missing `discovery_config.yml`.

??? note "Resolution"

    - Confirm that the file is in the Discovery project input directory.
    - When `discovery_mechanism` is `ome` or omitted, set `ome_ip` to a valid,
      non-loopback OME IPv4 address.
    - Correct YAML errors and rerun
      `./omnia.sh --run discovery --tags validate` from `src/main`.

## OME is unreachable or authentication fails

???+ note "Symptom"

    Discovery cannot reach OME on port 443 or the OME API rejects the session.

??? note "Resolution"

    - Verify `ome_ip` and connectivity from the OIM to `<ome_ip>:443`.
    - Confirm that OME is running and accessible.
    - Test the OME API endpoint from the OIM without placing credentials on the
      command line:

        ```bash title="Run on: OIM host"
        curl --insecure --silent --show-error --connect-timeout 10 \
          --output /dev/null --write-out "HTTP status: %{http_code}\n" \
          https://<ome-ip>/api/SessionService/Sessions
        ```

      Any HTTP status confirms that the endpoint is reachable. An `HTTP
      status: 000`, timeout, refusal, or TLS error indicates a connectivity or
      certificate problem. Do not add the OME username or password to this
      diagnostic command.
    - Correct the OME username or password in the Discovery credential
      workflow. Rerun `./omnia.sh --run discovery --tags credentials` if a
      stored value must be updated.
    - Keep `.discovery_credentials_key` with an encrypted
      `discovery_credentials.yml`; the files are a matching pair.
    - Review the most recent log messages:

        ```bash title="Run on: OIM host"
        tail -n 100 /var/log/omnia/discovery/discovery.log
        ```

## No servers are discovered

???+ note "Cause"

    OME did not return a server device of type `1000` with a nonempty service
    tag.

??? note "Resolution"

    Confirm that the target devices are managed and visible in OME, are
    classified as servers, and report their service tags. Discovery reads the
    existing OME inventory; it does not add devices to OME.

## A server is missing from the mapping

???+ note "Cause"

    The server is assigned to an unsupported nonempty OME static group. Such a
    server remains in the discovery report but is skipped in the mapping.

??? note "Resolution"

    Assign the server to one of the exact supported groups listed in [Plan OME
    static groups](../../HowTo/discovery/discover_nodes.md#plan-ome-static-groups),
    or remove the assignment to use the current default group. Ensure that the
    server belongs to no more than one processed OME group.

## iDRAC hostname, group, or parent values are incorrect

???+ note "Resolution"

    - In OME, inspect the server's iDRAC instrumentation name, DNS name, and
      device name. Discovery uses the first available value in that order.
    - Make the selected OME-reported value contain an `SU...R...` sequence,
      such as `SU1R2OU1C5`. Otherwise, Discovery uses `grp0`. Correct the iDRAC
      hostname, refresh the OME inventory, and rerun Discovery.
    - Do not use the generated `HOSTNAME` to diagnose this value. Discovery
      generates `HOSTNAME` as an `nid` sequence and derives only `GROUP_NAME`
      from the OME-reported iDRAC hostname.
    - Review and correct optional `PARENT_SERVICE_TAG` metadata before handing
      the generated mapping to Orchestrator. Orchestrator does not require it
      or validate it against `GROUP_NAME`.
    - See [Plan iDRAC
      hostnames](../../HowTo/discovery/discover_nodes.md#plan-idrac-hostnames)
      for the complete naming convention.

## Ethernet NIC MAC or derived IP values are incorrect

???+ note "Resolution"

    - Find the service tag in the timestamped discovery report and inspect its
      Ethernet MAC and link-status values.
    - In OME, verify the Ethernet NIC order, current MAC addresses, and link
      states. Discovery prefers the first usable non-iDRAC, non-InfiniBand
      Ethernet port reported as `Up` and falls back to the first usable port.
    - For an unexpected or missing MAC, check the cable, switch port, and
      server BIOS/iDRAC NIC settings. Refresh the server inventory in OME and
      confirm the intended port is visible before rerunning Discovery.
    - If the primary server network-interface inventory has no usable MAC,
      Discovery attempts the OME `deviceNics` inventory. A blank `ADMIN_MAC`
      means neither inventory returned a usable Ethernet MAC.
    - Discovery derives the admin and InfiniBand addresses from the first two
      subnet octets and the final two BMC-address octets. The Discovery
      validator does not validate `network_spec.yml`.
    - See [The admin MAC address is unexpected or
      empty](../../HowTo/discovery/discover_nodes.md#the-admin-mac-address-is-unexpected-or-empty)
      for the detailed verification sequence.

## Magellan: admin inventory validation fails

???+ note "Symptom"

    Discovery reports invalid entries in `admin_inventory.csv`.

??? note "Resolution"

    - Confirm that every `SERVICE_TAG` is alphanumeric (no hyphens, spaces, or
      special characters).
    - Confirm that `FUNCTIONAL_GROUP_NAME` follows the version-qualified
      pattern `<prefix>_<os>_<major>_<minor>_<arch>`.
    - Confirm that `ROW` is 0-8999, `RACK` is 0-2047, and `USLOT` is 0-255.
    - Confirm that the IP address `RANGE` has enough usable addresses for all
      entries in the group.
    - Confirm that no two entries in the same (`ROW`, `RACK`) have the same
      `USLOT`.

## Magellan: duplicate XNAME values in the PXE mapping

???+ note "Symptom"

    Discovery fails with "Duplicate XNAME values in PXE mapping file" and
    reports that two or more servers share the same physical location
    (row, rack, and slot).

??? note "Resolution"

    Two or more servers in `admin_inventory.csv` have identical `ROW`, `RACK`,
    and `USLOT` values, which derive the same XNAME. Give each server a unique
    physical location. Fix the `ROW`, `RACK`, or `USLOT` values in the admin
    inventory and rerun Discovery.

## Magellan: iDRAC is unreachable

???+ note "Symptom"

    Discovery reports one or more iDRACs as unreachable but continues
    discovering the rest. If no iDRAC answers, Discovery fails.

??? note "Resolution"

    - Verify that each iDRAC IP address in the expanded admin inventory is
      correct and reachable from the OIM over HTTPS on TCP port 443.
    - Confirm that the iDRAC is powered on and its network interface is
      configured.
    - Test from the OIM:

        ```bash title="Run on: OIM host"
        curl --insecure --silent --show-error --connect-timeout 10 \
          --output /dev/null --write-out "HTTP status: %{http_code}\n" \
          https://<idrac-ip>/redfish/v1/Systems
        ```

## Magellan: iDRAC authentication fails

???+ note "Symptom"

    The iDRACs reject the Discovery credentials.

??? note "Resolution"

    - Correct the `bmc_username` and `bmc_password` in the Discovery credential
      workflow:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run discovery --tags credentials
        ```

    - Magellan uses a shared credential for all iDRACs. Ensure that the
      credential is valid for every target.

## Magellan: Redfish configuration validation fails

???+ note "Symptom"

    Discovery reports an invalid or missing `bmc_redfish_config.csv`.

??? note "Resolution"

    - Confirm that `bmc_redfish_config.csv` exists in the Discovery input
      directory and contains the required keys: `vendor_profile`,
      `system_endpoint`, `manager_attributes_endpoint`, and
      `service_tag_field`.
    - Confirm that endpoint values are valid Redfish paths that start with `/`.
    - If you use non-Dell servers, customize the endpoint paths and field
      names.

!!! info "Related documentation"

    - [Discover nodes using OME](../../HowTo/discovery/discover_nodes.md)
    - [Discover nodes using Magellan](../../HowTo/discovery/discover_nodes_magellan.md)
    - [Create a mapping file](../../HowTo/discovery/create_mapping_file.md)
    - [Discovery contract](../../Reference/domain_contracts/discovery_contract.md)

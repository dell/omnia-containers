# Validate Externally Built Images

You can deploy a flexible group from an image that you built outside Omnia and
ingested with the Utils `oci_image_ingest` workflow, and you can install
packages at first boot from a repository that Repository Manager does not
mirror. Both cases validate without Pulp.

## Overview

| Case | Package comparison | Services and cloud-init |
|---|---|---|
| Image built outside Omnia and ingested | `not_applicable` | Checked |
| Package installed at first boot by the group's cloud-init from a customer or upstream repository | Not a failure. Additional packages are permitted. | Checked |

You provide no additional file for either case.

An image is treated as externally built only when `build_status.yml` shows
`image_build_type: oci-image-ingest` and lists the group under `oci_sources`.
Ingestion writes both. See [Ingest OCI Boot Images from a Registry](../utils/registry_automation.md).
An image built by Image Build Manager always needs its software definition, so
a missing or empty definition fails the package comparison.

## Validate the group

1. Deploy the group. See
   [Configure Flexible Functional Groups](configure_flexible_functional_groups.md).
2. Run the tests:

    ```bash title="Run on: OIM"
    cd <OMNIA_SOURCE_PATH>/test/orchestrator
    ./run_validation.sh fvt_orchestrator pxeboot verify --suite flexible_groups
    ```

3. For an externally built image, expect the package comparison of the group
   to be `not_applicable` and its services and cloud-init checks to be
   `passed`. The tests do not read Pulp or `repo_status.yml`.

Packages that the group's cloud-init or your own repositories install at first
boot are permitted on the node and do not cause validation failures. The tests
verify only the packages that the group's software definition requires.

## Operating system support

Only RHEL-family 10.x is supported and qualified.

- Omnia does not check, warn about, report, or reject the operating system of
  an externally built image or of a node.
- If a node of an externally built image reports a non-RHEL-family operating
  system, the validation tests produce no operating-system stage, warning, or
  failure. The package, service, and cloud-init checks run as for any other node.
- Booting a non-RHEL-family image is not supported and not qualified. The boot
  contract is RHEL-family and dracut-specific. You can try it at your own risk.

## Related topics

- [Validate Flexible Group Nodes](validate_flexible_group_nodes.md)
- [Ingest OCI Boot Images from a Registry](../utils/registry_automation.md)
- [Configure Flexible Group Cloud-Init](configure_flexible_group_cloud_init.md)

# Validate Flexible Group Nodes

After you provision nodes of a flexible functional group (`fg_`), the FG
validation tests confirm that the software you defined for the group is the
software that runs on the node. The tests are read-only. They do not change
nodes, files, or Orchestrator status.

## Overview

| Topic | Behavior |
|---|---|
| What is compared | The expected package list of the group against the packages installed on each deployed node. |
| Other checks | Base services (`sshd` and `NetworkManager`) and cloud-init completion on each node. |
| Where the expected list comes from | The functional layer of the catalog for a catalog-defined group, or `package_groups.yml` for a group that has no catalog entry. Nothing is written at build time. |
| How you run them | `run_validation.sh` in the Orchestrator test automation. |
| Output | The standard test reports (JSON and HTML) and the execution log. No separate result file or command is added. |

The tests cover flexible groups only. Predefined groups are not checked by
these tests.

## Prerequisites

- The nodes of the flexible group are provisioned and booted. See
  [Configure Flexible Functional Groups](configure_flexible_functional_groups.md).
- `build_status.yml` for the project is readable on the OIM. The tests use it to
  find out whether each group image was built by Image Build Manager or built
  outside Omnia.
- The Orchestrator test automation is set up on the OIM. Run the commands in
  this page from the `test/orchestrator` directory of the Omnia source
  checkout, after `./setup_env.sh --venv` and `source .venv/bin/activate`.
  Review `test_config.yml` for the target OIM and SSH settings.

## What the tests check

### Expected package list

For each flexible group, the tests derive the expected packages (name and
optional version) when they start.

| Group type | Source of the expected list | Package comparison result |
|---|---|---|
| Defined in the catalog | Functional layer of the catalog | `passed` or `failed` |
| No catalog entry (hybrid) | The group in `package_groups.yml` | `passed` or `failed` |
| Built outside Omnia | None | `not_applicable` |
| Built by Image Build Manager, definition missing, unreadable, malformed, or empty | None | `failed`. The finding names the group. |
| Origin of the image cannot be established | None | `unverifiable` |

`not_applicable` is reported only for an image that `build_status.yml`
confirms was built outside Omnia. See
[Validate Externally Built Images](validate_external_images.md).

### Installed packages

For each reachable node, the tests query the package database (RPM) and compare
it with the expected list. A package that is not installed is reported as
missing. A package whose installed version does not match its version
constraint is reported as mismatched. Other installed packages are not
failures. This includes dependencies, base content, and additional packages
that cloud-init or your own repositories install at first boot. The tests
verify only that every required package from the group's software definition
is present.

### Services and cloud-init

For each node, the tests check that the base system services `sshd` and
`NetworkManager` are active and that cloud-init finished with status `done` and
no recorded errors. A check that exceeds its time limit is reported as
`timeout`, not as a failure of the service.

### Node reachability

A node that cannot be reached is reported `unreachable`. It is never reported
as `passed`, and it does not stop the checks of other nodes. The overall
result is `success` when every node in scope passes, `failed` when any check
fails, and `partial` when some nodes are unreachable and none failed.

## Run the tests

1. Run all flexible-group validation tests:

    ```bash title="Run on: OIM"
    cd <OMNIA_SOURCE_PATH>/test/orchestrator
    ./run_validation.sh fvt_orchestrator pxeboot verify --suite flexible_groups
    ```

    The `verify` command only verifies the existing state. It does not run the
    Orchestrator playbook.

2. To select the tests that the BuildStreaM validate stage runs, use the
   `buildstream` marker:

    ```bash title="Run on: OIM"
    ./run_validation.sh fvt_orchestrator verify --marker buildstream
    ```

3. To list the suites that are available:

    ```bash title="Run on: OIM"
    ./run_validation.sh fvt_orchestrator list
    ```

### Limit the tests to some groups or nodes

Set the environment variable `OMNIA_FG_SCOPE` before you run the tests. When
it is unset, the scope is `all`.

| Scope | Value | Validates |
|---|---|---|
| All flexible groups | `all` (default) | Every node mapped to an `fg_` group. |
| One exact group | `fg_slurmnode_rhel_10_0_x86_64` | Only the nodes of that group. |
| A name prefix | `fg_slurmnode` | Nodes of every flexible group whose name starts with the prefix followed by `_`. |
| Service tags | `tags:TAG001,TAG002` | Only the mapped flexible-group nodes with those service tags. |

```bash title="Run on: OIM"
export OMNIA_FG_SCOPE="fg_slurmnode_rhel_10_0_x86_64"
./run_validation.sh fvt_orchestrator pxeboot verify --suite flexible_groups
```

If the scope does not match any mapped flexible group, the run fails before it
contacts any node and the message lists the valid groups. A service tag that is
not mapped to a flexible group is rejected and named in the message.

## Read the results

Validation results are not written to a separate custom file and no command
shows them. Read them in the standard test reports of the run:

| Output | Location |
|---|---|
| JSON report | `<report_name>.json` in the report directory |
| HTML report | `<report_name>.html` in the same directory |
| Execution log | Standard output and the test logs |

Reports are saved to the path defined by `report_path` in `test_config.yml`
(shipped default is `/automation`).

The results are organized per node and per check. They do not contain
per-group roll-ups. Each check ends in one of these results:

| Result | Meaning |
|---|---|
| `passed` | The check succeeded. |
| `failed` | The check found a problem. The finding names the node and the item, such as a missing package. |
| `not_applicable` | The check does not apply. For packages, the image was built outside Omnia. |
| `unverifiable` | The origin of the image or the definition could not be established. |
| `unreachable` | The node could not be reached. |
| `timeout` | A check exceeded its time limit. It is not reported as a failure of the service. |

The results contain no credentials, tokens, or file contents. Values that look
like passwords, tokens, API keys, or private keys are replaced with
`[REDACTED]`.

## Validate after a recovery

After `manage-functional-group` ends with `recovery_required` and the recovery
completes, or ends `succeeded`, you can run the same validation for the group
that the operation touched. Nothing runs automatically.

```bash title="Run on: OIM"
cd <OMNIA_SOURCE_PATH>/test/orchestrator
export OMNIA_RECOVERY_OP_ID="<operation_id>"
./run_validation.sh fvt_orchestrator pxeboot verify --suite flexible_groups
```

`OMNIA_RECOVERY_OP_ID` is optional. To tag recovery results with a specific
operation ID, set `export OMNIA_RECOVERY_OP_ID="<op_id>"` before you run the
validation command. If you omit it, the ID defaults to
`op_recovery_<project>_latest` (for example, `op_recovery_default_latest`).

The recovery validation runs as part of the `flexible_groups` suite. It reads
the lifecycle journal of the last operation, which is located under
`$OMNIA_DATA_PATH/orchestrator/output/<project>/`, to find the group that the
operation touched. It checks packages and services on the recovered nodes. The
cloud-init and functional stages are reported as passed in the recovery result.

The recovery validation is read-only. It does not change Orchestrator status,
does not write into another domain's output, and does not start any further
transition. The recovery is reported as validated only when validation of the
group passes. If a required package is missing on a recovered node, the
recovery is not reported as validated.

## Validate through BuildStreaM

When the image group of a BuildStreaM pipeline contains at least one `fg_`
group that is defined in the catalog, the validate stage runs one flexible-group
validation test next to the existing tests. The result of that test maps to the
stage test summary as follows: `passed` is passed, `failed` is failed,
`unreachable`, `timeout`, and `unverifiable` are errors, and `not_applicable`
is skipped. When the image group has no `fg_` group, the validate stage is
unchanged.

!!! note

    A flexible group that has no catalog entry is not part of a BuildStreaM
    image group, so the pipeline does not validate it. Validate such a group
    with the `run_validation.sh` commands in this page. See
    [Configure Flexible Groups Next to a Catalog](configure_flexible_groups_with_catalog.md).

The validation runs on the OIM. It does not call GitLab and it does not use a
GitLab token or runner, so it behaves the same with hosted GitLab and with an
external GitLab.

## Supported operating systems

Only RHEL-family 10.x is supported and qualified. The boot contract is
RHEL-family and dracut-specific.

- Omnia does not detect, check, warn about, report, or reject the operating
  system of a node or of an externally built image. The validation tests have
  no operating-system check.
- You can try to boot an image of another operating system family. This is not
  supported and not qualified.

## Upgrade

You can run these tests after you upgrade from Omnia 2.3.0.0. No migration,
rebuild, or re-ingest is required, and no existing file changes format.
Existing images and deployments validate as they are. An externally built image
that you deployed before the upgrade reports `not_applicable` for the package
comparison, and its services and cloud-init are still checked.

## Related topics

- [Configure Flexible Functional Groups](configure_flexible_functional_groups.md)
- [Configure Flexible Groups Next to a Catalog](configure_flexible_groups_with_catalog.md)
- [Validate Externally Built Images](validate_external_images.md)
- [Flexible Functional Group Issues](../../Troubleshooting/orchestrator/flexible_functional_groups.md)

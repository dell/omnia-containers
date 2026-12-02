# BuildStreaM Domain Contract

**Deployment module**: BuildStreaM | **CLI identifier**: `build_stream`

## Upstream domain contract

The deploy pipeline consumes an Orchestrator-compatible
`pxe_mapping_file.csv`, produced by Discovery or maintained by an
administrator and staged in the managed GitLab project.

### `pxe_mapping_file.csv`

**Producer location**:
`$OMNIA_DATA_PATH/discovery/output/$OMNIA_PROJECT_NAME/bmc_pxe_mapping_file.csv`

**BuildStreaM-required staging location**:
`$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/pxe_mapping_file.csv`

BuildStreaM reads the staged mapping file from this canonical location under
`OMNIA_DATA_PATH`.

#### Structure

The first row must contain the following column names in this order. Each
subsequent row describes one node.

```csv
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP,IB_NIC_NAME,IB_IP
slurm_node_rhel_10_0_x86_64,grp1,ABC1234,PARENT1,slurm-node1,02:00:00:00:00:11,192.0.2.11,02:00:00:00:00:12,198.51.100.11,InfiniBand.Slot.7-1,203.0.113.11
```

Review Discovery output before staging it. The reviewed, staged file is the
authoritative pipeline input. `PARENT_SERVICE_TAG`, `IB_NIC_NAME`, and `IB_IP`
can be empty when they do not apply to the node.

BuildStreaM infrastructure preparation does not require another domain's
status output.

### Catalog inputs

The managed GitLab project routes its two root catalog files independently:

| Input | Consumer |
|---|---|
| `catalog_rhel.json` | Build-only pipeline. |
| `cadence_catalog_rhel.json` | Unified cadence pipeline. |

Catalog parsing forms the image-group identity as
`<catalog.identifier>-v<catalog.version>`. New Omnia 2.3 catalogs use
`catalog.schema_version: 2`; catalogs without that field retain the parser's
legacy schema-version behavior.

## Output contract

### `build_stream_status.yml`

The `prepare` flow writes:

```text
$OMNIA_DATA_PATH/build_stream/output/project_default/build_stream_status.yml
```

| Field | Purpose |
|---|---|
| `overall_status` | The current writer records `prepared` after infrastructure preparation. |
| `build_stream_host` | Configured BSM host address. |
| `build_stream_port` | Configured BSM port. |
| `gitlab_mode` | Configured GitLab mode: `hosted` or `external`. |
| `gitlab_host` | Configured GitLab host. Empty when you do not set it, as in `external` mode. |
| `gitlab_https_port` | Configured GitLab HTTPS port. The default is `443`. In `external` mode, the port belongs to `gitlab_external_url`. |
| `gitlab_url` | Computed GitLab base URL. In `hosted` mode, it is `https://<gitlab_host>:<gitlab_https_port>`. In `external` mode, it is the value of `gitlab_external_url`. |
| `bsm_api_url` | Computed BSM HTTPS base URL. |

The source does not generate `pipeline_status.yml` or
`catalog_manifest.yml` in the BuildStreaM project output directory.
Pipeline and job results are exposed through GitLab and BSM job state.

### Managed services and GitLab resources

| Output | Purpose |
|---|---|
| `omnia_postgres.service` | PostgreSQL state used by BSM. |
| `omnia_build_stream.service` | BSM FastAPI service. |
| `playbook-watcher.service` | Executes queued module playbooks. |
| GitLab project | Contains the catalog, module inputs, and parent/child CI pipeline files. In `external` mode, Omnia creates it in the group that `gitlab_project_namespace` names. |
| GitLab runner | Executes the managed build, deploy, and cleanup pipelines. In `hosted` mode, Omnia deploys it. In `external` mode, you provide it. |
| `external_gitlab_journal.json` | `external` mode only. Records the ID of every GitLab resource that Omnia created or adopted, with mode `0600`, in `$OMNIA_DATA_PATH/build_stream/output/project_default/`. It contains no secret values, and the external GitLab cleanup depends on it. |
| `.gitlab_trigger_token` | `external` mode only. Holds the pipeline trigger token, with mode `0600`, in the same output directory. |
| `miscellaneous/failed_nodes.json` | Deploy-pipeline retry state when node PXE boot or registration fails. |
| `cadence_catalog_rhel.json` | Designated catalog for periodic reconciliation and the unified pipeline. |

A successful preparation is verified from `build_stream_status.yml`, the
three OIM services, the BSM health endpoint, and the managed GitLab project and
runner.

### Pipeline routing

| `PIPELINE_TYPE` | Pipeline contract |
|---|---|
| `build` | Initialization, catalog parsing, local-repository configuration, image build, and summary. |
| `deploy` | Image selection followed by deploy, restart, validation, and summary. |
| `cadence` | Initialization, catalog parsing, local-repository configuration, image build, deploy, restart, validation, and summary in one execution. |
| `cleanup` | Manual selection and cleanup of an image group. |

In the cadence pipeline, `JOB_ID` is passed from initialization and the
composite `IMAGE_GROUP_ID` is passed from catalog parsing through GitLab dotenv
artifacts and explicit job dependencies. If either required identifier is
missing, a dependent job fails before calling its BSM stage API.

## Workflow tags

| Tag | Implemented behavior |
|---|---|
| No tag | Setup, validation, credentials, BSM preparation, and GitLab execution. |
| `precheck` | Checks the existing environment without collecting credentials. |
| `validate` | Validates the BuildStreaM domain settings. |
| `credentials` | Collects or updates BuildStreaM credentials. |
| `prepare` | Deploys PostgreSQL, BSM, and the playbook watcher. |
| `execute` | In `hosted` mode, deploys and configures GitLab CI/CD. In `external` mode, configures the project, the variables, the trigger, and the pipeline files in your GitLab. |
| `build` | Runs both `prepare` and `execute`. |
| `cleanup` | Runs the GitLab cleanup that matches `gitlab_mode`, and then removes BuildStreaM. |
| `cleanup_hosted_gitlab` | Removes only the GitLab that Omnia deployed. In `external` mode, it only reports that nothing needs cleanup. |
| `cleanup_external_gitlab` | Removes only the Omnia integration from your GitLab. In `hosted` mode, it only reports that it does not apply. |
| `cleanup_build_stream` | Removes BuildStreaM, PostgreSQL, and the credentials, without a GitLab cleanup. |

The GitLab cleanup tags require an explicit `gitlab_mode`. When the value is
missing or invalid, they fail and remove nothing. Run one tag at a time.

## Related documentation

- [BuildStreaM](../../HowTo/build_stream/index.md)
- [Execute the build pipeline](../../HowTo/build_stream/execute_build_pipeline.md)
- [Execute the deploy pipeline](../../HowTo/build_stream/execute_deploy_pipeline.md)
- [Automate build and deployment with cadence](../../HowTo/build_stream/execute_cadence_pipeline.md)
- [Orchestrator contract](orchestrator_contract.md)

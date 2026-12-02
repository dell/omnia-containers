# BuildStreaM

## Overview

BuildStreaM provides the customer-facing GitLab CI/CD workflow for catalog-driven HPC image creation and deployment. The deployment creates the following components:

- A PostgreSQL container for BuildStreaM state.
- The BuildStreaM Manager (BSM) FastAPI container and the `playbook-watcher.service` on the Omnia Infrastructure Manager (OIM).
- In `hosted` mode, GitLab CE 19.5.3 on the configured GitLab host.
- In `hosted` mode, GitLab Runner v19.5.2 with helper image v19.5.2.
- A GitLab project containing the BuildStreaM build, deploy, cadence, and
  cleanup pipelines.

In `external` mode, BuildStreaM does not deploy GitLab or a runner. It
configures the project in a GitLab that you manage. For that mode, see
[Configure an External GitLab for BuildStreaM](configure_external_gitlab.md).
The remainder of this page describes the `hosted` mode, unless it states
otherwise.

The parent `.gitlab-ci.yml` routes requests to one of four child pipelines:

| Workflow | Automatic trigger | Manual `PIPELINE_TYPE` | Purpose |
|---|---|---|---|
| Build | Change `catalog_rhel.json` | `build` | Synchronize content and build images without deploying them. |
| Deploy | Change `input/orchestrator/pxe_mapping_file.csv` | `deploy` | Select and deploy an existing image, restart nodes, and validate the deployment. |
| Cadence | Change `cadence_catalog_rhel.json` after periodic reconciliation | `cadence` | Build and deploy the cadence catalog in one pipeline. |
| Cleanup | None | `cleanup` | Remove a selected image group and its associated artifacts. |

The infrastructure deployment described on this page prepares these
workflows. Cadence is optional and disabled by default; the build-only and
deploy-only pipelines remain independently available.

BuildStreaM also provides an **automated cleanup** feature that periodically evaluates image groups based on age-based retention policies and automatically deletes eligible artifacts. This feature is configured in the `retention` group of `build_stream_config.yml` and runs as an in-process scheduler within the BSM API container. See [Cleanup Operations](cleanup_operations.md) for details on both manual and automated cleanup.

Omnia also provides optional AI-assisted skills for catalog generation,
single-catalog editing, bulk editing, impact analysis, compatibility analysis,
and catalog comparison. See
[Use AI-Assisted Catalog Authoring Skills](ai_catalog_authoring.md) to learn
what each skill does and how to invoke it through an approved AI assistant.

## Prerequisites

- For a documented validated baseline, run BuildStreaM on a RHEL 10.2
  OIM with Python 3.12 or later, Ansible Core 2.21 or later, and Podman 5.8 or
  later. See the
  [Operating Systems Matrix](../../Reference/SupportMatrix/operating_systems.md).
- In `hosted` mode, ensure the GitLab host can ping `build_stream_host_ip` and that the OIM can reach the GitLab host.
- In `hosted` mode, ensure the selected GitLab HTTPS port is unused. The role enables `firewalld` and opens the configured HTTPS port and TCP port 22.
- In `hosted` mode, allow the GitLab host to reach `packages.gitlab.com`, `docker.io`, and `registry.gitlab.com`. These locations provide GitLab CE 19.5.3, GitLab Runner v19.5.2, helper image v19.5.2, Alpine Runner Image 3.24.2, and the default CI images used by the deployment.
- In `hosted` mode, ensure the Podman and netavark packages on the GitLab host come from the same repository set. The `hosted_gitlab` role installs `podman` and `podman-docker` but does not update `netavark`. A newer Podman with an older netavark causes the runner registration to fail. See [GitLab Runner Registration Fails with a netavark Error](../../Troubleshooting/build_stream/build_stream.md#gitlab-runner-registration-fails-with-a-netavark-error).
- In `hosted` mode, meet or exceed the configurable GitLab-host minimums. The supplied configuration checks for 4 GB RAM, 2 CPU cores, and 20 GB free space on `/`.
- You must set `etcd_on_local_disk: false` in the `service_k8s_cluster` entry of the Orchestrator `omnia_config.yml` file before you deploy Omnia through BuildStreaM. The supplied sample sets this parameter to `true`, and you must change it yourself. For the procedure, see [Procedure](#procedure).

!!! note

    In `hosted` mode, the BuildStreaM validator warns when `build_stream_host_ip` and `gitlab_host` are the same. Use a separate GitLab host unless you have deliberately designed and validated a shared-host deployment.

### Input contract

The current entry playbook reads the following fixed runtime file:

```text
/opt/omnia/build_stream/input/project_default/build_stream_config.yml
```

If `OMNIA_DATA_PATH` is changed, replace `/opt/omnia` with that value. Use `OMNIA_PROJECT_NAME=project_default` when initializing this module so that staged inputs and the entry playbook use the same project directory.

`build_stream_config.yml` is the single consolidated BuildStreaM and GitLab configuration file. Do not create a separate `gitlab_config.yml`, and do not remove parameters from the supplied file.

| Parameter | Required value or default | Purpose |
|---|---|---|
| `enable_build_stream` | Set to `true` | Enables validation and deployment. |
| `build_stream_host_ip` | Required | IP address of the OIM host that serves the BSM API. |
| `build_stream_port` | `8010`; valid range `1`–`65535` | BSM HTTPS port. |
| `gitlab_mode` | Required; `hosted` or `external` | Selects whether Omnia deploys GitLab (`hosted`) or connects to your GitLab (`external`). The parameter has no default. Existing deployments must add `gitlab_mode: "hosted"`. |
| `gitlab_host` | Required when `gitlab_mode` is `hosted` | IP address of the target GitLab host. |
| `gitlab_external_url` | Required when `gitlab_mode` is `external` | HTTPS URL of your GitLab. |
| `gitlab_project_namespace` | Required when `gitlab_mode` is `external` | GitLab group in which Omnia creates the project. |
| `gitlab_ca_cert_path` | Optional, `external` mode only | PEM CA bundle for the HTTPS calls from BuildStreaM to your GitLab. |
| `gitlab_project_name` | `omnia-catalog` | Project created and managed by Omnia. |
| `gitlab_project_visibility` | `private` | Accepted values are `private`, `internal`, and `public`. |
| `gitlab_default_branch` | `main` | Branch used for repository and API operations. |
| `gitlab_https_port` | `443`; valid range `1`–`65535` | GitLab HTTPS port. |
| `gitlab_min_storage_gb` | `20` | Minimum free space checked on the GitLab host root file system. |
| `gitlab_min_memory_gb` | `4` | Minimum GitLab-host memory. |
| `gitlab_min_cpu_cores` | `2` | Minimum GitLab-host CPU count. |
| `gitlab_puma_workers` | `2` | GitLab Puma worker count. |
| `gitlab_sidekiq_concurrency` | `10` | GitLab Sidekiq concurrency. |
| `cadence.enabled` | `false` | Enables the optional periodic RPM reconciliation and unified pipeline. |
| `cadence.interval_seconds` | `86400`; minimum `3600` | Delay between cadence reconciliation cycles. |
| `cadence.gitlab_repo_path` | Required when cadence is enabled | Writable local clone of the managed GitLab project on the OIM. |

BuildStreaM creates and manages the following encrypted credential inputs during the credential phase:

```text
/opt/omnia/build_stream/input/project_default/build_stream_credentials.yml
/opt/omnia/build_stream/input/project_default/.build_stream_credentials_key
```

Provide each requested value when prompted. The `gitlab_root_password` and `gitlab_ssh_password` values apply to `hosted` mode. The `gitlab_api_token` value applies to `external` mode.

| Credential | Purpose |
|---|---|
| `gitlab_root_password` | Password assigned to the GitLab `root` account. |
| `gitlab_ssh_password` | Current root SSH password for the GitLab host. |
| `gitlab_api_token` | Personal access token with the `api` and `write_repository` scopes, for your GitLab. |
| `build_stream_auth_username` | Username used by GitLab pipelines to register with the BSM API. |
| `build_stream_auth_password` | BSM registration password; it must contain at least eight characters. |
| `postgres_user` | PostgreSQL user for BuildStreaM; the source credential rules do not permit `root`. |
| `postgres_password` | PostgreSQL password for BuildStreaM. |

The credential utility encrypts the file with Ansible Vault and assigns mode `0600` to the credential and key files. Do not place credential values in `build_stream_config.yml`.

During GitLab project creation, the role copies the following module inputs when they exist under `<OMNIA_DATA_PATH>/<domain>/input/<OMNIA_PROJECT_NAME>/`:

- `repo_manager/repo_manager_config.yml`
- `repo_manager/repo_manager_endpoint_config.yml`
- `image_build_manager/image_build_config.yml`
- `image_build_manager/package_groups.yml`
- `orchestrator/omnia_config.yml`
- `orchestrator/orchestrator_config.yml`
- `orchestrator/network_spec.yml`
- `orchestrator/security_config.yml`
- `orchestrator/storage_config.yml`
- `orchestrator/additional_cloud_init.yml`
- `orchestrator/pxe_mapping_file.csv`
- `orchestrator/set_pxe_boot_config.yml`

Configure the repo-manager and image-build-manager inputs before starting an image build. The build pipeline refreshes these files from the GitLab branch and uploads them, together with `catalog_rhel.json` and `omnia.env`, to the BSM API.

## Procedure

1. Configure the staged input files for the three base domains. The files are
   located under
   `$OMNIA_DATA_PATH/<domain>/input/$OMNIA_PROJECT_NAME/`.

    | Domain | Configuration references |
    |---|---|
    | Repository Manager | [Repository configuration](../../Reference/Configuration/repo_manager_config.md) and [Pulp endpoint configuration](../../Reference/Configuration/repo_manager_endpoint_config.md) |
    | Image Build Manager | [Image-build configuration](../../Reference/Configuration/image_build_manager_config.md) and, when `functional_groups_source: config` is selected, [package groups](../../Reference/Configuration/package_groups.md) |
    | Orchestrator | Review the complete [Orchestrator input summary](../orchestrator/index.md#input-summary) and configure the files required for the selected deployment. |

    !!! important "Set the ETCD storage option before you deploy"

        In the staged Orchestrator `omnia_config.yml`, set
        `etcd_on_local_disk: false` in the `service_k8s_cluster` entry:

        ```yaml title="omnia_config.yml"
        service_k8s_cluster:
          - cluster_name: service_cluster
            deployment: true
            etcd_on_local_disk: false
        ```

        The supplied sample sets `etcd_on_local_disk: true`, which configures
        ETCD on a dedicated local disk on each Kubernetes control plane node.
        You must change this value yourself before you start the deployment.
        With `false`, ETCD data is stored on NFS. Make this change before
        step 4, because the GitLab deployment copies the Orchestrator input
        files into the managed project. If the project already exists, update
        `input/orchestrator/omnia_config.yml` in the GitLab project before you
        run the deploy pipeline. For details, see
        [ETCD Storage Configuration](../../Reference/ClusterRequirements/kubernetes_requirements.md#etcd-storage-configuration).

2. From the Main source directory, prepare the base infrastructure:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --prepare-base
    ```

    The command validates, collects credentials for, and prepares Repository Manager,
    Image Build Manager, and Orchestrator in dependency order. It stops if any
    domain or phase fails. For command behavior, options, and verification, see
    [Prepare base infrastructure](../main/prepare_base.md).

3. Edit the staged BuildStreaM configuration:

    ```bash title="Run on: OIM host"
    vi /opt/omnia/build_stream/input/project_default/build_stream_config.yml
    ```

    At minimum, set `enable_build_stream: true`, `gitlab_mode: "hosted"`, `build_stream_host_ip`, and `gitlab_host`. Confirm that `build_stream_port` and `gitlab_https_port` are available.

4. Deploy the complete BuildStreaM stack:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/build_stream/playbooks
        ansible-playbook build_stream.yml
        ```

    Enter the BuildStreaM credentials listed in the input contract when
    prompted. In `hosted` mode, there are six. In `external` mode, there are
    five. The default BuildStreaM flow validates the configuration,
    collects credentials, prepares PostgreSQL, the BSM API, and the playbook
    watcher, and then configures GitLab and the CI/CD project.

5. In `hosted` mode, retrieve `/root/gitlab-certs/ca.crt` from the GitLab host and import it into the client browser trust store if the browser must trust the self-signed Omnia CA.

## Verification

1. **Output contract:** On the OIM, inspect the status file produced by the `prepare` phase:

    ```bash title="Run on: OIM host"
    cat /opt/omnia/build_stream/output/project_default/build_stream_status.yml
    ```

    A successful prepare operation produces this structure with values from `build_stream_config.yml`:

    ```yaml
    ---
    overall_status: "prepared"
    build_stream_host: "<build_stream_host_ip>"
    build_stream_port: 8010
    gitlab_mode: "hosted"
    gitlab_host: "<gitlab_host>"
    gitlab_https_port: 443
    gitlab_url: "https://<gitlab_host>:443"
    bsm_api_url: "https://<build_stream_host_ip>:8010"
    ```

    `overall_status: "prepared"` is the value written by the current implementation; GitLab deployment does not change this field.

2. Verify that the OIM services required by the GitLab phase are active:

    ```bash title="Run on: OIM host"
    systemctl is-active omnia_postgres.service
    systemctl is-active omnia_build_stream.service
    systemctl is-active playbook-watcher.service
    ```

3. Verify the BSM health endpoint with its generated certificate:

    ```bash title="Run on: OIM host"
    curl --cacert /opt/omnia/build_stream_ssl/ssl/bs_cert.pem \
      https://<build_stream_host_ip>:<build_stream_port>/health
    ```

4. In `hosted` mode, on the GitLab host, verify GitLab and its Quadlet runner service:

    ```bash title="Run on: GitLab host"
    gitlab-ctl status
    systemctl is-active gitlab-runner.service
    ```

5. Sign in as `root` and open the project:

    ```text
    https://<gitlab_host>/root/<gitlab_project_name>
    ```

    For a non-default HTTPS port, use `https://<gitlab_host>:<gitlab_https_port>/root/<gitlab_project_name>`.

    In `external` mode, the project is at
    `<gitlab_external_url>/<gitlab_project_namespace>/<gitlab_project_name>`.

6. Confirm that the project contains `catalog_rhel.json`,
   `cadence_catalog_rhel.json`, `omnia.env`, the `input/` directory, and these
   CI/CD files:

    ```text
    .gitlab-ci.yml
    .gitlab-ci-build.yml
    .gitlab-ci-deploy.yml
    .gitlab-ci-cadence.yml
    .gitlab-ci-deploy-child-template.yml
    .gitlab-ci-cleanup.yml
    .gitlab-ci-cleanup-child-template.yml
    ```

7. In the GitLab project, open **Settings** > **CI/CD**, expand **Runners**, and confirm that **Omnia Hosted Runner** is online. The deployment itself fails if it cannot detect an online project runner. In
   `external` mode, confirm that the runner that you provided is online.

## Next steps

- [AI-Assisted Catalog Authoring](ai_catalog_authoring.md) to select and invoke
  a catalog-authoring skill.
- [Execute Build Pipeline](execute_build_pipeline.md) to update `catalog_rhel.json` and create HPC OS images.
- [Execute Deploy Pipeline](execute_deploy_pipeline.md) to select and deploy a built image.
- [Automate Build and Deployment with Cadence](execute_cadence_pipeline.md)
  to reconcile catalog RPMs and run build and deployment together.
- [Cleanup Operations](cleanup_operations.md) to remove selected build jobs and image groups through the cleanup pipeline.

## Troubleshooting

- **The project input directory does not exist:** Export `OMNIA_DATA_PATH=/opt/omnia` and `OMNIA_PROJECT_NAME=project_default`, then run `src/build_stream/domain-init.sh`. The current entry playbook requires `/opt/omnia/build_stream/input/project_default`.
- **The precheck reports missing containers or credentials:** Ensure `pulp`, `minio-server`, and `registry` are running and that the repo-manager and image-build-manager credential files listed in the input contract exist. The precheck directs the operator to run `omnia.sh --prepare-base` when these dependencies are absent.
- **Configuration validation fails:** Use the consolidated `build_stream_config.yml`, set `enable_build_stream` to `true`, provide both host values, and keep both ports in the range `1`–`65535`. The configuration schema does not allow unsupported extra keys.
- **`sshpass` or another package cannot be installed:** Run `dnf makecache` and correct the BaseOS/AppStream repository configuration on the affected host before retrying.
- **In `hosted` mode, the GitLab HTTPS port is in use:** Choose an unused `gitlab_https_port` in `build_stream_config.yml` before deployment.
- **In `hosted` mode, GitLab-host validation fails:** Disable SELinux, provide at least the configured CPU, memory, and free-space minimums, and verify that the GitLab host can ping `build_stream_host_ip`.
- **The GitLab phase reports an inactive OIM service or a missing BSM certificate:** Run the `prepare` phase and verify `omnia_postgres.service`, `omnia_build_stream.service`, and `playbook-watcher.service`. The required certificate is `/opt/omnia/build_stream_ssl/ssl/bs_cert.pem` when `OMNIA_DATA_PATH=/opt/omnia`.
- **The GitLab API is unreachable:** In `hosted` mode, verify the configured host and HTTPS port, firewall access, and the generated TLS files under `/root/gitlab-certs` on the GitLab host. In `external` mode, see [Configure an External GitLab for BuildStreaM](configure_external_gitlab.md#troubleshooting).
- **In `hosted` mode, runner image deployment fails:** Verify outbound access to Docker Hub and the GitLab registry, available disk space, and any applicable registry pull limits. The source retries each image pull five times.
- **The runner is not online:** In `hosted` mode, check `gitlab-runner.service`, the Podman socket, and the runner configuration under `/srv/gitlab-runner/config`. Changes to the GitLab port or project identity can invalidate the existing runner registration.
- **Cadence does not start:** Confirm that the `cadence` mapping is valid,
  `gitlab_repo_path` identifies a writable local Git clone, and the watcher was
  restarted after enabling cadence.
- **A GitLab port or project-name reconfiguration is required:** The source requires cleanup before redeployment. The supported `cleanup` tag removes the complete BuildStreaM deployment, including the GitLab cleanup that matches `gitlab_mode`, BSM, PostgreSQL, credentials, and runtime data; back up required data before using it. In `external` mode, the cleanup deletes a project that Omnia created. See [Clean up the external GitLab integration](configure_external_gitlab.md#clean-up-the-external-gitlab-integration).

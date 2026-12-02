# BuildStreaM Issues

Issues related to BuildStreaM pipeline execution, GitLab integration, catalog validation, and image deployment.

## Health Check Stage Failing

???+ note "Symptom"

    Health Check stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - GitLab target IP and host IP of the BuildStreaM API server are not reachable from each other
    - BuildStreaM containers are not running properly

??? note "Resolution"

    1. Ensure the GitLab target IP and BuildStreaM API server are in the same subnet.

    2. Verify that the `omnia_build_stream` container and the `omnia_postgres` and `playbook-watcher` services are running on the OIM node:

        ```bash title="Run on: OIM host"
        systemctl status omnia_build_stream.service
        systemctl status omnia_postgres.service
        systemctl status playbook-watcher.service
        ```

    3. If there are failures in any of the containers, capture and verify the logs from journalctl:

        ```bash title="Run on: OIM host"
        journalctl -u omnia_build_stream --no-pager
        journalctl -u omnia_postgres --no-pager
        ```

## API Registration Stage Failing

???+ note "Symptom"

    API-Registration stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Maximum client limit reached for BuildStreaM API server registration
    - Other API registration errors

!!! note

    Currently, only one client can be registered with the BuildStreaM API server.

??? note "Resolution"

    1. If you encounter the `max_clients_limit_reached` error:
        - Either run the pipeline from the already registered client
        - Or run the GitLab cleanup for your mode, `cleanup_hosted_gitlab` or `cleanup_external_gitlab`, and reconfigure GitLab using the playbook

    2. For other non-successful API responses, check the authentication log
       on the OIM at
       `<OMNIA_DATA_PATH>/log/build_stream/events.log`.

       `OMNIA_DATA_PATH` is configurable and defaults to `/opt/omnia`. With
       the default value, the log is located at
       `/opt/omnia/log/build_stream/events.log`.

## Token Generation Stage Failing

???+ note "Symptom"

    Token-Generation stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Token generation failed due to authentication issues
    - Token generation failed due to network issues

??? note "Resolution"

    On the OIM, check the authentication log at
    `<OMNIA_DATA_PATH>/log/build_stream/events.log`.

## Parse Catalog Stage Failing

???+ note "Symptom"

    Parse-Catalog stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Invalid JSON schema format
    - The `catalog_rhel.json` structure does not match the expected catalog schema

??? note "Resolution"

    - Ensure the JSON is aligned with the schema as shown in the reference examples available at:
        - [https://github.com/dell/omnia/tree/pub/build_stream/examples/catalog](https://github.com/dell/omnia/tree/pub/build_stream/examples/catalog)
    - If the issue persists, check the job-specific log on the OIM at
      `<OMNIA_DATA_PATH>/log/build_stream/<job-id>/<job-id>.log`.

## Create Local Repo Stage Failing

???+ note "Symptom"

    Create-Local-Repo stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - Catalog, `repo_manager_config.yml`, or
      `repo_manager_endpoint_config.yml` configuration issues

??? note "Resolution"

    1. If there are issues with playbook execution, the log path is available from the API response. Check the logs at the path specified in the `log_file_path` field.

        **Example API response format**:

        ```json title="Example API response format"
        {
            "stage_name": "create-local-repository",
            "stage_state": "FAILED",
            "started_at": "2026-03-11T10:07:58.906785+00:00Z",
            "ended_at": "2026-03-11T10:49:20.639894+00:00Z",
            "error_code": "PLAYBOOK_EXECUTION_FAILED",
            "error_summary": "Playbook exited with code 2",
            "log_file_path": "/var/log/omnia/repo_manager/<job-id>/repo_manager.yml_20260311_171630.log"
        }
        ```

    2. Verify the selected catalog and the project-scoped
       `repo_manager_config.yml` and `repo_manager_endpoint_config.yml`
       settings.

    3. After fixing the configuration issues, re-run the pipeline.

## Build Images Stage Failing

???+ note "Symptom"

    Build Images stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - Catalog does not have predefined functional groups

??? note "Resolution"

    1. Ensure the catalog has the predefined functional groups. For the supported functional groups, see the [BuildStreaM deployment guide](../../GetStarted/buildstream_deployment.md).

    2. If changes are required in the catalog, make the necessary modifications to the catalog.

    3. After fixing catalog issues, re-run the pipeline.

## Deploy Images Stage Failing

???+ note "Symptom"

    Deploy Images stage is failing in the BuildStreaM pipeline.

??? note "Cause"

    - Playbook execution failed
    - The functional groups listed in the PXE mapping file do not adhere to functional groups in the `catalog_rhel.json`

??? note "Resolution"

    1. Check the log path from the API response for detailed error information.

    2. Ensure the functional groups listed in the PXE mapping file matches the functional groups defined in the `catalog_rhel.json`.

    3. After making necessary modifications to the PXE mapping, re-run the pipeline manually.

## Stage Log Query Fails or Returns an Incomplete Log

???+ note "Symptom"

    A request to `GET /api/v1/jobs/{job_id}/logs` returns an error, HTTP `404`, `409`, `422`, `429`, or `503`, returns a response flagged as `truncated`, or no execution log is available for a stage.

??? note "Cause"

    - Error for `tail_lines`: The requested `tail_lines` value is above `log_tail_lines_max`, which is `10000` by default.
    - HTTP `404`: The job, the stage, or the stage log does not exist for your API client.
    - HTTP `409`: The log path that BuildStreaM stored for the stage violates the log location policy. The error code is `LOG_PATH_VIOLATION`.
    - HTTP `422`: The stage log is not readable text. The error code is `LOG_CONTENT_UNREADABLE`.
    - HTTP `429`: The API client sent more than `log_query_rate_limit` log query requests in one minute.
    - HTTP `503` with a `Retry-After` header: The number of log queries served at the same time across all clients reached `log_query_max_concurrent`.
    - `truncated` response: The log is larger than `max_log_response_bytes`. BuildStreaM drops the oldest content first.
    - No log for a stage: The stage does not run an Ansible playbook. Stages such as `parse-catalog` have no execution log.

??? note "Resolution"

    1. For HTTP `404`, confirm the job identifier and the stage name. Request the job details with `GET /api/v1/jobs/{job_id}`. A stage with `has_log` set to `true` has a log that you can request. For HTTP `409` or HTTP `422`, BuildStreaM does not return the log. Read the log file on the OIM at the `log_file_path` that the job details report.

    2. For HTTP `429` or HTTP `503`, wait for the interval in the `Retry-After` header, if present, and then retry. Reduce how often your automation requests logs.

    3. For an error about `tail_lines` or a `truncated` response, request fewer lines with `tail_lines`. The value must be from `1` through `log_tail_lines_max`.

    4. To change a limit, edit the parameter in
       `$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml`.
       Then re-run the `build_stream` playbook or restart the `omnia_build_stream` container. The container reads these values only when it starts. See [Pipeline log observability settings](../../Reference/Configuration/build_stream_config.md#pipeline-log-observability-settings).

    5. For a stage that has no execution log, review the GitLab job console output of that stage.

## Retry Button Not Displayed

???+ note "Symptom"

    The Retry button is not displayed for failed pipeline stages, including deploy, restart, and validate operations.

??? note "Cause"

    The Retry button may not appear in certain failed pipeline stages due to GitLab issues.

??? note "Resolution"

    1. Initiate a restart from the parent pipeline to resolve this issue.

    2. This action restarts the entire pipeline from the beginning, allowing all stages to execute again.

## Parse Catalog Reports an Unsupported Schema Version

???+ note "Symptom"

    The **Parse Catalog** stage fails with an unsupported catalog schema
    version.

??? note "Cause"

    The value of `schema_version` is not supported by the installed
    BuildStreaM release.

??? note "Resolution"

    1. Compare the catalog with a sample under `src/main/samples/` from the
       same Omnia release.
    2. For a new Omnia 2.3 catalog, set `schema_version` to `2`.
    3. Validate the complete catalog and commit a new revision.

## Parse Catalog Reports a Duplicate Image Group

???+ note "Symptom"

    The **Parse Catalog** stage fails with a duplicate image-group error.

??? note "Cause"

    The composite catalog revision
    `<identifier>-v<version>` has already been used by another image group.

??? note "Resolution"

    1. Keep `identifier` and increment `version` when creating another
       revision of the same catalog family.
    2. Use a different `identifier` only when creating a different catalog
       family.
    3. Commit the catalog after confirming that the resulting composite value
       is unique.

## Catalog-Authoring Skill Cannot Resolve Package Metadata

???+ note "Symptom"

    A catalog-authoring skill cannot complete the requested operation because
    required package or catalog information is unavailable.

??? note "Cause"

    The request does not provide all required inputs, or the assistant cannot
    access the selected skill, its companion files, or the target catalog.

??? note "Resolution"

    1. Identify the skill operation and target catalog.
    2. Provide the package or component name, version, operating system,
       architecture, source, consuming role, and installation method when
       applicable.
    3. Confirm that the selected `SKILL.md`, its required companion files, and
       the catalog are from the same Omnia checkout.
    4. Retry the request. If required information remains unavailable, keep it
       unresolved instead of supplying an assumed value.

## Cadence Timer Does Not Start

???+ note "Symptom"

    `playbook-watcher.service` is active, but its journal reports that cadence
    polling is disabled or does not report a started cadence timer.

??? note "Cause"

    - `cadence.enabled` is `false`.
    - The staged `build_stream_config.yml` was not validated.

??? note "Resolution"

    1. Validate the staged BuildStreaM configuration with the `validate` tag.
    2. Allow the complete configured interval to elapse; the first cycle is
       not immediate.

## Cadence Cycle Does Not Start a Pipeline

???+ note "Symptom"

    The cadence interval elapsed, but no unified pipeline appears in GitLab.

??? note "Cause"

    - Another pipeline was running, so the cycle was suppressed.
    - Repository reconciliation did not complete successfully.
    - `repo_resync_status.yml` was missing, malformed, failed, or reported
      stale packages.
    - The cadence catalog commit could not be pushed.

??? note "Resolution"

    1. Review `journalctl -u playbook-watcher.service` for the suppression,
       reconciliation, or Git error.
    2. Inspect
       `$OMNIA_DATA_PATH/repo_manager/output/$OMNIA_PROJECT_NAME/repo_resync_status.yml`.
    3. Require successful aggregate, orphan-cleanup, synchronization, and
       cleanup states; zero stale packages; and valid package counters.

## Cadence Fails Without Notification

???+ note "Symptom"

    Cadence runs at the configured interval but fails due to network issues,
    unreachable repositories, catalog errors, or other problems. No automatic
    notification is sent to alert you of the failure.

??? note "Cause"

    - Repository URLs are unreachable from the OIM
    - Network connectivity issues during repository synchronization
    - Invalid catalog configuration or missing required fields
    - Authentication or subscription issues with repositories
    - Insufficient permissions for Git operations

??? note "Resolution"

    1. Monitor the playbook-watcher journal for cadence-related errors:

        ```bash title="Run on: OIM host"
        journalctl -u playbook-watcher.service --no-pager | grep -i cadence
        ```

    2. Check the repository reconciliation status file:

        ```bash title="Run on: OIM host"
        cat $OMNIA_DATA_PATH/repo_manager/output/$OMNIA_PROJECT_NAME/repo_resync_status.yml
        ```

        Verify that `overall_status` is `success` and all repositories report
        successful synchronization.

    3. Review cadence execution logs for detailed error information:

        ```bash title="Run on: OIM host"
        ls -t $OMNIA_DATA_PATH/build_stream/log/cadence-*/ | head -1 | xargs -I {} cat $OMNIA_DATA_PATH/build_stream/log/{}/cadence.log
        ```

    4. For repository-specific failures, verify:
        - Network connectivity from the OIM to each repository URL
        - Repository URLs are correct and accessible
        - Authentication credentials (if required) are valid
        - Repository subscriptions are active

    5. Implement proactive monitoring by:
        - Regularly checking `journalctl -u playbook-watcher.service` for errors
        - Setting up automated alerts for service status changes
        - Verifying repository health before cadence runs
        - Reviewing the [Cadence Monitoring](../../HowTo/build_stream/execute_cadence_pipeline.md#monitoring-cadence-health) section for detailed monitoring procedures

## Cadence Builds Using Cached Builds

???+ note "Symptom"

    Cadence builds are using cached builds instead of performing full builds.

??? note "Cause"

    The `force_rebuild` parameter in `image_build_config.yml` within GitLab is not set to `True`.

??? note "Resolution"

    The cadence pipeline is designed to execute full builds rather than differential builds. Verify that the `force_rebuild` parameter in `image_build_config.yml` within GitLab is set to `True`.

## aarch64 Build Node Resource Conflicts

???+ note "Symptom"

    Cadence pipeline encounters resource conflicts when building catalogs containing aarch64 functional groups.

??? note "Cause"

    The same node is used for both building aarch64 images and provisioning, or a dedicated aarch64 node is not available in diskful state with the appropriate OS.

??? note "Resolution"

    For catalogs containing aarch64 functional groups, a dedicated aarch64 node must be provisioned for building aarch64 images. If the same node is used for both image building and provisioning, the cadence pipeline will encounter resource conflicts. When a dedicated node is not available, ensure that before the periodic cadence run is triggered, an aarch64 node is available in diskful state with the appropriate OS for building aarch64 images in the subsequent pipeline.

## External GitLab Validation or Setup Fails

???+ note "Symptom"

    The BuildStreaM validation or the `execute` phase fails when `gitlab_mode` is `external`. The error names `gitlab_mode`, `gitlab_external_url`, `gitlab_project_namespace`, `gitlab_ca_cert_path`, `gitlab_api_token`, the GitLab version, a runner, or a project.

??? note "Cause"

    - `gitlab_mode must be 'hosted' or 'external'.`: The parameter is missing or has another value.
    - `<parameter> is required when gitlab_mode is 'external'.`: `gitlab_external_url` or `gitlab_project_namespace` is empty.
    - `gitlab_external_url '<value>' is invalid.`: The value is not an HTTPS URL.
    - `gitlab_project_namespace '<value>' is invalid.`: The value is not a GitLab group path.
    - A message about the CA certificate file: The file at `gitlab_ca_cert_path` does not exist, is larger than 1 MiB, is not PEM text, contains a private key, is not owned by root, or has a mode less strict than `0644`.
    - `External GitLab is not reachable or returned an error`: The OIM cannot connect to the URL. BuildStreaM retries three times, after 5, 15, and 45 seconds.
    - `GitLab version <version> is not supported.`: The instance does not run 17.x, 18.x, or 19.x.
    - `gitlab_api_token is missing required scope(s)`: The token lacks the `api` or `write_repository` scope.
    - `The gitlab_api_token user needs the Owner or Maintainer role on namespace '<namespace>'.`: The token user has a lower role on the group.
    - `Namespace '<namespace>' was not found or is not visible to the token user.`: The group does not exist, is not visible to the token user, or is a personal namespace.
    - `gitlab_api_token is empty.`: You did not enter the token in the credentials step.
    - `A project named '<name>' already exists in namespace '<namespace>' but is not managed by Omnia`: The project description does not contain the marker `managed-by:omnia-buildstream`. BuildStreaM changed nothing in that project.
    - `No online runner found for the project.`: No online runner is available to the project.

??? note "Resolution"

    1. Correct the value that the message names in
       `$OMNIA_DATA_PATH/build_stream/input/$OMNIA_PROJECT_NAME/build_stream_config.yml`.
       Use an HTTPS URL such as `https://gitlab.example.com` and a group path such as `infra/omnia-builds`.

    2. For a CA file error, replace the file with a PEM bundle of certificates only, owned by root, with mode `0644` or stricter.

    3. For a connection error, confirm that the OIM reaches the GitLab URL over HTTPS. Then confirm that the CA bundle validates the GitLab server certificate.

    4. For a version, scope, role, or namespace error, use GitLab 17.x, 18.x, or 19.x. Create the token again with the `api` and `write_repository` scopes. Grant the token user the Owner or Maintainer role on an existing group.

    5. For an empty token, run the credentials step and enter the token:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags credentials
        ```

    6. For a project name collision, change `gitlab_project_name` or `gitlab_project_namespace`. You can also add the marker `managed-by:omnia-buildstream` to the project description if Omnia must adopt the project.

    7. For a missing runner, register a runner that is available to the project, project-scoped, group-scoped, or instance-scoped, and confirm that it is online.

    8. Run the `execute` phase again:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags execute
        ```

    If a setup step fails, BuildStreaM rolls back the resources that it created in that run.

## External GitLab Pipeline Jobs Stay Pending or Fail

???+ note "Symptom"

    In the project on your GitLab, pipeline jobs stay pending, fail at `apk add`, fail with a TLS error, or cannot reach the BuildStreaM API.

??? note "Cause"

    - The runner is paused or does not run jobs that have no tags. The BuildStreaM pipelines use no tags. BuildStreaM checks only that an online runner exists.
    - The runner does not use an Alpine-based image. The pipeline scripts run `apk add`.
    - The runner does not trust the CA that signed the GitLab server certificate.
    - The runner cannot reach `<build_stream_host_ip>:<build_stream_port>`, or the `BSM_API_CERT` variable does not hold the BuildStreaM certificate.

??? note "Resolution"

    1. In your GitLab, confirm that the runner is online, not paused, and set to run untagged jobs.

    2. Configure the runner to use an Alpine-based image.

    3. Install the CA certificate on the runner host so that the runner trusts your GitLab.

    4. Confirm that the runner host reaches the BuildStreaM API on the OIM.

    For an example runner setup, see [Prepare an External GitLab and Runner](../../HowTo/build_stream/prepare_external_gitlab.md).

## External GitLab Cleanup Keeps the Setup Journal

???+ note "Symptom"

    The `cleanup_external_gitlab` tag reports that remote resources were not removed, or that CI/CD variables must be reviewed by hand.

??? note "Cause"

    - A GitLab API call failed, or GitLab was unreachable. BuildStreaM keeps the setup journal and the trigger token file so that you can run the cleanup again.
    - The setup journal is unreadable, malformed, or has an unsupported version. BuildStreaM then deletes nothing in GitLab.

??? note "Resolution"

    1. For a failed call, correct the cause, and then run the cleanup again:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags cleanup_external_gitlab
        ```

    2. For an unreliable journal, open the project in your GitLab. Review the CI/CD variables that the warning lists, and remove the Omnia variables by hand.

    For the complete cleanup behavior, see [Configure an External GitLab for BuildStreaM](../../HowTo/build_stream/configure_external_gitlab.md#clean-up-the-external-gitlab-integration).

## GitLab Runner Registration Fails with a netavark Error

???+ note "Symptom"

    The BuildStreaM `execute` phase runs for about 12 minutes and then fails at the task `hosted_gitlab : Register GitLab runner with authentication token`. The `gitlab-runner-register` container exits with code 126 and reports an error similar to the following:

    ```text
    Error: netavark: failed to load network options: IO error: invalid type: sequence, expected a map at line 1 column 137
    ```

??? note "Cause"

    The Podman and netavark packages on the GitLab host are from different releases. This occurs when the GitLab host was installed with netavark 1.x and an enabled repository provides Podman 6.x, for example the RHEL AppStream repository of a subscribed host that provides RHEL 10.3 content (`podman-6.x-...el10_3`).

    The `hosted_gitlab` role installs `podman` and `podman-docker` on the GitLab host and does not update `netavark`. Package installation and image pulls do not need a container network, so the run continues until the runner registration, which is the first task that starts a container with a network.

    This is a package-version mismatch on the GitLab host. It is not a defect in the BuildStreaM playbooks.

??? note "Resolution"

    1. On the GitLab host, check the installed Podman and netavark versions:

        ```bash title="Run on: GitLab host"
        podman --version
        rpm -q podman netavark
        ```

    2. If Podman is 6.x and netavark is 1.x, update netavark to the release provided by the same repository as Podman:

        ```bash title="Run on: GitLab host"
        sudo dnf upgrade netavark
        rpm -q podman netavark
        ```

    3. Rerun the BuildStreaM `execute` phase from the OIM:

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run build_stream --tags execute
        ```

!!! tip

    To avoid this error, confirm before you deploy GitLab that the Podman and netavark packages on the GitLab host come from the same repository set.

!!! info

    - [BuildStreaM](../../HowTo/build_stream/index.md) -- BuildStreaM and GitLab deployment procedures
    - [Execute Build Pipeline](../../HowTo/build_stream/execute_build_pipeline.md) -- Build pipeline operations
    - [Execute Deploy Pipeline](../../HowTo/build_stream/execute_deploy_pipeline.md) -- Deploy pipeline operations
    - [Automate Build and Deployment with Cadence](../../HowTo/build_stream/execute_cadence_pipeline.md) -- Cadence configuration and unified pipeline operations
    - [Retry Pipelines](../../Operations/build_stream/retry_pipelines.md) -- Retry failed pipeline operations
    - [Update Catalog](../../Operations/build_stream/update_catalog.md) -- Catalog configuration
    - [AI-Assisted Catalog Authoring](../../HowTo/build_stream/ai_catalog_authoring.md) -- Catalog generation, editing, analysis, and comparison

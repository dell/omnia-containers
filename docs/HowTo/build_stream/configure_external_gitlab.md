# Configure an External GitLab for BuildStreaM

## Overview

BuildStreaM supports two GitLab modes. You select the mode with the
`gitlab_mode` parameter in `build_stream_config.yml`.

| Mode | What BuildStreaM does | GitLab runner |
|---|---|---|
| `hosted` | Installs and manages GitLab CE on the server named by `gitlab_host`. | Omnia deploys and registers the runner. |
| `external` | Connects to a GitLab instance that you manage, through the GitLab REST API only. | You provide a registered runner. Omnia does not deploy or manage it. |

In `external` mode, BuildStreaM does not install GitLab and does not connect to
the GitLab host over SSH. BuildStreaM uses a personal access token that you
provide to create and configure a project in a group that you own. Omnia
creates the project, the CI/CD variables, the pipeline trigger, and the
pipeline files itself. You do not create the project.

For the hosted deployment, see [BuildStreaM](index.md).

## Prerequisites

- Prepare the base domains and the OIM as described in
  [BuildStreaM](index.md#procedure), steps 1 and 2.
- A GitLab Community Edition (CE) or Enterprise Edition (EE) instance, version
  17.x, 18.x, or 19.x. The OIM must reach it over HTTPS. BuildStreaM rejects
  any other major version.
- A GitLab group (namespace) for the project, for example
  `infra/omnia-builds`. A personal user namespace is not accepted.
- A GitLab user that has the Owner or Maintainer role on the group and the
  right to create projects in it. Instance administrator rights are not
  required.
- A personal access token for that user with the `api` and `write_repository`
  scopes. The token can contain only letters, digits, underscores, periods, and
  hyphens, and must be 8 to 512 characters long.
- A GitLab runner that is available to the project. The runner can be
  project-scoped, group-scoped, or instance-scoped. The runner must meet these
  requirements:

    - It is online and not paused.
    - It runs jobs that have no tags. The BuildStreaM pipelines do not use
      tags.
    - It runs jobs in an Alpine-based image, because the pipeline scripts run
      `apk add`.
    - It reaches the BuildStreaM API at `<build_stream_host_ip>:<build_stream_port>`.
    - It trusts the certificate authority (CA) that signed the GitLab server
      certificate.

    BuildStreaM checks only that at least one online runner is available for
    the project. It does not check whether the runner is paused or runs jobs
    without tags.
- (Optional) A custom CA bundle on the OIM when GitLab uses a private CA. The
  file must be PEM text that contains certificates only, with a size of 1 MiB
  or less. It must be owned by root with mode `0644` or stricter. A file that
  contains a private key is rejected.

For an example that prepares a GitLab server, a group, a runner, and the CA
files, see [Prepare an External GitLab and Runner](prepare_external_gitlab.md).

## Procedure

1. Prepare the base infrastructure, if you have not done so:

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --prepare-base
    ```

2. Edit the staged BuildStreaM configuration:

    ```bash title="Run on: OIM host"
    vi /opt/omnia/build_stream/input/project_default/build_stream_config.yml
    ```

    Set the following parameters. Leave `gitlab_host` empty. When you set it in
    `external` mode, BuildStreaM ignores it and logs a warning.

    ```yaml title="File: /opt/omnia/build_stream/input/project_default/build_stream_config.yml"
    enable_build_stream: true
    build_stream_host_ip: "<OIM_IP>"
    gitlab_mode: "external"
    gitlab_external_url: "https://<GITLAB_HOST>"
    gitlab_project_namespace: "<GROUP_NAME>"
    gitlab_ca_cert_path: "/etc/pki/tls/certs/gitlab-ca.pem"
    ```

    | Parameter | Requirement | Description |
    |---|---|---|
    | `gitlab_mode` | Required | Set to `external`. The parameter has no default. |
    | `gitlab_external_url` | Required | HTTPS URL of your GitLab instance. A port and a path are allowed. |
    | `gitlab_project_namespace` | Required | GitLab group path in which BuildStreaM creates the project. Use letters, digits, `_`, `.`, `-`, and `/`. |
    | `gitlab_ca_cert_path` | Optional | Path to a PEM CA bundle that BuildStreaM uses for its own HTTPS calls to GitLab. When you omit it, BuildStreaM uses the system trust store. |
    | `gitlab_project_name` | Optional | Project name. The default is `omnia-catalog`. |
    | `gitlab_project_visibility` | Optional | `private`, `internal`, or `public`. The default is `private`. |
    | `gitlab_default_branch` | Optional | Branch for repository and API operations. The default is `main`. |

    The CA bundle protects only the calls that BuildStreaM makes. Configure the
    same CA on your runner yourself.

3. Deploy BuildStreaM:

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

    When prompted, enter these credentials:

    | Credential | Purpose |
    |---|---|
    | `gitlab_api_token` | The personal access token. |
    | `build_stream_auth_username` | Username that the GitLab pipelines use to register with the BuildStreaM API. |
    | `build_stream_auth_password` | Registration password. It must contain at least eight characters. |
    | `postgres_user` | PostgreSQL user for BuildStreaM. |
    | `postgres_password` | PostgreSQL password for BuildStreaM. |

    BuildStreaM does not prompt for `gitlab_root_password` or
    `gitlab_ssh_password` in `external` mode. The values are stored in an
    Ansible Vault-protected file. Do not place the token in
    `build_stream_config.yml`.

    The `validate` phase checks the configuration only. The `execute` phase
    connects to GitLab. It retries a failed connection three times, after 5, 15,
    and 45 seconds, and then checks these items:

    - The CA bundle, if you set one.
    - The GitLab version.
    - The token scopes.
    - The token user's role on the group.

    The `execute` phase then performs these actions:

    1. Creates the project, or adopts an existing project that Omnia created
       earlier.
    2. Checks that an online runner is available for the project.
    3. Creates the `omnia-ci` project access token and the pipeline trigger.
    4. Sets the CI/CD variables.
    5. Pushes the pipeline files, the input files, and the sample catalogs.

    If a step fails, BuildStreaM rolls back the resources that it created in
    that run, in reverse order. It never deletes a project that it adopted.

4. Verify the deployment as described in the next section.

### What BuildStreaM creates in your GitLab

The `execute` phase creates or sets the following resources.

| Resource | Detail |
|---|---|
| Project | `omnia-catalog` by default, in the group that you specify. The description contains the marker `managed-by:omnia-buildstream`. The default branch is protected. |
| `omnia-ci` project access token | Scope `api`, Maintainer access level, valid for 360 days. Each run creates a new token and revokes the previous one. |
| Pipeline trigger | Description `Omnia Software Catalog Webhook`. The token is stored on the OIM in `.gitlab_trigger_token`, with mode `0600`, in the project output directory. |
| CI/CD variables | `GITLAB_API_TOKEN`, `BSM_API_URL`, `BSM_API_USERNAME`, `BSM_API_PASSWORD`, `BSM_API_CERT`, and `BSM_LOG_TAIL_LINES`. `GITLAB_API_TOKEN` and `BSM_API_PASSWORD` are masked and protected. `BSM_API_USERNAME` is protected. BuildStreaM updates existing variables and never deletes them. |
| Repository files | The pipeline files, `omnia.env`, the sample catalogs, and the Omnia input files that exist on the OIM. For the input files, see [BuildStreaM](index.md#input-contract). |

!!! warning

    The project stores your Omnia input files, which include the network,
    security, storage, and PXE mapping files, and the BuildStreaM API password
    as a masked variable. Anyone with access to the project can read the input
    files. Keep `gitlab_project_visibility` at `private`, and restrict access to
    the project to the administrators of your Omnia environment.

If a project named `omnia-catalog` already exists in the group, BuildStreaM
adopts it only when its description contains the marker
`managed-by:omnia-buildstream`. Otherwise, the run fails and changes nothing in
that project.

The `omnia-ci` token expires after 360 days. To replace it before it expires,
run the `execute` phase again. BuildStreaM also logs a warning when your
personal access token expires in less than 30 days.

## Verification

1. On the OIM, check the status file:

    ```bash title="Run on: OIM host"
    cat /opt/omnia/build_stream/output/project_default/build_stream_status.yml
    ```

    The file contains `gitlab_mode: "external"`, and `gitlab_url` has the value
    of `gitlab_external_url`. The `gitlab_host` field is empty.

2. Review the summary that the `execute` phase prints. It reports the GitLab
   URL, the project path, the project ID, whether the project was created or
   adopted, the runner status, the CA trust source, and the setup journal path.

3. Open the project in your browser:

    ```text
    <gitlab_external_url>/<gitlab_project_namespace>/<gitlab_project_name>
    ```

4. Confirm that the project contains `catalog_rhel.json`,
   `cadence_catalog_rhel.json`, `omnia.env`, the `input/` directory, and the
   pipeline files that [BuildStreaM](index.md#verification) lists.

5. In the project, open **Settings** > **CI/CD**, and confirm the following:

    - The six CI/CD variables exist.
    - Your runner is listed and online.

BuildStreaM records the ID of every resource that it creates in the setup
journal. The journal is on the OIM at the following path, with mode `0600`:

```text
/opt/omnia/build_stream/output/project_default/external_gitlab_journal.json
```

The journal never contains secret values. Do not edit or delete it. The cleanup
depends on it.

## Next steps

- [Prepare an External GitLab and Runner](prepare_external_gitlab.md) for an
  example of the GitLab-side preparation.
- [Execute Build Pipeline](execute_build_pipeline.md) to build images.
- [BuildStreaM configuration](../../Reference/Configuration/build_stream_config.md)
  for every parameter.
- [Clean up the external GitLab integration](#clean-up-the-external-gitlab-integration) when you no longer need the integration.

### Clean up the external GitLab integration

Use the cleanup to remove the Omnia integration from your GitLab. BuildStreaM
runs the GitLab cleanup that matches `gitlab_mode`. The `gitlab_mode` value must
be set explicitly. When it is missing or invalid, the cleanup fails and removes
nothing.

!!! danger

    If the setup journal shows that BuildStreaM created the project, the
    cleanup permanently deletes the project, together with its repository
    files, the Omnia CI/CD variables, the `omnia-ci` token, the trigger, and the
    branch protection. Back up anything that you need from the project before
    you continue.

BuildStreaM never changes the group, the namespace, or your runner. A project
that BuildStreaM adopted is kept, and the cleanup removes only the resources
that the journal records as created.

Run only one of the following commands. The `--tags` values are mutually
exclusive.

=== "Using omnia.sh (recommended)"

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run build_stream --tags cleanup_external_gitlab
    ```

=== "Using ansible-playbook"

    ```bash title="Run on: OIM host"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/build_stream/playbooks
    ansible-playbook build_stream.yml --tags cleanup_external_gitlab
    ```

The `cleanup` tag runs this cleanup first, and then removes BuildStreaM. For the
complete BuildStreaM cleanup, see [Clean up the OIM](../../Operations/oim_cleanup.md).
To clean up only BuildStreaM, use `cleanup_build_stream`. Run
`cleanup_external_gitlab` first, because `cleanup_build_stream` deletes the
credentials that the GitLab cleanup needs.

The cleanup behaves as follows:

| Condition | Result |
|---|---|
| The setup journal does not exist. | BuildStreaM reports that no Omnia ownership state remains and stops before it calls GitLab. |
| The journal is readable, has `schema_version` 1, and lists resources. | The cleanup removes the BuildStreaM client credentials from the credential file first. It then removes only what the journal records as created. |
| The journal records the project as created. | The cleanup permanently deletes the project. If the token cannot delete the project, the cleanup removes the Omnia resources one by one and reports the project as preserved. |
| The journal records the project as adopted. | The cleanup keeps the project. It removes the variables, files, and branch protection that the journal records as created, the `omnia-ci` tokens, and the Omnia trigger. A trigger that existed before Omnia is kept. |
| The journal exists but is unreadable, malformed, or has an unsupported version. | The cleanup deletes nothing in GitLab. A warning lists the CI/CD variables to review and remove by hand if you want them removed: `GITLAB_API_TOKEN`, `BSM_API_URL`, `BSM_API_USERNAME`, `BSM_API_PASSWORD`, `BSM_API_CERT`, `BSM_LOG_TAIL_LINES`, `BSM_CLIENT_ID`, and `BSM_CLIENT_SECRET`. |
| A GitLab call fails, or GitLab is unreachable. | BuildStreaM keeps the journal and the trigger token file. Correct the cause and run the cleanup again. |
| The remote cleanup completes. | BuildStreaM removes the journal, the lock file, and the trigger token file from the OIM. |

By default, the cleanup also clears `gitlab_api_token` and `gitlab_project_id`
in the credential file. To keep the credential file, add
`-e cleanup_credentials=false`. To make the cleanup fail when the BuildStreaM
credentials are unavailable, add `-e gitlab_cleanup_strict=true`. The cleanup
summary states whether the project was deleted or preserved.

## Troubleshooting

- **Validation reports `gitlab_mode must be 'hosted' or 'external'`:** Set
  `gitlab_mode` explicitly in `build_stream_config.yml`.
- **Validation reports that `gitlab_external_url` or `gitlab_project_namespace`
  is required or invalid:** Provide an HTTPS URL, for example
  `https://gitlab.example.com`, and a group path such as `infra/omnia-builds`.
- **The CA certificate is rejected:** Confirm that the file exists, contains
  PEM certificates and no private key, is 1 MiB or smaller, is owned by root,
  and has mode `0644` or stricter.
- **GitLab is not reachable:** Verify that the OIM reaches the URL over HTTPS.
  BuildStreaM retries three times before it fails. Review the error detail
  that the failure reports.
- **The GitLab version is not supported:** Use GitLab 17.x, 18.x, or 19.x.
- **The token is missing scopes:** Create the token again with the `api` and
  `write_repository` scopes, and enter it with the credentials step.
- **The token user needs the Owner or Maintainer role:** Grant the user the
  Owner or Maintainer role on the group, and confirm that the group exists and
  is visible to the user.
- **A project with the same name already exists:** The project is not managed
  by Omnia. Change `gitlab_project_name` or `gitlab_project_namespace`. You
  can also add the marker `managed-by:omnia-buildstream` to the project
  description if Omnia must adopt the project.
- **No online runner is found:** Register a runner that is available to the
  project, and confirm that it is online. A project, group, or instance runner
  is accepted.
- **Pipeline jobs stay pending or fail at `apk add`:** Confirm that the runner
  is not paused, runs jobs without tags, and uses an Alpine-based image.
- **Pipeline jobs cannot reach the BuildStreaM API:** Confirm that the runner
  reaches `<build_stream_host_ip>:<build_stream_port>` and trusts the
  certificate that `BSM_API_CERT` holds.
- **Cleanup reports that the journal is unreliable:** Review the listed CI/CD
  variables in the project and remove the Omnia variables by hand.

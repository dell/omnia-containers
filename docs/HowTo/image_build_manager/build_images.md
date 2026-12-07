# Build OS Images

Build customized OS images for diskless cluster-node provisioning with
Omnia's Image Build Manager.

## Overview

The Image Build Manager can process RHEL 10.x catalog inputs to build boot
images for diskless cluster nodes. Catalog processing is not a product-support
classification for every RHEL 10.x point release. The documented validated
deployments use RHEL 10.2 on x86_64 nodes and RHEL 10.0 on
aarch64 nodes, as listed in the [Operating Systems Matrix](../../Reference/SupportMatrix/operating_systems.md).
Image Build Manager uses OpenCHAMI Image Thrillhouse as the build engine.

The Image Build Manager supports multi-version RHEL builds. It obtains each
required RHEL version from the catalog groups whose `type` is `baseos`, builds
a separate base image for each version, and associates compute images with the
version in their referenced `baseos` group. A functional layer whose name
begins with `baseos` supplies base packages directly. Image Build Manager keeps
the package lists separate by RHEL version only when the catalog provides a
`baseos`-prefixed layer for each version. If no such layer exists, it combines
the packages from all `baseos` groups and assigns that union to every
discovered RHEL version. A layer named
`os_rhel_<version>_<architecture>` is a compute layer, not a standalone base
layer.

Catalog keys containing `driver_group` are excluded from OS-image packages.
Omnia installs these hardware-specific drivers after the node boots during
provisioning. Their absence from a built image is expected.

!!! warning "Multi-family catalogs are not a supported image-build contract"

    The documented multi-version path covers RHEL 10.x versions within the
    RHEL family. Image Build Manager indexes base packages by OS version rather
    than by an OS-family/version pair. Do not build an Ubuntu, Rocky Linux,
    SLES, or other multi-family catalog merely because it passes catalog schema
    validation. Use only platform combinations verified against the active
    Repository Manager and Image Build Manager implementation.

The workflow:

1. Reads repository information from the Repository Manager's `repo_status.yml`.
2. Resolves packages from either `package_groups.yml` or a catalog JSON file.
3. Deploys a local OCI registry and, when selected, local MinIO S3 storage.
4. Builds one version-tagged base image for each required RHEL version and an
   image for each functional group, using the matching base-image version.
5. Uploads the kernel, initramfs, and root filesystem artifacts to S3.
6. Annotates and tags the OCI image of each functional group in the local
   registry. When `external_oci_registry` is set, it also pushes the image to
   Harbor. When `delete_local_registry_images_after_build` is `true`, it then
   deletes the local OCI images of the run.
7. Writes `build_status.yml` for the provisioning workflow.

In catalog mode, the workflow maintains a global image-group dictionary for
the project. Before rebuilding a functional group, it compares the group,
architecture, package hash, repository configuration, and image-build engine
with existing entries. A match is reused only when all recorded S3 artifacts
still exist.

The x86_64 images are built locally on the OIM. An aarch64 image must be built
natively on a separate aarch64 host; cross-architecture builds and emulation
are not supported.

## Prerequisites

- The OIM runs a documented validated RHEL version (10.2) and has at least
  50 GB of free disk space.
- Python 3.12 or later, `ansible-core` 2.21 or later, and Podman 5.8 or later
  are installed. Module initialization installs the Python and Ansible Galaxy
  dependencies declared by the Image Build Manager.
- The Repository Manager completed successfully and its repository URLs are
  reachable from the OIM.
- For catalog mode, [select or update the catalog](../main/update_catalog.md)
  and complete Repository Manager synchronization for that catalog before building
  images.
- If the catalog was generated or edited with the optional AI-assisted catalog
  authoring workflow, complete its source review, approval, and schema
  validation before activating it. Do not synchronize or build from a catalog
  that still contains unresolved packages, groups, sources, or compatibility
  findings. See
  [Author BuildStreaM Catalogs with AI-Assisted Skills](../build_stream/ai_catalog_authoring.md).
- Resolve every requested package dependency and repository mapping before the
  build. For each kernel-dependent driver, verify the intended target kernel,
  driver release, installation method, prerequisites, RHEL version,
  architecture, and consuming role. Do not substitute the OIM's running kernel
  for the target image kernel.
- For multi-version RHEL builds, ensure the Repository Manager has synchronized
  repositories for all RHEL versions present in the catalog.
- Run the playbooks on the OIM with privileges sufficient to create files
  under the path configured by `OMNIA_DATA_PATH` and under `/var/log/omnia`,
  manage systemd services and firewall rules, and run Podman.
- When host firewall policy blocks the required traffic, allow access to the
  S3 endpoint. Also allow TCP port 5000 from the ARM build host when building
  aarch64 images. Image Build Manager does not add these firewall rules during
  preparation.
- Before each build, Image Build Manager checks the free space of the volume
  that holds the local registry data. It warns when the free space is below
  `local_registry_min_free_gib` (20 GiB by default). The warning does not stop
  the build.
- (Optional) To push images to an external Harbor registry, meet the Harbor
  prerequisites in
  [External OCI registry](../../Reference/Configuration/image_build_manager_config.md#external-oci-registry). Keep the
  registry user name and password available for the credentials step.

Configure the following values in `/etc/omnia/omnia.env`. The `omnia.sh`
wrapper loads the installed file automatically. Direct `ansible-playbook`
execution requires the values to be exported; the activation helper shown in
the procedure loads them into the current shell.

| Variable | Requirement |
|----------|-------------|
| `SYSTEM_ADMIN_NIC_IPV4` | Required. IPv4 address assigned to the OIM administrative NIC. |
| `SYSTEM_HOSTNAME` | Required. Short hostname of the OIM. |
| `SYSTEM_DOMAIN_NAME` | Required. Domain name of the OIM. |
| `OMNIA_DATA_PATH` | Required. Root Omnia data path; the standard value is `/opt/omnia`. |
| `OMNIA_VERSION` | Required. Included in generated image names. |
| `OMNIA_PROJECT_NAME` | Optional. Defaults to `project_default`. |
| `CATALOG_FILE_PATH` | Required only in catalog mode. Absolute path to the catalog JSON file. |

For aarch64 images, also provide one network-reachable ARM64 host with:

- `uname -m` reporting `aarch64`.
- RHEL 10.x and Podman 5.8 or later.
- SSH port 22 reachable from the OIM.
- At least 30 GB free under `<OMNIA_DATA_PATH>/image_build_manager` on the ARM
  host.
- Access to the OIM Repository Manager, or internet access for the builder-image and
  `regctl` download fallbacks.

Whenever an ARM host is configured, the workflow requests and stores the
remote user's password. It uses that password to install the OIM SSH key when
passwordless access is not already configured.

### Input contract

Image Build Manager reads its domain-owned inputs from
`$OMNIA_DATA_PATH/image_build_manager/input/<OMNIA_PROJECT_NAME>/`. Main
initialization stages `image_build_config.yml` and `package_groups.yml` in
that project input directory.

| Domain input | When required | Contract |
|--------------|---------------|----------|
| `image_build_config.yml` | Always | Defines the Repository Manager output path, S3 provider, build engine, package source, build controls, optional aarch64 host, and optional external OCI registry. |
| `package_groups.yml` | `functional_groups_source: "config"` | Defines `os`, `os_version`, `base_packages`, and `functional_groups.<name>.packages`. Group names must end in `_x86_64` or `_aarch64` to be selected for that architecture. For multi-version builds, groups can declare an `os_version` field to associate compute packages with a specific RHEL version. If not specified, compute groups use the primary OS version. |
| `image_build_credentials.yml` | Prepare, credentials, build, execute, or the default untagged flow | Created and encrypted automatically with Ansible Vault. `s3_secret_key` is mandatory, `s3_access_id` is required for PowerScale, and `aarch64_ssh_password` is required when an aarch64 host is configured. `oci_registry_username` and `oci_registry_password` are required when `external_oci_registry` is set. |

The workflow also consumes the following upstream or external inputs. These
files are not stored in the Image Build Manager input directory.

| Upstream or external input | When required | Contract |
|----------------------------|---------------|----------|
| `repo_status.yml` | Build, execute, or the default untagged flow | Read from `repo_manager_output_path`. The default path is `<OMNIA_DATA_PATH>/repo_manager/output/<OMNIA_PROJECT_NAME>/repo_status.yml`. `overall_status` must be `success`; `repositories` must contain at least one non-empty x86_64 or aarch64 repository URL; and any configured Repository Manager certificate must exist. |
| [Catalog JSON](../main/update_catalog.md) | `functional_groups_source: "catalog"` | Read from the absolute path set in `CATALOG_FILE_PATH`. Packages are resolved through `catalog.functionallayer`, `catalog.groups`, and `catalog.packages`. Layer names beginning with `baseos` provide base packages directly. If none exists, the manager combines packages from all groups whose `type` is `baseos` and assigns that union to every discovered RHEL version. Each compute layer obtains its OS version from its referenced `baseos` group. Catalogs containing several RHEL versions require a distinct base OS group for each version. Keys containing `driver_group` are excluded from image packages and installed after boot during provisioning. |

For MinIO, leave `s3_configurations.endpoint_url` empty; the endpoint is set to
`http://<SYSTEM_ADMIN_NIC_IPV4>:9000`. For PowerScale, set the provider to
`powerscale` and provide a reachable HTTP or HTTPS endpoint. PowerScale is an
external backend, so Image Build Manager does not deploy or initialize it.
Before building, configure `s3cmd` and `/root/.s3cfg` on the OIM for that
endpoint, and ensure the `boot-images` and `efi` buckets exist. The supplied
credentials must allow object read/write and ACL updates. The bucket names
used by the workflow are fixed.

## Procedure

### Multi-version builds

Multi-version builds support RHEL 10.x versions within the RHEL family and
require a distinct group whose `type` is `baseos` for each RHEL version. Each
group must declare the applicable `os_version`, and
each compute layer must reference the group for its target version. To keep
base-package lists separate by version, provide a `baseos`-prefixed functional
layer for each version. If the catalog has no `baseos`-prefixed layer, Image
Build Manager combines the packages from all `baseos` groups and uses that
union for every discovered version. Layers named
`os_rhel_<version>_<architecture>` remain compute layers.

1. If the Image Build Manager was not initialized during OIM setup, initialize
   it through Main:

    !!! note "Optional after OIM setup"

        Skip this step if `./omnia.sh --setup-venv` completed without
        `--skip image_build_manager` or `--deps-only`. That setup command
        already runs `src/image_build_manager/domain-init.sh` and stages the
        Image Build Manager input files.

    ```bash title="Run on: OIM host"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --init image_build_manager
    ```

    Initialization installs the declared dependencies, creates the runtime and
    log directories, and stages `image_build_config.yml` and
    `package_groups.yml` in
    `<OMNIA_DATA_PATH>/image_build_manager/input/<OMNIA_PROJECT_NAME>/`.

    The initialization script resolves template placeholders in the staged config
    files:
    - `__OMNIA_DATA_PATH__` is replaced with the actual `OMNIA_DATA_PATH` value
    - `__PROJECT_NAME__` is replaced with the actual `OMNIA_PROJECT_NAME` value

    Dependency installation uses checksum-based caching. If the requirements files
    have not changed, the installation is skipped to save time. Use
    `--force-deps` with `./omnia.sh --init` or `./omnia.sh --setup-venv` to
    bypass the cache and force reinstallation.

    !!! warning

        If staged input files already exist, initialization asks before
        overwriting them. Review the prompt carefully to preserve local
        configuration changes.

2. Edit the staged `image_build_config.yml`. The following example shows all
   supported configuration fields:

    ```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
    repo_manager_output_path: "/opt/omnia/repo_manager/output/project_default/repo_status.yml"

    s3_configurations:
      provider: "minio"            # minio or powerscale
      endpoint_url: ""              # empty for minio; required for powerscale

    functional_groups_source: "catalog"    # config or catalog

    build_image:
      max_parallel: 0               # 0 builds all groups concurrently; maximum 64
      build_timeout: 7200            # 600 through 86400 seconds per build
      force_rebuild: false           # allow catalog dictionary or config cache reuse
      backup_s3_images: false        # config mode only: copy rebuilt artifacts to *_prev
      repo_ssl_verify: true          # enable repository SSL and GPG checks

    aarch64_inventory_host_ip: ""   # empty skips aarch64 builds
    aarch64_ssh_user: "root"

    # Optional. Remove the leading # to push images to Harbor. For all
    # fields, see the image_build_config.yml reference.
    # external_oci_registry:
    #   registry_type: "harbor"
    #   registry_protocol: "https"
    #   registry_hostname: "harbor.example.com"
    #   namespace_name: "hpc-images"
    #   auth_type: "basic"
    ```

    When using catalog mode with multiple RHEL versions, the Image Build
    Manager automatically:

    - Builds a separate base image for each RHEL version found in the catalog.
    - Uses separate version-specific base-package lists when the catalog
      contains a `baseos`-prefixed layer for every version. Otherwise, it uses
      the combined packages from all `baseos` groups for every version.
    - Associates each compute functional group with its declared `os_version`.
    - Uses version-specific repository configurations for each image build.

    !!! note "Driver packages are installed during provisioning"

        Image Build Manager excludes catalog keys containing `driver_group`
        from OS-image packages and reports them in a `Skipping driver groups`
        message. Omnia installs those drivers after boot during provisioning.

3. Configure one package-resolution mode:

    - For catalog mode, set `functional_groups_source: "catalog"` and set
      `CATALOG_FILE_PATH` in `/etc/omnia/omnia.env`. For the default catalog,
      use:

        ```bash title="File: /etc/omnia/omnia.env"
        CATALOG_FILE_PATH=${OMNIA_DATA_PATH}/catalog/catalog_rhel.json
        ```

        Do not rely on a shell-only override when using `omnia.sh`; the wrapper
        reloads the installed environment before running the domain.

        !!! note

            OIM setup copies the default catalog to
            `$OMNIA_DATA_PATH/catalog/catalog_rhel.json`. To build images for
            a different supported workload, architecture, or VAST combination,
            select the appropriate catalog from:

            ```text
            <OMNIA_SOURCE_PATH>/src/main/samples/catalogs/
            ```

            OIM setup does not copy these additional catalogs. Follow
            [Select or update the catalog](../main/update_catalog.md) to select
            and copy the required catalog to the runtime catalog directory,
            and then update `CATALOG_FILE_PATH` to reference that JSON file.

        If AI-assisted authoring produced the catalog, use only the reviewed
        and schema-valid final catalog. Do not use a draft from the temporary
        authoring working directory or a result that reports unresolved package
        composition, package metadata, repository URLs, or compatibility
        findings as verified catalog content. A `SCHEMA-DEGRADED` comparison is
        not a substitute for catalog schema validation.

    - For config mode, set `functional_groups_source: "config"` and edit the
      staged `package_groups.yml`. Retain the complete shipped `base_packages`
      list because those packages are installed in every image. Each
      architecture-matching key under `functional_groups` with a non-empty
      `packages` list selects another image and supplies the additional
      packages for that group. Entries with an empty list are skipped. Confirm
      that the existing `os` and `os_version` values match the synchronized
      repositories; do not replace the staged file with an abbreviated
      package list.

        ```yaml title="Edit the existing package_groups.yml (fragment)"
        # Keep the shipped os, os_version, and base_packages entries.
        functional_groups:
          slurm_node_rhel_10_0_x86_64:
            packages:
              - munge
              - slurm-slurmd
        ```

    Package names must be RPM package names available from a repository listed
    in `repo_status.yml`. Do not add a separate functional-group list to
    `image_build_config.yml`; the workflow derives the groups from the selected
    package source.

4. To build aarch64 images, set `aarch64_inventory_host_ip` and
   `aarch64_ssh_user` in `image_build_config.yml`. Leave the IP empty for an
   x86_64-only build.

5. Run the environment precheck. Choose one execution method; do not run both
   commands for the same operation.

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags precheck
        ```

        The wrapper loads the installed Omnia environment and activates the
        configured virtual environment before running the module playbook.

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml --tags precheck
        ```

        If `OMNIA_DATA_PATH` uses a nondefault value, activate
        `<OMNIA_DATA_PATH>/activate-omnia.sh` instead.

    The precheck verifies that the environment matches the OIM hostname,
    domain, administrative IP, and data path. It also reports whether the
    installed Omnia environment file and the default Repository Manager output are
    present.

6. Validate the Image Build Manager inputs:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags validate
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml --tags validate
        ```

    Validation checks the JSON schemas and cross-field rules for the main
    configuration and selected package source. It does not request
    credentials.

7. Prepare the build services:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags prepare
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml --tags prepare
        ```

    Supply the requested S3 secret key, PowerScale access ID when applicable,
    aarch64 SSH password when applicable, and registry user name and password
    when `external_oci_registry` is set. The credentials are stored in
    `image_build_credentials.yml` and encrypted with an automatically generated
    Vault key in `.image_build_credentials_key`.

    With MinIO selected, this step deploys `minio.service`, creates the `efi`
    and `boot-images` buckets, and configures their public-read policies. For
    PowerScale, local MinIO deployment and bucket initialization are skipped;
    the external S3 prerequisites described earlier must already be in place.
    The step always deploys the local OCI `registry.service` used by the image
    build and installs `regctl` v0.11.7. The installation verifies the SHA-256
    checksum of the download.

8. Build the images and write the output contract:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags build
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml --tags build
        ```

    The build validates `repo_status.yml`, resolves packages, builds x86_64
    images on the OIM, optionally builds aarch64 images on the configured ARM
    host, uploads the artifacts, and writes `build_status.yml`.

    To run preparation and the build in one invocation, omit the tag:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml
        ```

    Tags are mutually exclusive. Run one tag at a time, or no tag for the
    default prepare-and-build flow.

### Push images to an external OCI registry (optional)

To push the OCI image of every functional group to Harbor, add the `external_oci_registry` section and store the registry credentials before you build. Image Build Manager always builds into the local registry. The push to Harbor is an additional output.

!!! warning "Pushed images expose internal repository URLs"

    The images that Image Build Manager pushes contain the repository definitions and CA anchor files of your site. The files contain no credentials. Anyone who can pull an image from Harbor can read the internal repository URLs. Grant access to the Harbor project only to consumers that may see these URLs.

!!! note "Harbor content is built, not validated"

    Image Build Manager pushes images to Harbor after the build and before the validate stage. Do not treat Harbor content as validated.

1. Confirm the Harbor prerequisites that are listed in
   [External OCI registry](../../Reference/Configuration/image_build_manager_config.md#external-oci-registry).

2. Add the section to the staged `image_build_config.yml`:

    ```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
    external_oci_registry:
      registry_type: "harbor"
      registry_protocol: "https"
      registry_hostname: "harbor.example.com"
      registry_port: 443
      namespace_name: "hpc-images"
      auth_type: "basic"
      tls_verify: true
      ca_cert_path: "/etc/pki/tls/certs/registry-ca.pem"
      tag_policy: "overwrite"
      retry_count: 2
      timeout_seconds: 300
    ```

    For the description of each field, see
    [External OCI registry](../../Reference/Configuration/image_build_manager_config.md#external-oci-registry). Keep
    `tls_verify` set to `true`. The value `false` is for a self-signed lab
    registry only, and `registry_protocol: "http"` requires it.

3. Validate the inputs as described in step 6 of [Multi-version builds](#multi-version-builds). Validation rejects `registry_protocol: "http"` with `tls_verify: true`, a host name with an empty label, and a `ca_cert_path` that is not a readable file.

4. Store the registry credentials. The `prepare` step requests `oci_registry_username` and `oci_registry_password` when `external_oci_registry` is set. If you already ran `prepare`, run the `credentials` tag:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM host"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run image_build_manager --tags credentials
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM host"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/image_build_manager/playbooks
        ansible-playbook image_build_manager.yml --tags credentials
        ```

    Enter the Harbor user name or robot account name, and its secret. Image Build Manager stores both in `image_build_credentials.yml`, encrypted with Ansible Vault.

5. Run the build as described in step 8 of [Multi-version builds](#multi-version-builds).

During the build, Image Build Manager performs the following actions for the registry:

- Checks the registry before any build work. The check covers the TLS handshake, the authentication, and access to the Harbor project. Each request has a 30-second limit. A failed check stops the run, and no build starts.
- Builds as usual in the local registry, and then annotates the OCI image of each functional group in the local registry.
- Adds the release tag and, in catalog mode, the catalog-digest tag in the local registry.
- Copies every tag to `<registry_hostname>[:<registry_port>]/<namespace_name>/<OIM_hostname>/<image_name>`. The port is omitted when it is the default for the protocol. The OS-version tag is pushed last.
- Reads the digest of every pushed tag from Harbor. The digest must equal the local digest.
- Retries a transient failure (HTTP 429, HTTP 5xx, or a timeout) up to `retry_count` times. The wait between retries grows exponentially and does not exceed 60 seconds.

Each functional group image has its own repository. The image name carries the architecture suffix of the functional group.

#### Recover from a failed push

A push failure does not fail the build. Image Build Manager keeps the S3 artifacts and the local images, prints a warning, and records `registry_mode: local`, `push_status: failed`, and the error in `build_status.yml`. To recover, complete the following steps:

1. Read the `error` value in the `oci` section of `build_status.yml`. The value names the error class. For the causes and fixes, see [An image is not pushed to the external OCI registry](../../Troubleshooting/image_build_manager/image_build_manager.md#an-image-is-not-pushed-to-the-external-oci-registry).

2. Fix the cause.

3. Run the build again. Alternatively, copy the recorded local reference to Harbor by digest. Authenticate `regctl` to Harbor first:

    ```bash title="Run on: OIM host"
    /usr/local/bin/regctl image copy <local_repository>@<digest> <external_repository>:<tag>
    ```

Local images accumulate while pushes keep failing. To remove them, use the `cleanup_images` tag. For the procedure, see [Clean up built images](../../Operations/cleanup_built_images.md).

### Delete local registry images after the build (optional)

By default, the local registry keeps the OCI images of every build. To free disk space on the OIM, delete the images of a run at the end of the run. The next run pulls or rebuilds the base image.

!!! warning "Without Harbor, the deleted OCI image is not retained"

    When `external_oci_registry` is not set, the run deletes the OCI images of every functional group and no other registry holds them. The boot artifacts in S3 are not affected.

1. Confirm that the local registry deletion is enabled:

    ```bash title="Run on: OIM host"
    podman inspect --format '{{ .Config.Env }}' registry
    ```

    The output must contain `REGISTRY_STORAGE_DELETE_ENABLED=true`. Without it, the run deletes nothing and warns you to redeploy the registry with deletion enabled.

2. Set the flag in the staged `image_build_config.yml`:

    ```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
    delete_local_registry_images_after_build: true
    ```

3. Validate the inputs as described in step 6 of [Multi-version builds](#multi-version-builds). Without `external_oci_registry`, validation warns that the OCI image is not retained after the run.

4. Run the build as described in step 8 of [Multi-version builds](#multi-version-builds).

At the end of the run, Image Build Manager deletes the local OCI images and records the result in `build_status.yml`. For the outcome of each case, see [Local registry cleanup](../../Reference/Configuration/image_build_manager_config.md#local-registry-cleanup). Harbor images and S3 artifacts remain unchanged.

If the push to Harbor failed, the run keeps the local images and prints a warning that names them. Fix the cause as described in [Recover from a failed push](#recover-from-a-failed-push).

## Verification

1. Verify the output contract:

    ```bash title="Run on: OIM host"
    cat /opt/omnia/image_build_manager/output/project_default/build_status.yml
    ```

    If `OMNIA_DATA_PATH` or `OMNIA_PROJECT_NAME` is customized, use the
    resolved path:

    ```text
    ${OMNIA_DATA_PATH}/image_build_manager/output/${OMNIA_PROJECT_NAME}/build_status.yml
    ```

    Confirm all of the following:

    - The current build command completed successfully. A failed build can
      leave an earlier `build_status.yml` in place because the file is updated
      only after the status-writing step is reached.
    - `overall_status` is `success`.
    - `image_build_type` is `image-thrillhouse`. This is a fixed provenance
      marker that records the build engine; it is an output field, not a
      configurable parameter in `image_build_config.yml`.
    - `s3_configurations.endpoint_url` is the S3 HTTP or HTTPS endpoint and
      `s3_configurations.bucket` is `boot-images`.
    - Every expected architecture and functional group appears under
      `functional_group_images`.
    - For a multi-version catalog, the build log reports every expected RHEL
      version, and the local image registry contains a base-image tag for each
      version referenced by a compute layer.
    - Each compute group uses the base-image tag and repository set associated
      with the `os_version` of its referenced `baseos` group.
    - When separate base-package lists are required, the catalog contains a
      `baseos`-prefixed functional layer for every RHEL version. When none
      exists, verify that using the combined `baseos` package list for every
      version is acceptable for the intended nodes.
    - The build log reports catalog keys containing `driver_group` in the
      `Skipping driver groups` message. Verify those drivers after node
      provisioning rather than in the built image.
    - The approved authoring record contains no unresolved package dependency,
      repository mapping, platform-consumer, or driver/kernel findings for the
      image being built.
    - Every functional-group entry has non-empty `kernel`, `initrd`, and
      `image` values. These values are exact endpoint-relative object paths;
      they include the bucket name, omit `s3://` and the endpoint, and end in
      an artifact filename.
    - Every functional group whose OCI image was packaged has an `oci` section.
      With `external_oci_registry` set, a successful push reports
      `registry_mode: external` and `push_status: pushed`. A failed push
      reports `registry_mode: local`, `push_status: failed`, and an `error`
      value.

    A successful build produces a `build_status.yml` with this form:

    ```yaml title="Expected structure"
    overall_status: "success"
    image_build_type: "image-thrillhouse"
    s3_configurations:
      endpoint_url: "http://10.20.0.1:9000"
      bucket: "boot-images"
    functional_group_images:
      - x86_64:
          - functional_group: "slurm_node_rhel_10_0_x86_64"
            kernel: "boot-images/slurm_node_rhel_10_0_x86_64/<image-name>-imgth/10.0/vmlinuz"
            initrd: "boot-images/slurm_node_rhel_10_0_x86_64/<image-name>-imgth/10.0/initramfs.img"
            image: "boot-images/slurm_node_rhel_10_0_x86_64/<image-name>-imgth/10.0/rootfs.squashfs"
    ```


    When `external_oci_registry` is set, the entry of each pushed image also contains an `oci` section:

    ```yaml title="Expected oci section (fragment)"
            oci:
              registry_mode: "external"
              reference: "<local_repository>:<tag>"
              external_reference: "harbor.example.com/<harbor_project>/<OIM_hostname>/<image_name>:<tag>"
              digest: "sha256:<digest>"
              push_status: "pushed"
              pushed_at: "<YYYY-MM-DDTHH:MM:SSZ>"
              architecture: "amd64"
              retained: true
              tags:
                - "<os_version_tag>"
                - "<release_tag>"
    ```

    Without `external_oci_registry`, the section reports `registry_mode: "local"` and `push_status: "not_configured"`, and it has no `external_reference` or `pushed_at` value. When the run deletes the local images without Harbor, `retained` is `false` and `reference` is absent. For the complete field list, see the [Image Build Manager domain contract](../../Reference/domain_contracts/image_build_manager_contract.md#oci-section).

    Build an artifact URL by joining the values exactly once:

    ```text
    <s3_configurations.endpoint_url>/<kernel|initrd|image path>
    ```

    The workflow also writes a versioned copy named
    `build_status_<OMNIA_VERSION>_<YYYYMMDD_HHMM>.yml` beside the latest file.

    In catalog mode, it also writes the same result below the composite
    catalog identity:

    ```text
    ${OMNIA_DATA_PATH}/image_build_manager/output/${OMNIA_PROJECT_NAME}/<identifier>-v<version>/build_status.yml
    ```

2. Verify the build artifacts and services:

    ```bash title="Run on: OIM host"
    s3cmd ls -r s3://boot-images
    systemctl status registry.service
    ```

    When using MinIO, also verify:

    ```bash title="Run on: OIM host"
    systemctl status minio.service
    s3cmd ls
    ```

    The bucket listing must include `s3://boot-images` and `s3://efi`.

3. If verification fails, inspect the logs:

    - Main playbook log: `/var/log/omnia/image_build_manager/image_build_manager.log`
    - Runtime and per-image logs:
      `${OMNIA_DATA_PATH}/image_build_manager/log/${OMNIA_PROJECT_NAME}/`

4. For a catalog-mode build, inspect the global dictionary:

    ```text
    ${OMNIA_DATA_PATH}/image_build_manager/output/${OMNIA_PROJECT_NAME}/image_group_dictionary.json
    ```

    Each reusable entry records its package hash, functional group,
    architecture, owning image-group identifier, and kernel, initramfs, and
    root filesystem paths. A `.json.bak` recovery copy is retained after a
    valid dictionary is replaced.

## Next steps

- Continue to the [provisioning workflow](../orchestrator/provision_nodes.md).
  It consumes `build_status.yml` to validate images and create the
  `boot-service` configurations used during PXE boot.
- Retain `build_status.yml` and its S3 artifacts while they are needed for
  provisioning. The full cleanup flow removes the local services,
  credentials, build output, and local MinIO and registry data. It does not
  remove object data from an external PowerScale backend.
- When package inputs change, run the build again. Set `force_rebuild: true`
  when catalog dictionary or configuration-cache reuse must be bypassed. In
  configuration mode only, set `backup_s3_images: true` to preserve rebuilt
  compute artifacts under `*_prev`. Catalog mode does not create `_prev`
  copies.
- Use [Clean up built images](../../Operations/cleanup_built_images.md) to
  remove selected or all image artifacts while preserving Image Build Manager
  services and configuration.
- Review the [external OCI registry settings](../../Reference/Configuration/image_build_manager_config.md#external-oci-registry)
  when you change the Harbor project, the tag policy, or the retry limits.

## Troubleshooting

- **A required environment variable is reported as missing**: When using
  `omnia.sh`, confirm that OIM setup installed the correct values in
  `/etc/omnia/omnia.env`. When running `ansible-playbook` directly, export
  `SYSTEM_ADMIN_NIC_IPV4`, `SYSTEM_HOSTNAME`, `SYSTEM_DOMAIN_NAME`,
  `OMNIA_DATA_PATH`, and `OMNIA_VERSION` in the same shell. Run the `precheck`
  tag again. If the administrative IP check fails, confirm that the address is
  assigned to a local OIM interface.

- **`repo_status.yml` is missing or rejected**: Confirm that
  `repo_manager_output_path` points to the Repository Manager output for the current
  project. The file must report `overall_status: "success"`, contain at least
  one usable x86_64 or aarch64 repository URL, and reference an existing certificate when
  `repo_manager.certificates.server_crt` is set. The build also fails when a
  listed repository URL is unreachable.

- **Catalog validation fails**: Follow
  [Select or update the catalog](../main/update_catalog.md) and confirm that
  `CATALOG_FILE_PATH` resolves to an existing JSON file. Confirm that it contains
  `functionallayer`, `groups`, and `packages` data and that its layer names end
  in the architecture being built. Names beginning with `baseos` are treated
  as standalone base layers; when none exists, the manager obtains base
  packages directly from groups whose `type` is `baseos`. For an AI-generated
  or edited catalog, return to
  [AI-Assisted Catalog Authoring](../build_stream/ai_catalog_authoring.md),
  correct every reported error or unresolved item, and repeat schema validation
  before Repository Manager synchronization or image build.

- **A multi-family catalog passes schema validation but cannot be built**:
  Schema validation does not establish Image Build Manager support for an
  arbitrary OS family. Use a validated RHEL 10.x catalog supported by the
  active Repository Manager and Image Build Manager release. Keep other
  OS-family combinations as drafts until their package-provider and consumer
  contracts are implemented and verified.

- **A required RHEL version has no repositories**: Confirm that
  `repo_status.yml` contains a nonempty
  `repositories.<version>.<architecture>` map for every version and
  architecture referenced by the resolved compute layers. Synchronize the
  missing context with Repository Manager and rerun the build.

- **A version-specific base image is not built**: Confirm that the catalog has
  a distinct group with `type: "baseos"` and the expected `os_version`, that
  its packages provide a source for the architecture being built, and that the
  applicable compute layers reference that group. If the catalog uses a
  standalone base layer, also confirm that its name begins with `baseos` and
  ends with the target architecture.

- **A compute image uses the wrong RHEL version**: Confirm that the compute
  layer references exactly the intended version's `baseos` group. Image Build
  Manager uses the first OS version resolved from that base OS reference and
  otherwise falls back to the catalog's primary OS version.

- **Different RHEL versions contain the same base packages**: Confirm that the
  catalog contains a `baseos`-prefixed functional layer for each version. When
  no such layer exists, Image Build Manager combines the packages from all
  `baseos` groups and assigns that union to every discovered version.

- **Driver packages are absent from the built image**: Review the build log for
  the `Skipping driver groups` message. Catalog keys containing `driver_group`
  are intentionally excluded from the OS image. Continue with provisioning,
  and verify that Omnia installs the required drivers after the node boots.

- **No functional groups are found in config mode**: Confirm that
  `package_groups.yml` contains at least one key under `functional_groups` with
  the `_x86_64` or `_aarch64` suffix for the target architecture. Functional
  groups are not read from `image_build_config.yml`.

- **A package cannot be resolved**: Use the RPM package name rather than a
  command or binary name. Confirm that the package is available through one of
  the repository URLs in `repo_status.yml`, and synchronize the missing
  package in the Repository Manager when necessary.

- **MinIO or registry preparation fails**: Check
  `systemctl status minio.service` or `systemctl status registry.service`. The
  local endpoints use ports 9000 and 9001 for MinIO and port 5000 for the OCI
  registry. The registry uses HTTP; if `regctl` attempts HTTPS, configure it
  with:

    ```bash title="Run on: OIM host"
    /usr/local/bin/regctl registry set --tls disabled <SYSTEM_ADMIN_NIC_IPV4>:5000
    ```

- **The PowerScale endpoint is rejected**: Confirm that
  `s3_configurations.provider` is `powerscale`, `endpoint_url` is a reachable
  HTTP or HTTPS URL, and the Vault-encrypted credentials contain a non-empty
  `s3_access_id` and `s3_secret_key`. Also confirm that `s3cmd` uses the
  matching endpoint and credentials through `/root/.s3cfg`, and that the
  `boot-images` and `efi` buckets already exist.

- **An aarch64 build fails before image creation**: Confirm that the configured
  host responds to ping, port 22 is open, `uname -m` returns `aarch64`, and SSH
  credentials are correct. If the builder image or `regctl` cannot be obtained,
  make the OIM Repository Manager reachable from the ARM host or provide internet
  access for the fallback download.

- **A build fails or times out**: Review the per-image log in
  `${OMNIA_DATA_PATH}/image_build_manager/log/${OMNIA_PROJECT_NAME}/`.
  Increase
  `build_image.build_timeout` within its supported range or reduce
  `build_image.max_parallel` when the OIM does not have enough resources for
  concurrent builds.

- **A catalog dictionary entry is not reused**: Confirm that
  `build_image.force_rebuild` is `false`, the functional group and
  architecture match, and every recorded kernel, initramfs, and root
  filesystem object still exists in S3. A missing object causes a rebuild.

- **The catalog-specific status file is missing**: Confirm that
  `functional_groups_source` is `catalog` and that the selected catalog has
  nonempty `identifier` and `version` fields. Configuration mode writes only
  the project-level status files.

- **The external OCI registry precheck fails**: The run stops before any build
  work and names the failing check. Confirm the registry host, port, protocol,
  credentials, and Harbor project. For each message, see
  [The external OCI registry precheck fails](../../Troubleshooting/image_build_manager/image_build_manager.md#the-external-oci-registry-precheck-fails).

- **An image is not pushed to the external OCI registry**: The build succeeds,
  and the `oci` section of `build_status.yml` reports `push_status: failed`.
  Read the `error` value for the error class. For the causes and fixes, see
  [An image is not pushed to the external OCI registry](../../Troubleshooting/image_build_manager/image_build_manager.md#an-image-is-not-pushed-to-the-external-oci-registry).

- **Local images are retained although cleanup is enabled**: Read the warning in
  the build log. For each warning and its fix, see
  [Local images are retained although cleanup is enabled](../../Troubleshooting/image_build_manager/image_build_manager.md#local-images-are-retained-although-cleanup-is-enabled).

- **A build warns about low registry space**: Free space on the volume that
  holds the local registry data, or lower `local_registry_min_free_gib`. The
  build continues.

- **Repository TLS verification fails**: Correct the certificate path in
  `repo_status.yml` and install a valid certificate. For repositories that use
  self-signed certificates, the input contract also supports setting
  `build_image.repo_ssl_verify: false`.

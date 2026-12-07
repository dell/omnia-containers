# image_build_config.yml

This file configures the Image Build Manager S3 backend, upstream Repo
Manager output, functional-group source, build controls, optional ARM build
host, and optional external OCI registry. Image Thrillhouse is the fixed build engine; no engine selection field is
required or accepted.

## Location

```text
$OMNIA_DATA_PATH/image_build_manager/input/$OMNIA_PROJECT_NAME/image_build_config.yml
```

## Parameters

| Parameter | Type | Required | Source value or constraint |
|---|---|---|---|
| `repo_manager_output_path` | string | Yes | Full path to `repo_status.yml` produced by Repository Manager. |
| `s3_configurations.provider` | string | Yes | `minio` or `powerscale`. |
| `s3_configurations.endpoint_url` | string | Yes | Empty for MinIO; valid HTTP(S) URL for PowerScale. |
| `functional_groups_source` | string | Yes | `config` or `catalog`; source value is `catalog`. |
| `build_image.max_parallel` | integer | Yes | 0 through 64; `0` means unlimited. |
| `build_image.build_timeout` | integer | Yes | 600 through 86400 seconds. |
| `build_image.force_rebuild` | boolean | Yes | `false` permits catalog dictionary or config-cache reuse; `true` bypasses reuse and rebuilds requested groups. |
| `build_image.backup_s3_images` | boolean | Yes | In config mode, copy rebuilt S3 image artifacts to `_prev`; catalog mode does not create `_prev`. |
| `build_image.repo_ssl_verify` | boolean | Yes | Enable SSL and GPG verification for RPM repositories. |
| `aarch64_inventory_host_ip` | IPv4 string | No | Empty disables aarch64 builds. |
| `aarch64_ssh_user` | string | Conditional | Required when an ARM host IP is provided; source value is `root`. |
| `external_oci_registry` | object | No | Connection settings for an external Harbor registry. Omit the section to keep the images in the local registry only. |
| `external_oci_registry.registry_type` | string | Conditional | Required when the section is present. `harbor` is the only accepted value. |
| `external_oci_registry.registry_protocol` | string | Conditional | Required when the section is present. `http` or `https`. `http` is accepted only with `tls_verify: false`. |
| `external_oci_registry.registry_hostname` | string | Conditional | Required when the section is present. Host name or IPv4 address, up to 253 characters. Empty labels (`..`) are rejected. |
| `external_oci_registry.registry_port` | integer | No | 1 through 65535. The default is 443 for `https` and 80 for `http`. |
| `external_oci_registry.namespace_name` | string | Conditional | Required when the section is present. Name of an existing Harbor project, up to 255 characters. Use lowercase letters and digits, separated by `.`, `_`, or `-`. |
| `external_oci_registry.auth_type` | string | Conditional | Required when the section is present. `basic` is the only accepted value (user name or robot account name, and secret). |
| `external_oci_registry.tls_verify` | boolean | No | Default `true`. Set to `false` only for a self-signed lab registry. |
| `external_oci_registry.ca_cert_path` | string | No | Absolute path to a PEM certificate authority (CA) bundle. The file must exist and be readable on the OIM. |
| `external_oci_registry.tag_policy` | string | No | `overwrite` or `fail_if_exists`. Default `overwrite`. See [Tag policy](#tag-policy). |
| `external_oci_registry.retry_count` | integer | No | 0 through 5. Retries for each transient failure of a registry operation. Default `2`. |
| `external_oci_registry.timeout_seconds` | integer | No | 30 through 3600 seconds for each registry operation. Default `300`. |
| `delete_local_registry_images_after_build` | boolean | No | Default `false`. When set to `true`, the run deletes its local OCI images at the end of the run. See [Local registry cleanup](#local-registry-cleanup). Without `external_oci_registry`, validation warns that the OCI image is not retained after the run. |
| `local_registry_min_free_gib` | integer | No | 0 through 100000 GiB. Default `20`. A build warns when the local registry volume has less free space. The warning never fails the build. |

Unknown properties are rejected. S3 bucket names are fixed by the source and
are not configuration fields.

## Usage example

```yaml title="File: /opt/omnia/image_build_manager/input/project_default/image_build_config.yml"
repo_manager_output_path: "/opt/omnia/repo_manager/output/project_default/repo_status.yml"

s3_configurations:
  provider: "minio"
  endpoint_url: ""


build_image:
  max_parallel: 0
  build_timeout: 7200
  force_rebuild: false
  backup_s3_images: false
  repo_ssl_verify: true

functional_groups_source: "catalog"

aarch64_inventory_host_ip: ""
aarch64_ssh_user: "root"

# external_oci_registry:
#   registry_type: "harbor"
#   registry_protocol: "https"
#   registry_hostname: "harbor.example.com"
#   registry_port: 443
#   namespace_name: "hpc-images"
#   auth_type: "basic"
#   tls_verify: true
#   ca_cert_path: "/etc/pki/tls/certs/registry-ca.pem"
#   tag_policy: "overwrite"
#   retry_count: 2
#   timeout_seconds: 300
# delete_local_registry_images_after_build: false
# local_registry_min_free_gib: 20
```

The credential workflow stores S3, ARM SSH, and external registry secrets in
the encrypted `image_build_credentials.yml`; do not add them here.

`build_image.force_rebuild` is the only image-reuse control for both direct
Image Build Manager runs and BuildStreaM-triggered runs. Do not add a duplicate
execution-mode or rebuild setting to `build_stream_config.yml`.

## External OCI registry

When you set `external_oci_registry`, Image Build Manager pushes the OCI image of every functional group to the Harbor project after the build. Without the section, the images stay in the local registry on the OIM, unless you enable [local registry cleanup](#local-registry-cleanup). This file holds connection settings only. Image Build Manager requests `oci_registry_username` and `oci_registry_password` and stores them in `image_build_credentials.yml`.

!!! warning "Pushed images expose internal repository URLs"

    The images that Image Build Manager pushes contain the repository definitions and CA anchor files of your site. The files contain no credentials. Anyone who can pull an image from Harbor can read the internal repository URLs. Grant access to the Harbor project only to consumers that may see these URLs.

Before you run a build with `external_oci_registry`, confirm the following:

- The Harbor project named by `namespace_name` exists. Omnia does not create or administer Harbor projects.
- The Harbor user or robot account has pull and push permission on the project.
- With `tag_policy: overwrite`, the project allows Image Build Manager to rewrite existing tags on rebuilds. Disable tag immutability for the repository.
- The OIM reaches the registry host and port. The precheck stops the run if the connection is not established within 30 seconds.

### Tag policy

Image Build Manager pushes up to three tags for each image: the OS-version tag, the release tag, and, in catalog mode, a catalog-digest tag. The OS-version tag is always repointed to the new image. The `tag_policy` value controls the release and catalog-digest tags that already exist in Harbor:

- `overwrite`: Image Build Manager replaces the tag.
- `fail_if_exists`: Image Build Manager skips a tag that holds the same digest. A tag that holds a different digest fails the push with the error class `tag_exists`.

If the Harbor project enforces tag immutability, a push that rewrites a tag fails with the error class `immutable_tag`.

### Push failures

A failed push does not fail the build. Image Build Manager keeps the S3 artifacts and the local images, and records the error in the `oci` section of `build_status.yml`. For the procedure and the recovery steps, see [Build OS Images](../../HowTo/image_build_manager/build_images.md#push-images-to-an-external-oci-registry-optional).

## Local registry cleanup

By default, the local registry on the OIM keeps the OCI images of every build. Set `delete_local_registry_images_after_build` to `true` to delete the images of the run from the local registry at the end of the run. Omnia never deletes images in Harbor or artifacts in S3.

The outcome depends on whether you configured Harbor and on the result of the push:

| Case | Local OCI images | `oci.retained` |
|---|---|---|
| `external_oci_registry` is not set | Deleted. A warning states that the OCI image is not retained after the run. | `false`, and the `reference` value is absent |
| `external_oci_registry` is set, and the push of every tag was verified | Deleted. | `true` |
| `external_oci_registry` is set, and the push failed | Kept. A warning names the retained images. | `true` |
| Packaging of the image did not complete | Kept. A warning names the retained images. | Not reported (the section holds only `error`) |

The run deletes only the tags that it wrote, and only while a tag still resolves to the image that the run recorded. A tag that another run repointed stays. The run deletes the shared base image only when it deletes every image of the run. Registry garbage collection runs after any deletion. Both happen only when no other Image Build Manager run is active. Otherwise a warning states that both wait for a later build.

The local registry must run with `REGISTRY_STORAGE_DELETE_ENABLED=true`. The registry that Image Build Manager deploys sets this value. Without it, the run deletes nothing and warns you to redeploy the registry with deletion enabled.

A failed delete or a failed garbage collection does not fail the build. An image that Omnia could not delete stays `retained: true`. For the procedure, see [Build OS Images](../../HowTo/image_build_manager/build_images.md#delete-local-registry-images-after-the-build-optional).

## Related configuration

- [Package groups](package_groups.md)
- [Image Build Manager contract](../domain_contracts/image_build_manager_contract.md)
- [Build OS Images](../../HowTo/image_build_manager/build_images.md)

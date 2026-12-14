# Configure Hybrid Flexible Groups

You can use a catalog for the predefined groups and define flexible groups
(`fg_`) without a catalog entry. This page calls that case the hybrid case. It
is a secondary path. The catalog flow stays the default.

## Overview

| Deployment | Flexible groups | How Orchestrator identifies a flexible group |
|---|---|---|
| Pure or mixed | Every flexible group is defined in the catalog. | The catalog entry. See [AI-Assisted Catalog Authoring](../build_stream/ai_catalog_authoring.md) for creating catalog-defined flexible groups. |
| Hybrid | A flexible group has no catalog entry. | The PXE mapping, the group name rule, `functional_group_config.yml`, `build_status.yml`, and `package_groups.yml`. |

`package_groups.yml` defines the package list for hybrid flexible groups (a
fallback when no catalog entry exists). The `functional_groups` section maps
group names to package specifications. See
[package_groups.yml](../../Reference/Configuration/package_groups.md).

In the hybrid case, Orchestrator validation accepts a flexible group when all
of the following are true:

- The name matches `fg_<label>_<os>_<version>_<arch>`, for example
  `fg_gpu_rhel_10_0_x86_64`.
- The group appears in the PXE mapping file.
- The group has an entry in `functional_group_config.yml`.
- `build_status.yml` has an image entry that matches the group by name prefix
  and architecture. A group with a complete `image_override` needs no image
  entry, and the image match is skipped for it.

The limit of ten flexible groups counts catalog-defined groups and groups
without a catalog entry together. A deployment with no flexible group validates
as before.

## Prerequisites

- The catalog for the predefined groups is available. The catalog still
  supplies the Kubernetes, container runtime, and CUDA versions that
  Orchestrator reads. Omnia does not check that these versions agree with the
  packages you list in `package_groups.yml`.
- Repository Manager synchronizes every repository that holds packages of the
  flexible group. See [Repository policy for air-gapped sites](#repository-policy-for-air-gapped-sites).
- You can run the `omnia.sh` flow on the OIM. BuildStreaM cannot register a
  group without a catalog entry.

## Build all images in one run

Build every image of the deployment, predefined and flexible, in one Image
Build Manager run with `functional_groups_source: "config"`. The run reads
`package_groups.yml`, so one project-level `build_status.yml` lists all images.

!!! warning

    Do not build the predefined groups in catalog mode and the flexible groups
    in config mode in two runs. Each run replaces `build_status.yml`, so the
    images of the first run are lost.

1. Set the source in the staged `image_build_config.yml`:

    ```yaml title="File: image_build_config.yml (fragment)"
    functional_groups_source: "config"
    ```

2. Add every group to the staged `package_groups.yml`. Keep the shipped `os`,
   `os_version`, and `base_packages` entries.

    ```yaml title="File: package_groups.yml (fragment)"
    functional_groups:
      slurm_control_node_rhel_10_0_x86_64:
        packages:
          - slurm-slurmctld
      fg_gpu_rhel_10_0_x86_64:
        packages:
          - cuda-toolkit
          - nvidia-driver
    ```

    For the file format, see [package_groups.yml](../../Reference/Configuration/package_groups.md).
    For the build procedure, see [Build OS Images](../image_build_manager/build_images.md).

3. Build the images:

    ```bash title="Run on: OIM"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run image_build_manager
    ```

## Configure the group

1. Define the group in `functional_group_config.yml`. See
   [Configure Flexible Functional Groups](configure_flexible_functional_groups.md#configure-the-group).
2. Set `FUNCTIONAL_GROUP_NAME` to the group name for each node in
   `pxe_mapping_file.csv`.
3. Validate the inputs:

    ```bash title="Run on: OIM"
    cd <OMNIA_SOURCE_PATH>/src/main
    ./omnia.sh --run orchestrator --tags validate
    ```

   An unmatched group is rejected before any change is made. The message names
   the group and the missing item: the PXE mapping entry, the
   `functional_group_config.yml` entry, or the `build_status.yml` image entry.
4. Provision the nodes and run `manage-functional-group` as described in
   [Configure Flexible Functional Groups](configure_flexible_functional_groups.md).
   The operation does not fail because the catalog has no entry for the group.
   It does require the mapping, `functional_group_config.yml`, and
   `build_status.yml` for the group.
5. Validate the deployed nodes. See [Validate Flexible Group Nodes](validate_flexible_group_nodes.md).

## Repository policy for air-gapped sites

Packages of a flexible group in the hybrid case must come from RPM
repositories that Repository Manager synchronizes. The catalog references such
a repository through `reponame`, the repository name under `repositories` in
`repo_manager_config.yml`.

On an air-gapped OIM, a repository that holds these packages must use policy
`always` with caching disabled. In `repo_manager_config.yml`, set `policy:
always` and `caching: false` for the repository. Repository Manager then
downloads all packages when it synchronizes, which Pulp calls `immediate`.
Otherwise, list the packages in the catalog.

```yaml title="File: repo_manager_config.yml (fragment)"
repositories:
  "10.0":
    x86_64:
      gpu_extras:
        url: "https://mirror.example/gpu/x86_64/"
        gpgkey: "https://mirror.example/keys/RPM-GPG-KEY-GPU"
        policy: always
        caching: false
```

With policy `partial` or caching enabled, packages are fetched only when a
client asks for them, so they are not available to an air-gapped site. The
validation tests then report the package as missing and name it.

For the file format, see [repo_manager_config.yml](../../Reference/Configuration/repo_manager_config.md).

## Limits

- BuildStreaM does not validate a group without a catalog entry. Use
  [Validate Flexible Group Nodes](validate_flexible_group_nodes.md).
- Mixing catalog-built images and externally ingested images in the same
  project is not supported.
- Building some groups in catalog mode and others in config mode in one project
  is not supported.
- Flexible groups are supported for Slurm worker (compute) nodes only. Slurm
  controllers and Kubernetes control nodes are not supported as flexible
  groups.

## Troubleshooting

See [Flexible functional group issues](../../Troubleshooting/orchestrator/flexible_functional_groups.md#hybrid-group-is-rejected).

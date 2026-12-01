
# omnia_config.yml

This file controls the deployment of Slurm and Kubernetes across cluster nodes.

## Parameter reference
### Slurm Configuration Parameters

--8<-- "html/omnia_config-slurm_cluster.html"

This release supports one Slurm cluster configuration. When Slurm is enabled,
supply one item in `slurm_cluster`; the current implementation reads only the
first item and does not process additional items. `vast_storage_name` is
optional. When it is empty or omitted, Orchestrator uses the `nfs_storage_name` of the Slurm
cluster for shared-data and HPC-tools paths and skips the standard mount whose
`name` is `vast_storage`. When set, `vast_storage_name` must exactly match one
mount `name` in `storage_config.yml`.

!!! note "VAST storage is not enabled by default"

    The default `omnia_config.yml` and `storage_config.yml` do not include a
    VAST storage entry. With the default input, Orchestrator uses the NFS share
    named by `nfs_storage_name` for Slurm shared data and HPC tools. To use a
    separate VAST mount, set `vast_storage_name: vast_storage` in the
    `slurm_cluster` entry and add a matching `vast_storage` mount to
    `storage_config.yml`. For the steps, see
    [Configure Mounts](../../HowTo/orchestrator/configure_storage.md).

#### Custom Slurm configuration sources

The optional `config_sources` mapping supplies custom Slurm configuration
values. Each child accepts either an inline key-value mapping or an absolute
path to a configuration file that is readable on the OIM. Relative paths and
environment-variable expressions are not supported. Unknown child names are
rejected.

| Child | Generated configuration file | Accepted value |
|---|---|---|
| `slurm` | `slurm.conf` | Inline mapping or absolute file path |
| `slurmdbd` | `slurmdbd.conf` | Inline mapping or absolute file path |
| `cgroup` | `cgroup.conf` | Inline mapping or absolute file path |
| `gres` | `gres.conf` | Inline mapping or absolute file path |
| `acct_gather` | `acct_gather.conf` | Inline mapping or absolute file path |
| `helpers` | `helpers.conf` | Inline mapping or absolute file path |
| `job_container` | `job_container.conf` | Inline mapping or absolute file path |
| `mpi` | `mpi.conf` | Inline mapping or absolute file path |
| `oci` | `oci.conf` | Inline mapping or absolute file path |
| `topology` | `topology.conf` | Inline mapping or absolute file path |
| `burst_buffer` | `burst_buffer.conf` | Inline mapping or absolute file path |

By default, file-based configuration is merged with generated defaults. Set
`skip_merge: true` in the same `slurm_cluster` entry when file-path values must
replace the generated defaults. Inline mappings continue to merge with the
defaults, and one `config_sources` mapping can contain both value forms.

### Kubernetes Configuration Parameters

--8<-- "html/omnia_config-k8s_cluster.html"

PowerScale CSI is controlled by `enable_powerscale_csi` on the
`service_k8s_cluster` selected with `deployment: true`. The optional Boolean
defaults to `false`. When set to `true`, both
`csi_powerscale_driver_secret_file_path` and
`csi_powerscale_driver_values_file_path` are required and must identify
existing regular files by absolute path. Catalog membership and populated file
paths do not enable CSI when the flag is `false` or omitted.

The optional `csi_powerscale_mount_options` parameter sets the NFS mount
options for PowerScale CSI volumes. Orchestrator writes them to
`/etc/nfsmount.conf` in the CSI PowerScale node plugin (`isilon-node`), so they
apply when the driver mounts a volume. Orchestrator does not set them as `ps01`
StorageClass `mountOptions`, because the driver reapplies StorageClass options
on a bind-mount remount, where options such as `rsize` and `wsize` fail.

- The default is `rsize=1044480,wsize=1044480,nosharecache`. Omitting the
  parameter applies the default. RHEL 10.x clients can return Input/output
  errors on PowerScale volumes at the negotiated 1 MiB transfer size.
- Keep the `rsize` and `wsize` options when the PowerScale cluster runs an OneFS
  release earlier than 9.15.0.0, except 9.7.1.15, 9.10.1.9, 9.13.1.1, and
  9.14.0.1. Those releases and 9.15.0.0 and later include a fix, so the default
  NFSv4.2 configuration works without the adjustment.
- Set the value to `""` to use the NFS client defaults.
- If `rsize` is set, `wsize` must also be set, and the reverse. Each value must
  be an integer greater than 0 and less than 1048576 (1 MiB). Options cannot
  contain spaces.
- The options apply when the CSI PowerScale driver is deployed. To change them
  after deployment, clean up the NFS share and redeploy the Orchestrator with
  the changed value, then restart existing pods so they remount their volumes.

When service Kubernetes is configured, set `deployment: true` on exactly one
`service_k8s_cluster` item. Other entries may remain in the list with
`deployment: false`, but Orchestrator deploys only the selected item. Input
validation rejects configurations with no selected cluster or with multiple
entries marked `true`. When the PXE mapping selects Kubernetes functional
groups, the item selected with `deployment: true` must define a nonempty
`nfs_storage_name` that exists in `storage_config.yml`. Retained entries with
`deployment: false` are not deployed and need not define that storage name.

For the deployed cluster, `pod_external_ip_range`, `k8s_service_addresses`,
and `k8s_pod_network_cidr` must be valid, mutually non-overlapping IPv4
ranges. The service and pod CIDRs must be canonical networks and must not
overlap a physical network in `network_spec.yml`. The external pool must not
overlap a DHCP pool or contain an OIM address or any `ADMIN_IP`, `BMC_IP`, or
`IB_IP` from the PXE mapping file.

The `k8s_bootstrap_token_ttl` parameter controls the duration for which
kubeadm bootstrap tokens remain valid. Bootstrap tokens are used by worker and
control-plane nodes to authenticate when joining the cluster. After this
duration, tokens are automatically deleted and operators must regenerate them
by running the refresh script on the first control-plane node:
`<nfs_k8s_mount_point>/generate-control-plane-join.sh` (e.g.,
`/opt/omnia/k8s_mount/generate-control-plane-join.sh`). Acceptable formats
are Go duration strings accepted by kubeadm (e.g., `"1h"`, `"2h"`, `"4h"`,
`"24h"`). The default value is `"2h"`.

### Provisioning bolt-ons

The optional `orchestrator.bolt_ons` mapping overrides the bolt-on list for a
workload category. Supplying a category list replaces that category's default;
it does not extend it. Values must be unique and may contain only the names
shown below:

| Category | Default list | Accepted values |
| --- | --- | --- |
| `kubernetes` | `mount_config`, `k8s_config`, `telemetry` | `mount_config`, `k8s_config`, `telemetry`, `openldap` |
| `slurm` | `mount_config`, `slurm_config`, `openldap` | `mount_config`, `slurm_config`, `openldap` |

Adding `openldap` to the Kubernetes list enables LDAP client configuration
only when the selected catalog also enables OpenLDAP. The current Kubernetes
provisioning play does not invoke a telemetry role from the `telemetry` list
item; deploy Telemetry through its domain workflow.

## Usage example

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/omnia_config.yml"
---
slurm_cluster:
  - cluster_name: slurm_cluster
    nfs_storage_name: nfs_slurm
    # Optional: set only when a matching vast_storage mount is defined in storage_config.yml
    vast_storage_name: vast_storage
    node_discovery_mode: "homogeneous"
    # Optional: Override Slurm and cgroup configuration
    config_sources:
      slurm: /path/to/custom/slurm.conf
      cgroup: /path/to/custom/cgroup.conf
      slurmdbd: /path/to/custom/slurmdbd.conf
      acct_gather:
        ProfileHDF5Dir: /var/log/slurm/profile
      # slurm:
      #   SlurmctldTimeout: 60
      #   SlurmdTimeout: 150
    # Optional: Override hardware specs for specific node groups
    node_hardware_defaults:
      grp1:
        sockets: 2
        cores_per_socket: 64
        threads_per_core: 2
        real_memory: 512000
        gres: "gpu:4"
      grp2:
        sockets: 2
        cores_per_socket: 32
        threads_per_core: 2
        real_memory: 256000

service_k8s_cluster:
  - cluster_name: service_cluster
    deployment: true
    enable_powerscale_csi: false
    etcd_on_local_disk: false  # For ETCD storage configuration details, see [Kubernetes Requirements](../ClusterRequirements/kubernetes_requirements.md#etcd-storage-configuration)
    k8s_cni: "calico"
    pod_external_ip_range: "172.16.107.170-172.16.107.200"
    k8s_service_addresses: "10.233.0.0/18"
    k8s_pod_network_cidr: "10.233.64.0/18"
    nfs_storage_name: "nfs_k8s"
    k8s_crio_storage_size: "20G"
    k8s_bootstrap_token_ttl: "2h"  # Optional: Duration for bootstrap token validity (e.g., "1h", "2h", "24h")
    enable_k8s_ha: false  # Required when Kubernetes nodes are in PXE mapping
    virtual_ip_address: "172.16.107.1"  # Valid IPv4 in control-plane subnet, used by kube-vip
    csi_powerscale_driver_secret_file_path: ""
    csi_powerscale_driver_values_file_path: ""
    csi_powerscale_mount_options: "rsize=1044480,wsize=1044480,nosharecache"  # Optional. Set "" to use NFS client defaults

# Optional: replace the default bolt-on lists for either category.
orchestrator:
  bolt_ons:
    kubernetes:
      - mount_config
      - k8s_config
      - openldap
    slurm:
      - mount_config
      - slurm_config
      - openldap
```


!!! info

    - [Orchestrator Config](orchestrator_config.md) -- Provisioning, catalog path, and upstream output settings.
    - [Slurm Conf](../SampleFiles/slurm_conf.md) -- Custom Slurm configuration.
    - [Slurm Storage Architecture](../../HowTo/orchestrator/deploy_slurm.md#slurm-storage-architecture) -- How NFS and VAST mounts are used by Slurm.
    - [K8s Storage Architecture](../../HowTo/orchestrator/deploy_kubernetes.md#k8s-storage-architecture) -- How NFS mounts are used by service K8s.








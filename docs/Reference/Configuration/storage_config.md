
# storage_config.yml

This file configures shared storage for the cluster, including NFS and VAST
Data mounts, Dell PowerScale/PowerVault, swap configuration, and the local disks
for ETCD and Kafka.

## Parameter Reference
### Mounts Configuration
--8<-- "html/storage_config-mounts.html"
### Mount_params Configuration
--8<-- "html/storage_config-mount_params.html"
### PowerVault Configuration
--8<-- "html/storage_config-powervault_config.html"
### Swap Configuration
--8<-- "html/storage_config-swap.html"

S3 endpoint configuration is not part of `storage_config.yml`. Orchestrator
loads the authoritative S3 endpoint and bucket from Image Build Manager's
generated `build_status.yml` contract.

## Usage example
```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/storage_config.yml"
---
mounts:
  - name: "nfs_slurm"
    source: "172.16.107.168:/mnt/share/omnia"
    mount_point: "/share_omnia"
    fs_type: "nfs"
    mnt_opts: "nosuid,rw,sync,hard,intr"
    mount_on_oim: true
    functional_group_prefix: ["slurm", "login"]

  - name: "nfs_k8s"
    source: "172.16.107.121:/mnt/share/omnia_k8s"
    mount_point: "/opt/omnia/k8s_mount"
    fs_type: "nfs"
    mnt_opts: "nosuid,rw,sync,hard,intr"
    mount_on_oim: true
    functional_group_prefix: ["service_kube"]

  # Optional: include only when using a separate VAST storage appliance
  - name: "vast_storage"
    source: "172.16.107.77:/share/vast"
    mount_point: "/mnt/vast"
    mount_params: "vast_rdma"
    mount_on_oim: true
    functional_group_prefix: ["slurm_node", "login"]

mount_params:
  # Default NFS mount
  nfs_default:
    fs_type: "nfs"
    mnt_opts: "nosuid,rw,sync,hard"
    dump_freq: "0"
    fsck_pass: "0"

  # VAST NFS RDMA storage over IB - standard configuration
  vast_rdma:
    fs_type: "nfs"
    mnt_opts: "proto=rdma,nconnect=8,timeo=600,retrans=2,rsize=1048576,wsize=1048576,hard"

  vast_tcp:
    fs_type: "nfs"
    mnt_opts: "nosuid,rw,sync,hard"

  # PowerScale NFS share (Kubernetes or Slurm nfs_storage_name)
  powerscale_nfs:
    fs_type: "nfs"
    mnt_opts: "nosuid,rw,sync,hard,intr,rsize=1044480,wsize=1044480,nosharecache"
    node_nfs_mnt_opts: "rsize=1044480,wsize=1044480,nosharecache"

  # PowerVault iSCSI storage - block device with XFS
  powervault_iscsi:
    fs_type: "xfs"
    mnt_opts: "defaults,_netdev,noatime,x-systemd.requires=iscsi.service"
    dump_freq: "0"
    fsck_pass: "0"

powervault_config:
  - name: powervault1
    ip:
      - 172.1.2.3
    port: 3260
    iscsi_initiator: iqn.2025-01.com.dell:scontrol-node
    volume_id: 00c0ff4343f1f1f1001c8c4e6901000000
    # mount params
    mount_point: "/mnt/slurm"
    mount_params: "powervault_iscsi"
    node_key: "local_hostname" # per_node_id,node_subdir_key
    node_mount_point: # bind_paths, sub_mounts
      - "/var/lib/mysql" # /mnt/slurm/<local_hostname>/var/lib/mysql
      - "/var/spool/slurm" # /mnt/slurm/<local_hostname>/var/spool/slurm
    functional_group_prefix: ["slurm_control_node"]
    permissions:
      owner: "slurm"
      group: "slurm"
      mode: "0750"

swap:
  - name: "compute_swap"
    filename: "/swapfile"
    size: "2G"
    maxsize: "4G"
    functional_group_prefix: ["slurm_node"]
```

The standard optional Slurm VAST mount uses `name: vast_storage`. Orchestrator
includes it only when `slurm_cluster[0].vast_storage_name` is non-empty and
references that name. When `vast_storage_name` is empty or omitted, the
standard `vast_storage` entry is skipped and the selected Slurm NFS mount
supplies the shared-data and HPC-tools paths. No additional storage role field
is supported or required.

### PowerScale NFS mount options

Orchestrator creates per-node NFS sub-mounts from the storage entry named by
`nfs_storage_name` in `omnia_config.yml`. Use `node_nfs_mnt_opts` to set their
mount options:

- Kubernetes: `/var/lib/kubelet`, `/var/lib/etcd`, `/etc/kubernetes`,
  `/var/log/pods`, and `/var/lib/packages`. The value is also passed to the
  nfs-client provisioner. Default: `noatime,nolock`.
- Slurm and login nodes: `/etc/slurm`, `/etc/munge`, `/var/spool/slurmd`,
  `/var/log/slurm`, and `/cert`. Default: `defaults,_netdev`.

A `node_nfs_mnt_opts` value on a mount entry takes priority over the
`mount_params` profile and replaces the defaults instead of being appended to
them.

!!! warning

    For Slurm mounts, a custom `node_nfs_mnt_opts` value on a mount entry
    replaces `defaults,_netdev`. Include `defaults,_netdev` in the value to keep
    network-dependent boot ordering, for example
    `defaults,_netdev,rsize=1044480,wsize=1044480,nosharecache`.

RHEL 10.x clients can return Input/output errors on PowerScale at the default
1 MiB NFS transfer size. For a PowerScale NFS share, set `mount_params` to the
`powerscale_nfs` profile and remove `mnt_opts` and `node_nfs_mnt_opts` from the
mount entry. The profile sets `rsize` and `wsize` to 1044480 (1020 KiB) and adds
`nosharecache` so the transfer size takes effect even when the same export is
already mounted on the node. Over TCP, the kernel rounds `rsize` and `wsize`
down to a multiple of 4096 (1044480 = 255 x 4096).

!!! important

    Use the `powerscale_nfs` mount parameters (the `rsize` and `wsize`
    workaround) when the PowerScale cluster runs an OneFS release earlier than
    9.15.0.0, except 9.7.1.15, 9.10.1.9, 9.13.1.1, and 9.14.0.1. Those four
    releases and OneFS 9.15.0.0 and later include a fix that raises the NFSv4.1
    and later channel maximum request and response size from 1 MiB to 1 MiB plus
    4 KiB, which leaves room for the RPC, COMPOUND, and SEQUENCE overhead. On
    these releases you can use the default NFSv4.2 mount configuration without
    the `rsize` and `wsize` adjustment.

```yaml
mounts:
  - name: "nfs_k8s"
    source: "<powerscale_ip>:/ifs/<path>"
    mount_point: "/opt/omnia/k8s_mount"
    mount_params: "powerscale_nfs"
    functional_group_prefix: ["service_kube"]
```

PowerScale CSI volumes are configured separately through
`csi_powerscale_mount_options` in `omnia_config.yml`.

!!! note "VAST storage is not enabled by default"

    The default `storage_config.yml` does not include a `vast_storage` mount.
    To use a separate VAST mount for HPC tools and benchmarks, add a mount
    named `vast_storage` with `mount_on_oim: true` and
    `functional_group_prefix: ["slurm_node", "login"]`, and set
    `vast_storage_name: vast_storage` in `omnia_config.yml`. For RDMA over
    InfiniBand, set `mount_params: "vast_rdma"`. The VAST server must be
    reachable from the OIM during provisioning.


## Local storage

The optional `local_storage` section declares the local data disks that
Orchestrator prepares on service Kubernetes nodes. It is commented out in the
supplied file. Declare an entry with `purpose: etcd` to store ETCD on a local disk
of the control plane nodes. Declare an entry with `purpose: kafka` to store Kafka
on local disks of the worker nodes through TopoLVM. For the Kafka procedure, see
[Configure Kafka on Local Storage](../../HowTo/orchestrator/configure_kafka_local_storage.md).

```yaml title="File: $OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/storage_config.yml"
local_storage:
  - name: "etcd_disk"
    purpose: "etcd"
    functional_group_prefix: ["service_kube_control_plane"]
    disk_type: "boss"
    disk_identity: "serial"
    fs_type: "xfs"
    mount_options: "noatime"

  - name: "kafka_disk"
    purpose: "kafka"
    functional_group_prefix: ["service_kube_node"]
    disk_type: "nvme"
    disk_identity: "serial"
    volume_group: "omnia-kafka-vg"
    mount_options: "noatime,nodiratime"
    node_overrides:
      - node: "10.60.0.104"
        disk_id: "S4EVNX0R901234"
      - node: "10.60.0.106-10.60.0.120"
        enabled: false
```

### Local storage parameters

| Parameter | Required | Description |
|---|---|---|
| `name` | Yes | Unique entry name. Letters, digits, `_`, and `-`; 1 to 64 characters. |
| `purpose` | Yes | `etcd` or `kafka`. |
| `functional_group_prefix` | Yes | Functional group prefixes that the entry applies to. For `etcd`, use control plane groups (`service_kube_control_plane`). For `kafka`, use worker groups (`service_kube_node`). A functional group can have only one entry for each purpose. |
| `disk_type` | Yes | `boss`, `hdd`, `ssd`, or `nvme`. |
| `mount_options` | Yes | Mount options. Letters, digits, and `, = . _ @ / -`. For `etcd`, `nofail` is not allowed. For `kafka`, the options become the mount options of the `omnia-kafka-local` StorageClass. |
| `disk_identity` | No | How `disk_id` identifies a disk: `serial` (default) or `wwn`. |
| `model` | No | Disk model string that a disk must match, or `null`. |
| `fs_type` | `etcd`: Yes. `kafka`: not allowed | Filesystem that Orchestrator creates on the ETCD disk. Orchestrator creates `ext4` or `xfs`. |
| `mount_point` | `kafka`: not allowed | The ETCD disk is mounted at `/var/lib/etcd`. |
| `volume_group` | `kafka`: Yes. `etcd`: not used | Name of the LVM volume group on the Kafka disk. Use `omnia-kafka-vg`; all Kafka entries must use one name. |
| `node_overrides` | No | Per-node disk selection. See the following table. |

Each `node_overrides` item has these keys:

| Key | Description |
|---|---|
| `node` | Admin IP address of a node in the entry's functional groups. For `enabled: false` on a `kafka` entry, it can also be a range written as `start_ip-end_ip`, with at most 256 addresses. |
| `disk_id` | Serial number or WWN of the disk on that node. Required unless `enabled` is `false`. |
| `disk_type` | Optional. Overrides the entry's `disk_type` for the node. |
| `disk_identity` | Optional. Overrides the entry's `disk_identity` for the node. |
| `enabled` | Optional. `false` declares a node without a Kafka disk. The node joins Kubernetes, reports the status `disabled`, changes no disk, and never receives the Kafka label. When `enabled` is `false`, do not set `disk_id`, `disk_type`, or `disk_identity`. Not allowed for `etcd`. |

Input validation rejects these configurations before any node changes:

- A `local_storage` entry for a functional group outside the scope of its
  purpose.
- Two entries with the same purpose for one functional group or one node.
- One disk declared for both `etcd` and `kafka` on the same node. ETCD and Kafka
  need separate disks.
- A `node_overrides` node that is outside the entry's functional groups, a node
  covered by more than one override, or an IP range that is not valid, that
  covers no mapped node, or that is used without `enabled: false`.
- `fs_type` or `mount_point` on a `kafka` entry.

!!! note

    Orchestrator reads `local_storage` when it provisions the nodes. It writes
    the approved disk map, `disk-map.approved.json`, to the
    `local_disk_mapping` directory under the `nfs_k8s` mount point, so
    `storage_config.yml` must contain a mount named `nfs_k8s`. Nodes prepare
    their disks at the first boot after provisioning. A reboot only reattaches
    the disk and never wipes it.

!!! important

    Kafka local storage is a Day-1 choice. Do not change an existing Kafka
    cluster between the default StorageClass and local storage.

!!! info

    - [Configure Kafka on Local Storage](../../HowTo/orchestrator/configure_kafka_local_storage.md) -- Declare local disks and deploy Kafka on TopoLVM.
    - [Configure Mounts](../../HowTo/orchestrator/configure_storage.md) -- Detailed how-to for mounts, mount_params, PowerVault, and swap.
    - [Slurm Storage Architecture](../../HowTo/orchestrator/deploy_slurm.md#slurm-storage-architecture) -- How Slurm uses NFS and VAST mounts.
    - [K8s Storage Architecture](../../HowTo/orchestrator/deploy_kubernetes.md#k8s-storage-architecture) -- How service K8s uses NFS mounts.
    - [Storage Requirements](../../Reference/../Reference/ClusterRequirements/storage_requirements.md) -- Storage sizing and prerequisites.
    - [Storage](../SupportMatrix/storage.md) -- Supported storage platforms.
    - [Disk Space](../../Reference/../Reference/ClusterRequirements/disk_space.md) -- Disk space requirements.
















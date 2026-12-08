# Configure Kafka on Local Storage

## Overview

By default, Telemetry deploys Kafka on the cluster default StorageClass. Kafka
local storage places every Kafka persistent volume on dedicated local disks of
the service Kubernetes worker nodes instead. Orchestrator prepares the disks and
installs TopoLVM, which manages each disk as an LVM volume group and provisions
local persistent volumes for the Kafka broker and controller pods. Telemetry then
deploys Kafka on the `omnia-kafka-local` StorageClass.

Use Kafka local storage for telemetry workloads where network storage adds
latency or network I/O contention.

| Item | Default Kafka storage | Kafka local storage |
|---|---|---|
| Storage backend | Cluster default StorageClass | Local disks (`nvme`, `ssd`, `hdd`, or `boss`) on service Kubernetes worker nodes |
| StorageClass | Cluster default | `omnia-kafka-local` |
| Pod placement | Any worker node | Only worker nodes labelled `omnia.dell.com/kafka-storage=true` |
| Data redundancy | Depends on the storage backend | Only through Kafka replication across nodes (replication factor 3, minimum in-sync replicas 2) |
| Selected by | Default | `kafka_on_local_disk: true` in `telemetry_config.yml` |

!!! important "Day-1 deployment choice only"

    Choose Kafka local storage before the first Kafka deployment. Omnia does not
    support switching an existing Kafka cluster between the default StorageClass
    and local storage, in either direction. Disk preparation runs when a node is
    provisioned, so declare the disks before you provision the worker nodes.

## How it works

1. You declare the Kafka disk in the `local_storage` section of
   `storage_config.yml`.
2. During the Orchestrator `provision` operation, Orchestrator writes the
   approved disk map, `disk-map.approved.json`, to the `kafka_disk_mapping`
   directory on the `nfs_k8s` share. The map has one row for each node and entry,
   built from your declared data only.
3. Orchestrator stages the TopoLVM Helm chart and the `omnia-kafka-local`
   StorageClass manifest on the same share.
4. When each worker node boots, its cloud-init reads its own row of the approved
   map, prepares the disk, and writes `status-<node_ip>.json` to the same
   directory. For a Kafka disk, preparation creates the LVM physical volume and
   the volume group named by `volume_group`.
5. A worker node whose status is `ok` is labelled
   `omnia.dell.com/kafka-storage=true`. The first control plane node installs
   TopoLVM and creates the StorageClass. The TopoLVM node components run only on
   labelled nodes.
6. Telemetry checks the StorageClass, the labelled nodes, the approved map, the
   node status, and the free space in the volume group. It deploys Kafka only if
   every check passes. Telemetry never falls back to the default StorageClass.

The `omnia-kafka-local` StorageClass uses the `topolvm.io` provisioner, the
`ext4` filesystem, the `WaitForFirstConsumer` binding mode, and the `Retain`
reclaim policy. It allows volume expansion and is never the default StorageClass.

Kafka pods on local storage run as user and group ID 1001, and the pod
`fsGroup` is 1001. You cannot change these values.

## Prerequisites

- Deploy Service Kubernetes with Orchestrator. See
  [Deploy Service Kubernetes](deploy_kubernetes.md).
- Complete Repository Manager with the active catalog. The TopoLVM chart
  (`topolvm-17.3.0`) and the TopoLVM image
  (`ghcr.io/topolvm/topolvm-with-sidecar`, tag `0.42.0`) are catalog packages
  for the service Kubernetes groups. If they are missing from the offline
  repository, Orchestrator stops before it installs TopoLVM and reports the
  missing artifact. Rerun Repository Manager, and then rerun Orchestrator.
- Provide a mount named `nfs_k8s` in `storage_config.yml`. Orchestrator writes
  the approved disk map and each node writes its status on this share. See
  [Configure Mounts](configure_storage.md).
- Use at least two Kubernetes worker nodes with prepared local disks. The
  supported topologies are:

    | Kafka-labelled nodes | Result |
    |---|---|
    | Fewer than 2 | Rejected. |
    | 2 | Proof of concept only. Requires `two_node_opt_in: true`. See [Two-node proof of concept](#two-node-proof-of-concept). |
    | 3 | Supported for production. No spare node: if a node fails, its broker stays `Pending` until another node is labelled. |
    | 4 | Recommended for production. One node is a spare. |
    | More than 4 | Accepted. |

- Make sure each target worker node has at least one dedicated, unused local
  disk of the declared `disk_type`. The operating system disk, boot and system
  mount points, swap, removable media, and USB or internal dual SD module
  devices selected by type are never used. A disk that is mounted or that carries
  a filesystem or partition signature is refused on a fresh install.
- Use separate disks for ETCD and Kafka. A single disk cannot serve both
  purposes on one node.
- Reserve capacity for the Kafka volumes. See
  [Plan capacity](#plan-capacity).

## Configure Kafka local storage

### Configure `storage_config.yml`

1. Open the Orchestrator storage configuration:

    ```bash title="Run on: OIM"
    source /etc/profile.d/omnia-env.sh
    vi "$OMNIA_DATA_PATH/orchestrator/input/$OMNIA_PROJECT_NAME/storage_config.yml"
    ```

2. Add a `local_storage` entry with `purpose: kafka`:

    ```yaml title="File: storage_config.yml"
    local_storage:
      - name: "kafka_disk"
        purpose: "kafka"
        functional_group_prefix: ["service_kube_node"]
        disk_type: "nvme"                    # boss | hdd | ssd | nvme
        disk_identity: "serial"              # serial (default) | wwn
        volume_group: "omnia-kafka-vg"
        mount_options: "noatime,nodiratime"
    ```

    For a Kafka entry:

    - `functional_group_prefix` must name service Kubernetes worker groups
      (`service_kube_node`). Control plane groups are rejected.
    - `volume_group` is required. All Kafka entries must use the same volume
      group name, because TopoLVM uses one device class. The Kafka sink expects
      the volume group `omnia-kafka-vg`, so keep this value.
    - `fs_type` and `mount_point` are not allowed. TopoLVM creates the
      filesystem on each logical volume.
    - `mount_options` become the mount options of the `omnia-kafka-local`
      StorageClass.
    - A functional group can have only one `kafka` entry.

    For all fields, see
    [local_storage in storage_config.yml](../../Reference/Configuration/storage_config.md#local-storage).

3. If the nodes have different disks, select the disk of each node with
   `node_overrides`, or exclude nodes that have no Kafka disk:

    ```yaml title="File: storage_config.yml"
    local_storage:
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
          - node: "10.60.0.105"
            disk_id: "S4EVNX0R905678"
            disk_type: "ssd"
          - node: "10.60.0.106-10.60.0.120"   # workers without a Kafka disk
            enabled: false
    ```

    - Each override names one node by its admin IP address and gives the serial
      number or WWN of its disk in `disk_id`. It can also change `disk_type` or
      `disk_identity` for that node.
    - A node with `enabled: false` joins Kubernetes, reports the status
      `disabled`, changes no disk, and never receives the Kafka label. Only
      `enabled: false` overrides can name a range, written as
      `start_ip-end_ip`, with at most 256 addresses.
    - A node can be covered by only one override.
    - A node without an override selects its disk by `disk_type`. If more than
      one disk matches, the node fails and changes no disk. Add an override with
      `disk_id` in that case.

4. If your `omnia_config.yml` still contains `etcd_on_local_disk`, delete it.
   See [ETCD Storage Configuration](../../Reference/ClusterRequirements/kubernetes_requirements.md#etcd-storage-configuration).

### Configure `telemetry_config.yml`

1. Open the Telemetry configuration:

    ```bash title="Run on: OIM"
    source /etc/profile.d/omnia-env.sh
    vi "$OMNIA_DATA_PATH/telemetry/input/$OMNIA_PROJECT_NAME/telemetry_config.yml"
    ```

2. Set `kafka_on_local_disk` under `telemetry_sinks.kafka`, and set
   `persistence_size` for each Kafka volume:

    ```yaml title="File: telemetry_config.yml"
    telemetry_sinks:
      kafka:
        kafka_on_local_disk: true
        two_node_opt_in: false
        persistence_size: "8Gi"
        log_retention_hours: 168
        log_segment_bytes: 1073741824
        log_retention_bytes: -1
    ```

    Keep the other keys of your existing `kafka` entry. For all parameters, see
    [telemetry_config.yml](../../Reference/Configuration/telemetry_config.md).

### Plan capacity

Kafka runs 3 broker pods and 3 controller pods. Each pod requests one volume of
`persistence_size`. Every Kafka-labelled node must report enough free space in
`omnia-kafka-vg` for the volumes that can be placed on it:

| Kafka-labelled nodes | Free space required on each node |
|---|---|
| 3 or more | 2 x `persistence_size` |
| 2 (with `two_node_opt_in`) | 4 x `persistence_size` |

The free space is the value that TopoLVM reports for the node. TopoLVM already
subtracts its reserve of 10 GB from this value, so size the Kafka disk with that
reserve in mind. For example, with `persistence_size: "8Gi"` on three or more
nodes, each node needs at least 16 GiB free after the TopoLVM reserve.

If a check fails, Telemetry stops before it deploys Kafka and names every node
that failed. Use a larger disk or lower `persistence_size`.

### Two-node proof of concept

To run Kafka on exactly two Kafka-labelled nodes, set `two_node_opt_in: true`.
Telemetry places the 3 brokers and the 3 controllers 2 + 1 across the two nodes
and uses preferred pod anti-affinity. Losing one node can stop producers or the
controller quorum until the node returns. Do not use this topology in
production. With three or more Kafka-labelled nodes, `two_node_opt_in` is ignored
and Telemetry reports a warning.

With three or more nodes, Telemetry uses required pod anti-affinity per role, so
no two brokers and no two controllers run on the same node.

## Deploy

1. Validate the inputs and provision the Kubernetes nodes. The `validate`
   operation checks the `local_storage` entries against the PXE mapping file.

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run orchestrator --tags validate
        ./omnia.sh --run orchestrator --tags precheck
        ./omnia.sh --run orchestrator --tags prepare
        ./omnia.sh --run orchestrator --tags provision
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
        ansible-playbook orchestrator.yml --tags validate
        ansible-playbook orchestrator.yml --tags precheck
        ansible-playbook orchestrator.yml --tags prepare
        ansible-playbook orchestrator.yml --tags provision
        ```

2. PXE boot the Kubernetes nodes. The nodes prepare their disks, and the control
   plane installs TopoLVM. See
   [Deploy Service Kubernetes](deploy_kubernetes.md).

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run orchestrator --tags pxeboot
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
        ansible-playbook orchestrator.yml --tags pxeboot
        ```

3. After the nodes are `Ready`, verify the disks as described in
   [Verification](#verification). Then deploy Telemetry:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run telemetry --tags deploy
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/telemetry/playbooks
        ansible-playbook telemetry.yml --tags deploy
        ```

    To deploy only Kafka, use the `deploy_sinks` operation. See
    [Deploy Telemetry Sinks](../Telemetry/deploy_sinks.md).

## Verification

1. Verify the StorageClass on the Kubernetes control plane:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get storageclass omnia-kafka-local
    ```

    The output shows the provisioner `topolvm.io`, reclaim policy `Retain`,
    binding mode `WaitForFirstConsumer`, and volume expansion `true`.

2. Verify the Kafka-labelled nodes:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true
    ```

    Only nodes whose disk status is `ok` are listed. Nodes that Orchestrator
    disabled with `enabled: false` are not listed.

3. Verify the per-node disk status on the OIM. Use the mount point of the
   `nfs_k8s` entry in `storage_config.yml`:

    ```bash title="Run on: OIM"
    cat <nfs_k8s_mount_point>/kafka_disk_mapping/status-<node_ip>.json
    ```

    A prepared node reports `"result": "ok"`. A failed node reports
    `"result": "failed"` with a `reason` and an `action`. A disabled node reports
    `"result": "disabled"`.

4. Verify the Kafka pods and their placement:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get pods -n telemetry -l strimzi.io/cluster=kafka -o wide
    ```

    All broker and controller pods run on Kafka-labelled nodes.

5. Verify the Kafka volumes:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get pvc -n telemetry -l strimzi.io/cluster=kafka
    ```

    All six claims are `Bound` and use the `omnia-kafka-local` StorageClass.

6. Verify the logical volumes on a worker node:

    ```bash title="Run on: Kafka worker node"
    vgs omnia-kafka-vg
    lvs omnia-kafka-vg
    ```

## Expand Kafka volumes

The `omnia-kafka-local` StorageClass allows volume expansion. To increase the
size of the Kafka volumes:

1. Increase `persistence_size` in `telemetry_config.yml`, for example from `8Gi`
   to `16Gi`.
2. Rerun the Telemetry deployment:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run telemetry --tags deploy
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/telemetry/playbooks
        ansible-playbook telemetry.yml --tags deploy
        ```

3. Confirm the new capacity:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get pvc -n telemetry -l strimzi.io/cluster=kafka
    ```

!!! tip

    To expand a single volume online through its PersistentVolumeClaim, see
    [Expand Kafka volume storage](../../Operations/kafka_local_storage_runbook.md#expand-kafka-volume-storage).

!!! note

    The new size must fit in the free space of `omnia-kafka-vg` on every
    Kafka-labelled node. The same capacity rule applies as in
    [Plan capacity](#plan-capacity). Expansion is not a way to change the
    storage type of an existing Kafka cluster.

## Clean up Kafka local storage

Telemetry cleanup and Orchestrator cleanup act on Kafka local storage in a fixed
order. See [Clean Up Telemetry](../Telemetry/cleanup_telemetry.md#kafka-on-local-storage)
and [Clean Up Orchestrator](cleanup_orchestrator.md#kafka-local-storage-teardown).
For maintenance and recovery procedures, see
[Kafka Local Storage Runbook](../../Operations/kafka_local_storage_runbook.md).

## Next steps

- [Kafka Local Storage Runbook](../../Operations/kafka_local_storage_runbook.md)
- [Deploy Telemetry Sinks](../Telemetry/deploy_sinks.md)
- [Collect cluster logs](../../Operations/collect_cluster_logs.md)

## Troubleshooting

See [Kafka local storage issues](../../Operations/kafka_local_storage_runbook.md#troubleshooting).

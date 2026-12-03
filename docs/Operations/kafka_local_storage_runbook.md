# Kafka Local Storage Runbook

## Overview

This runbook covers the Day-2 procedures for Kafka on local storage: finding a
failed disk, replacing a disk on an existing node, recovering a node that cannot
reach NFS at boot, and restarting or tearing down Kafka with or without
preserving its volumes. To set up Kafka local storage, see
[Configure Kafka on Local Storage](../HowTo/orchestrator/configure_kafka_local_storage.md).

!!! important "Day-1 deployment choice only"

    You cannot switch an existing Kafka cluster between the default StorageClass
    and local storage. Tear down Kafka and its volumes, and then deploy it again
    with the other storage type.

## Prerequisites

- Kafka is deployed with `kafka_on_local_disk: true`.
- You can log in to the OIM and, over SSH as `root`, to the Kubernetes nodes.
- You know the mount point of the `nfs_k8s` entry in `storage_config.yml`. This
  runbook calls it `<nfs_k8s_mount_point>`.
- Run `omnia.sh` commands from `<OMNIA_SOURCE_PATH>/src/main`.

## Diagnostic locations

| Information | Location | Description |
|---|---|---|
| Node disk status | `<nfs_k8s_mount_point>/kafka_disk_mapping/status-<node_ip>.json` on the OIM | One file for each node, written by the node. Contains `result` (`ok`, `failed`, or `disabled`), `reason`, `action`, and the update time. |
| Approved disk map | `<nfs_k8s_mount_point>/kafka_disk_mapping/disk-map.approved.json` on the OIM | The rows that nodes read to select their disks. |
| Node disk preparation log | `/var/log/local-disk-prep.log` on each Kubernetes node | Driver loading, disk selection, wipe, LVM setup, and labelling. A failure appears as one `ERROR node=<node> entry=<entry> purpose=<purpose>:` line. |
| TopoLVM installation log | `/var/log/install-topolvm.log` on the first control plane node | Helm installation of TopoLVM and creation of the StorageClass. |
| Telemetry status | `$OMNIA_DATA_PATH/telemetry/output/$OMNIA_PROJECT_NAME/telemetry_status.yml` on the OIM | Result of the Telemetry run. |

The [Collect Cluster Logs](collect_cluster_logs.md#kafka-local-storage-diagnostics)
workflow gathers the node status files and `local-disk-prep.log` from the
Kubernetes nodes into one archive on the OIM.

## Identify a disk failure from the OIM

You can identify a failed or missing Kafka disk from the OIM without logging in
to the node:

1. List the status of every node:

    ```bash title="Run on: OIM"
    grep -H '"result"' <nfs_k8s_mount_point>/kafka_disk_mapping/status-*.json
    ```

2. For each node with `"result": "failed"`, read the reason and the action:

    ```bash title="Run on: OIM"
    cat <nfs_k8s_mount_point>/kafka_disk_mapping/status-<node_ip>.json
    ```

3. If Telemetry stopped before it deployed Kafka, read the Telemetry output. It
   names every node that failed a check, with the reason, so that one run lists
   all affected nodes.

If the node status does not explain the failure, collect the logs with the
[Collect Cluster Logs](collect_cluster_logs.md) workflow.

!!! note

    If OpenManage Enterprise reports a disk failure for a Kubernetes worker
    node, use the node's admin IP address from the alert as `<node_ip>` in the
    procedures on this page.

## Replace a disk on an existing node

Disk preparation runs when a node is provisioned. When a node that already
prepared its disk reboots, the node only reattaches the volume group. It never
wipes, formats, or recreates the disk. If the declared disk is missing at boot,
the node reports `failed`, changes no disk, and does not receive the Kafka label.

!!! warning

    Data on a failed disk is lost. The Kafka volumes on that disk are lost with
    it. Kafka recovers the data from the replicas on the other nodes. With three
    Kafka-labelled nodes there is no spare node, so confirm that the other Kafka
    pods are healthy before you continue.

1. Identify the node and the failed disk. See
   [Identify a disk failure from the OIM](#identify-a-disk-failure-from-the-oim).
2. Replace the disk in the server. Use a disk of the type declared in
   `disk_type`. The new disk must be unused, with no filesystem or partition
   signature.
3. If you select the disk of this node with `node_overrides`, update `disk_id`
   to the serial number or WWN of the new disk in `storage_config.yml`:

    ```yaml title="File: storage_config.yml"
        node_overrides:
          - node: "10.60.0.104"
            disk_id: "<new_serial_or_wwn>"
    ```

4. Validate the inputs and rewrite the approved disk map:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run orchestrator --tags validate
        ./omnia.sh --run orchestrator --tags provision
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks
        ansible-playbook orchestrator.yml --tags validate
        ansible-playbook orchestrator.yml --tags provision
        ```

5. Remove the node's data from the `nfs_k8s` share so that the node prepares its
   disk again at the next boot, and then reprovision the node. See
   [Re-provision Cluster Nodes](reprovision_cluster.md).
6. After the node boots, confirm that its status is `ok` and that it is labelled:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true
    ```

7. Confirm that all Kafka pods are `Running` and that all Kafka claims are
   `Bound`. See
   [Verification](../HowTo/orchestrator/configure_kafka_local_storage.md#verification).

## Recover a node that cannot reach NFS at boot

A node must read the approved disk map from the `nfs_k8s` share before it
changes any disk. If the share is not mounted, the node stops with this error in
`/var/log/local-disk-prep.log`:

```text
the NFS mount <directory> could not be confirmed; no disk changed.
```

No disk is changed. The node reports `failed`, and does not receive the Kafka
label, so Kafka does not use the node.

1. On the OIM, confirm that the NFS server is running and that the export is
   reachable from the node.
2. On the node, confirm that the share is mounted:

    ```bash title="Run on: Kubernetes node"
    mountpoint /etc/kubernetes
    tail -n 50 /var/log/local-disk-prep.log
    ```

3. After the export is available, reboot the node.
4. Confirm that the node status is `ok` and that the node is labelled. See
   [Replace a disk on an existing node](#replace-a-disk-on-an-existing-node),
   step 6.

If the log reports that the approved disk map cannot be read, is not valid JSON,
or does not list the node, rewrite the map from the OIM by rerunning the
Orchestrator `provision` operation, and then reboot the node.

## Restart Kafka and keep its data

Telemetry cleanup keeps the Kafka volumes by default. Use this procedure for
maintenance when the Kafka data must be kept.

1. Clean up Kafka without deleting volumes:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run telemetry --tags cleanup_sinks -e sinks=kafka
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/telemetry/playbooks
        ansible-playbook telemetry.yml --tags cleanup_sinks -e sinks=kafka
        ```

    The cleanup stops the Kafka pods and keeps the Kafka claims, the volumes,
    the logical volumes on the nodes, and the `kafka-cluster-id` secret. It does
    not run the remote storage-export deletion that applies to PowerScale
    volumes.

2. Do the maintenance work.
3. Deploy Kafka again:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run telemetry --tags deploy_sinks -e sinks=kafka
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/telemetry/playbooks
        ansible-playbook telemetry.yml --tags deploy_sinks -e sinks=kafka
        ```

    The new Kafka pods attach to the kept claims with the preserved cluster ID.

!!! note

    Do not run Orchestrator Kubernetes cleanup while the kept Kafka claims
    exist. Orchestrator refuses to continue. See
    [Cleanup order](#cleanup-order).

## Tear down Kafka and delete its data

Use this procedure only to remove Kafka local storage permanently. It deletes
all Kafka data and erases the Kafka volume groups and disk signatures on the
nodes.

!!! danger

    This procedure permanently deletes all Kafka data. Back up any data that you
    need before you continue.

1. Clean up Kafka and delete its volumes:

    === "Using omnia.sh (recommended)"

        ```bash title="Run on: OIM"
        cd <OMNIA_SOURCE_PATH>/src/main
        ./omnia.sh --run telemetry --tags cleanup_sinks \
          -e sinks=kafka \
          -e Delete_sinks_volume=true
        ```

    === "Using ansible-playbook"

        ```bash title="Run on: OIM"
        source /opt/omnia/activate-omnia.sh
        cd <OMNIA_SOURCE_PATH>/src/telemetry/playbooks
        ansible-playbook telemetry.yml --tags cleanup_sinks \
          -e sinks=kafka \
          -e Delete_sinks_volume=true
        ```

    Telemetry changes the reclaim policy of the Kafka volumes from `Retain` to
    `Delete`, deletes the Kafka claims and volumes, and TopoLVM removes the
    logical volumes. Telemetry does not delete remote PowerScale exports for
    these volumes.

2. Clean up the Kubernetes component of Orchestrator and wipe the Kafka disks.
   See [Clean Up Orchestrator](../HowTo/orchestrator/cleanup_orchestrator.md#kafka-local-storage-teardown).

    ```bash title="Run on: OIM"
    source /opt/omnia/activate-omnia.sh
    cd <OMNIA_SOURCE_PATH>/src/orchestrator/playbooks/cleanup
    ansible-playbook cleanup_orchestrator.yml --tags k8s -e Delete_sinks_volume=true
    ```

    Kubernetes cleanup also unmounts the shared Kubernetes storage and removes
    its `/etc/fstab` entries. Full cleanup, run with
    `./omnia.sh --run orchestrator --tags cleanup -e Delete_sinks_volume=true`,
    performs the same Kafka teardown and also cleans every other enabled
    Orchestrator component.

    With `Delete_sinks_volume=true`, Orchestrator:

    - Deletes the `omnia-kafka-local` StorageClass.
    - Removes the `omnia.dell.com/kafka-storage` label from the nodes.
    - Uninstalls the TopoLVM Helm release and deletes the `topolvm-system`
      namespace.
    - On each Kafka node, removes the logical volumes, deactivates and removes
      the volume group, and wipes the disk signature.
    - Removes the `kafka_disk_mapping` directory from the `nfs_k8s` share.

    Without `Delete_sinks_volume=true`, Orchestrator keeps the Kafka volume
    groups and the disks.

### Cleanup order

Orchestrator Kubernetes cleanup refuses to run while any claim uses the
`omnia-kafka-local` StorageClass. It stops before it changes any disk or
unmounts any storage, with this message:

```text
Kafka PVCs still exist on local storage (StorageClass 'omnia-kafka-local').
Run Telemetry cleanup first before removing local storage.
```

Run the Telemetry cleanup with `Delete_sinks_volume=true` first, as in step 1,
and then run the Orchestrator cleanup again. If the claims cannot be queried,
Orchestrator also refuses, because it cannot confirm that no claim remains.

If no Kafka node can be identified from the approved disk map or from the node
labels, the Orchestrator teardown stops without changing any disk. If a
resource could not be removed, the teardown reports the failure and keeps the
disk mapping files for diagnosis.

## Troubleshooting

### Node fails with "no '`<type>`' disk with serial '`<id>`' found"

- **Cause:** The `disk_id` in `node_overrides` does not match a disk of the
  declared type on the node.
- **Resolution:** On the node, list the disks with
  `lsblk -dno NAME,SERIAL,WWN,TRAN`. Correct `disk_id` or `disk_type` in
  `storage_config.yml`, rerun the Orchestrator `provision` operation, and
  reprovision the node.

### Node fails with "disk is in use (mounted or has a signature)"

- **Cause:** A fresh install found a filesystem, partition, or LVM signature on
  the selected disk. Omnia refuses to use a disk that is in use.
- **Resolution:** If you are sure that the disk can be reused, clear it on the
  node, and then reprovision the node:

    ```bash title="Run on: Kubernetes node"
    wipefs -af /dev/<device>
    sgdisk --zap-all /dev/<device>
    ```

### Node fails with "no disk found" or "disks match"

- **Cause:** No disk, or more than one disk, of the declared `disk_type` is
  available for a node without a `node_overrides` entry.
- **Resolution:** Attach the disk or correct `disk_type`. If more than one disk
  matches, set `node_overrides` `disk_id` to the serial number or WWN of the
  disk to use.

### Telemetry stops with a Kafka local storage error

Telemetry stops before it deploys Kafka and does not use the default
StorageClass. The message names the failing check:

| Message | Cause | Resolution |
|---|---|---|
| `StorageClass 'omnia-kafka-local' does not exist` or `no enabled purpose 'kafka' row` | No Kafka disk was declared or provisioned. | Declare a `purpose: kafka` entry, run the Orchestrator `provision` operation and PXE boot the nodes, or set `kafka_on_local_disk: false`. |
| `<n> node(s) carry the Kafka label ... at least 2 are required` | Too few nodes have a prepared Kafka disk. | Check the node status files. Prepare more nodes. |
| `2 nodes carry the Kafka label ... require two_node_opt_in` | Exactly two nodes are labelled and `two_node_opt_in` is `false`. | Prepare a third node, or set `two_node_opt_in: true` for a proof of concept. |
| `node <name>: no status-<node>.json` or `Kafka disk status is 'failed'` | The node did not prepare its disk. | Read `/var/log/local-disk-prep.log` on the node and the status file on the OIM. |
| `node <name>: carries the Kafka label but has no enabled purpose 'kafka' row` | A node has the label but is not in the approved map. | Remove the label, or add the node to the Kafka entry and rerun the Orchestrator `provision` operation. |
| `volume group 'omnia-kafka-vg' is not reported by TopoLVM` | The volume group does not exist on the node or the TopoLVM node pod is not ready. | Check the volume group on the node with `vgs`, and the TopoLVM pods with `kubectl get pods -n topolvm-system -o wide`. |
| `'omnia-kafka-vg' has <x> free but <n> Kafka PVCs of <size> need <y>` | The free space on the node is lower than the requirement. | Use a larger Kafka disk or lower `persistence_size`. See [Plan capacity](../HowTo/orchestrator/configure_kafka_local_storage.md#plan-capacity). |

### Kafka pods stay in `Pending`

- **Cause:** The nodes do not have the label `omnia.dell.com/kafka-storage=true`,
  the TopoLVM node pods are not ready, or no labelled node has the required free
  space.
- **Resolution:** Check the labels and the TopoLVM pods:

    ```bash title="Run on: Kubernetes control plane"
    kubectl get nodes --show-labels
    kubectl get pods -n topolvm-system -o wide
    ```

    Then read `/var/log/local-disk-prep.log` on the affected node.

### TopoLVM installation fails

- **Cause:** The TopoLVM chart or image is missing from the offline repository,
  or the Helm installation failed on the first control plane node.
- **Resolution:** If Orchestrator reports missing TopoLVM artifacts, rerun
  Repository Manager with the active catalog and then rerun Orchestrator. For a
  Helm failure, read `/var/log/install-topolvm.log` on the first control plane
  node and run `helm status topolvm -n topolvm-system`.

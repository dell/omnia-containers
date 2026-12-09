# Kafka Local Storage Runbook

## Overview

This runbook covers the Day-2 procedures for Kafka on local storage: finding a
failed disk, failing a broker over to a spare node, replacing a disk on an
existing node, expanding Kafka volume storage, recovering a node that cannot reach NFS at boot, and restarting
or tearing down Kafka with or without preserving its volumes. To set up Kafka local storage, see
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
| Node disk status | `<nfs_k8s_mount_point>/local_disk_mapping/status-<node_ip>.json` on the OIM | One file for each node, written by the node. Contains `result` (`ok`, `failed`, or `disabled`), `reason`, `action`, and the update time. |
| Approved disk map | `<nfs_k8s_mount_point>/local_disk_mapping/disk-map.approved.json` on the OIM | The rows that nodes read to select their disks. |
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
    grep -H '"result"' <nfs_k8s_mount_point>/local_disk_mapping/status-*.json
    ```

2. For each node with `"result": "failed"`, read the reason and the action:

    ```bash title="Run on: OIM"
    cat <nfs_k8s_mount_point>/local_disk_mapping/status-<node_ip>.json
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

When a Kafka disk fails, use these procedures in order:

| Procedure | Use it to | Reboots the node |
|---|---|---|
| [Part A: Fail over to the spare node](#part-a-fail-over-to-the-spare-node) | Restore full Kafka redundancy immediately, before the hardware is repaired. Requires a labelled spare node. | No |
| [Part B: Replace the disk live](#part-b-replace-the-disk-live) | Prepare the replacement disk on the repaired node and return the node to the cluster as the new spare. This is the default method. | No |
| [Fallback: Reprovision the node](#fallback-reprovision-the-node) | Recover when the node operating system is compromised or inaccessible, or when Part B cannot reach the node. | Yes |

!!! warning

    Data on a failed disk is lost. The Kafka volumes on that disk are lost with
    it. Kafka recovers the data from the replicas on the other nodes. With three
    Kafka-labelled nodes there is no spare node, so Part A does not apply, and the
    broker stays `Pending` until you prepare a node. Confirm that the other Kafka
    pods are healthy before you continue.

### Safety gates

Before you start Part A or Part B, confirm all of the following:

- At least two Kafka brokers and two controllers are `Running` and ready:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get pods -n telemetry -l strimzi.io/cluster=kafka
    ```

- The Kafka resource reports `Ready: True`:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get kafka kafka -n telemetry
    ```

    When every surviving broker and controller shows `1/1 Running` and Kafka
    reports `Ready: True`, the Kafka controller quorum is healthy.

- You recorded the failed node IP address, the failed drive serial number, and
  the replacement drive serial number in your change record.

### Part A: Fail over to the spare node

Run Part A as soon as a disk fails. The spare node is a node that has the volume
group `omnia-kafka-vg`, carries the label `omnia.dell.com/kafka-storage=true`, and
runs no Kafka pod. Part A works on any layout that has a labelled spare, for
example three active nodes and one spare.

Kafka volumes use local storage with `WaitForFirstConsumer` and node affinity, so
an existing claim stays bound to the failed host. Deleting the broken claim and
creating a clean claim lets TopoLVM provision a new volume on the spare node.
Strimzi then binds the claim and starts the broker, and Kafka replicates the
missing partition data back from the other brokers. The broker is typically ready
within 60 to 90 seconds.

1. Stop Kubernetes from using the failed node for Kafka. On the OIM, create the
   disable marker for the failed node:

    ```bash title="Run on: OIM"
    touch <nfs_k8s_mount_point>/local_disk_mapping/kafka-label-disabled-<failed_node_ip>
    ```

2. Remove the Kafka label from the failed node. The operating system disk, the
   network, and the kubelet credentials of the node still work, so run the label
   step on the node:

    ```bash title="Run on: failed node"
    /usr/local/bin/local-disk-prep.sh \
      --label-only \
      --purpose kafka \
      --entry <entry_name> \
      --node <failed_node_ip> \
      --status-dir <nfs_k8s_mount_point>/local_disk_mapping
    ```

    `<entry_name>` is the `name` of the `purpose: kafka` entry in
    `storage_config.yml`. If the node is powered off, remove the label from the OIM
    instead:

    ```bash title="Run on: OIM"
    kubectl label node <failed_node_ip> omnia.dell.com/kafka-storage-
    ```

    Confirm that the failed node is no longer listed:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true
    ```

3. Confirm that the spare node is ready:

    ```bash title="Run on: spare node"
    vgs omnia-kafka-vg
    ```

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true
    ```

    If the spare node is not listed, label it:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl label node <spare_node_ip> omnia.dell.com/kafka-storage=true
    ```

    If the volume group is missing on the spare node, prepare it first with
    [Part B, step 5](#part-b-replace-the-disk-live).

4. Delete the claim and the pod of the failed broker. Read the claim size first,
   so that a custom `persistence_size` is preserved:

    ```bash title="Run on: OIM or Kubernetes control plane"
    export FAILED_POD="<failed_pod>"
    export PVC_SIZE=$(kubectl get pvc "data-0-${FAILED_POD}" -n telemetry \
      -o jsonpath='{.spec.resources.requests.storage}')
    kubectl delete pvc "data-0-${FAILED_POD}" -n telemetry
    kubectl delete pod "${FAILED_POD}" -n telemetry --force --grace-period=0
    ```

5. Create a clean claim with the same name. The scheduler and TopoLVM bind it to
   the labelled node that does not run this pod, which is the spare node:

    ```bash title="Run on: OIM or Kubernetes control plane"
    if [[ "$FAILED_POD" =~ controller ]]; then export POOL_NAME="controller"; else export POOL_NAME="broker"; fi
    cat <<EOF | kubectl apply -f -
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      labels:
        app.kubernetes.io/instance: kafka
        app.kubernetes.io/managed-by: strimzi-cluster-operator
        app.kubernetes.io/name: kafka
        app.kubernetes.io/part-of: strimzi-kafka
        strimzi.io/cluster: kafka
        strimzi.io/component-type: kafka
        strimzi.io/kind: Kafka
        strimzi.io/name: kafka-kafka
        strimzi.io/pool-name: ${POOL_NAME}
      name: data-0-${FAILED_POD}
      namespace: telemetry
    spec:
      accessModes:
      - ReadWriteOnce
      resources:
        requests:
          storage: ${PVC_SIZE:-8Gi}
      storageClassName: omnia-kafka-local
      volumeMode: Filesystem
    EOF
    ```

    In a default deployment, the pod and claim names are:

    | Failed pod | Claim | Pool |
    |---|---|---|
    | `kafka-broker-0` | `data-0-kafka-broker-0` | `broker` |
    | `kafka-broker-1` | `data-0-kafka-broker-1` | `broker` |
    | `kafka-broker-2` | `data-0-kafka-broker-2` | `broker` |
    | `kafka-controller-3` | `data-0-kafka-controller-3` | `controller` |
    | `kafka-controller-4` | `data-0-kafka-controller-4` | `controller` |
    | `kafka-controller-5` | `data-0-kafka-controller-5` | `controller` |

6. Confirm the failover:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get pvc "data-0-${FAILED_POD}" -n telemetry
    kubectl get pods -n telemetry -l strimzi.io/cluster=kafka -o wide
    ```

    The claim is `Bound` on `omnia-kafka-local`, and the pod runs on the spare
    node and reaches `1/1 Running`. Repeat the health checks from the safety
    gates: all Kafka pods are `1/1 Running`, and `kubectl get kafka kafka -n telemetry`
    reports `Ready: True`. Kafka then replicates the missing partition data back
    to the broker.

### Part B: Replace the disk live

After a technician replaces the failed drive, prepare only the new drive and
return the node to the cluster. The node does not reboot and is not reprovisioned.
The node becomes the new spare if Part A moved its broker, or it rejoins Kafka if
you skipped Part A.

1. On the repaired node, identify the replacement disk and record its serial
   number. The new disk must be unused and of the type declared in `disk_type`:

    ```bash title="Run on: repaired node"
    lsblk -o NAME,SIZE,SERIAL,MODEL,TYPE,FSTYPE
    ```

2. Update the serial number in the approved disk map on the OIM, and verify the
   row of the node:

    ```bash title="Run on: OIM"
    sed -i 's/<old_serial>/<new_serial>/' <nfs_k8s_mount_point>/local_disk_mapping/disk-map.approved.json
    jq '.rows[] | select(.node=="<node_ip>")' <nfs_k8s_mount_point>/local_disk_mapping/disk-map.approved.json
    ```

3. If you select the disk of this node with `node_overrides`, also update `disk_id`
   in `storage_config.yml`, so that later Orchestrator runs write the same value
   and do not overwrite the change:

    ```yaml title="File: storage_config.yml"
        node_overrides:
          - node: "10.60.0.104"
            disk_id: "<new_serial_or_wwn>"
    ```

4. Clear stale signatures on the replacement disk. The script refuses a disk that
   carries foreign partitions or filesystems:

    ```bash title="Run on: repaired node"
    vgs <stale_vg> 2>/dev/null && vgchange -an <stale_vg> && vgremove -ff -y <stale_vg>
    wipefs -af /dev/<new_dev>*
    partprobe /dev/<new_dev>
    udevadm settle --timeout=30
    ```

5. Prepare the disk. The `--marker` option names a file that marks a completed
   preparation. A marker path that does not exist forces a fresh preparation. The
   script works only on the one disk that matches the approved serial number. It
   never changes other disks or other volume groups:

    ```bash title="Run on: repaired node"
    /usr/local/bin/local-disk-prep.sh \
      --purpose kafka \
      --entry <entry_name> \
      --node <node_ip> \
      --status-dir <nfs_k8s_mount_point>/local_disk_mapping \
      --map-file <nfs_k8s_mount_point>/local_disk_mapping/disk-map.approved.json \
      --disk-type <disk_type> \
      --disk-identity <serial_or_wwn> \
      --volume-group omnia-kafka-vg \
      --marker /tmp/no_marker
    ```

    The script resolves the disk, removes an old `omnia-kafka-vg`, creates the
    physical volume and the volume group, and writes `status-<node_ip>.json` with
    `"result": "ok"`.

6. Remove the disable marker on the OIM, and restore the label:

    ```bash title="Run on: OIM"
    rm -f <nfs_k8s_mount_point>/local_disk_mapping/kafka-label-disabled-<node_ip>
    ```

    ```bash title="Run on: repaired node"
    /usr/local/bin/local-disk-prep.sh \
      --label-only \
      --purpose kafka \
      --entry <entry_name> \
      --node <node_ip> \
      --status-dir <nfs_k8s_mount_point>/local_disk_mapping
    ```

7. Verify the repaired node:

    ```bash title="Run on: repaired node"
    vgs omnia-kafka-vg
    pvs /dev/<new_dev>
    ```

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true
    kubectl get pods -n telemetry -l strimzi.io/cluster=kafka -o wide
    ```

    `omnia-kafka-vg` is active on the replacement disk, and the node carries the
    label `omnia.dell.com/kafka-storage=true`. After Part A, the node runs no Kafka
    pod and is the spare for the next failure. Confirm that its status is `ok`:

    ```bash title="Run on: OIM"
    cat <nfs_k8s_mount_point>/local_disk_mapping/status-<node_ip>.json
    ```

If a new drive is not visible in `lsblk` after a hot swap, rescan the SCSI bus on
the node:

```bash title="Run on: repaired node"
for h in /sys/class/scsi_host/*; do echo "- - -" > "$h/scan"; done
udevadm settle --timeout=15
```

### Fallback: Reprovision the node

Use this method when the node operating system is compromised or inaccessible, or
when Part B cannot reach the node.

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

## Expand Kafka volume storage

The `omnia-kafka-local` StorageClass supports online volume expansion
(`allowVolumeExpansion: true`). You can expand a Kafka volume while the broker is
running, with no pod restart. The data is preserved. You can only increase the
size of a volume.

This section expands one volume, or a set of volumes, directly through its
PersistentVolumeClaim (PVC). To change the size of all Kafka volumes through
`persistence_size` and a Telemetry run instead, see
[Expand Kafka volumes](../HowTo/orchestrator/configure_kafka_local_storage.md#expand-kafka-volumes).

### Check the free space

The new size must fit in the free space of the volume group `omnia-kafka-vg` on
the node that hosts the volume.

1. Find the node that hosts the broker or controller:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get pod <pod_name> -n telemetry -o wide
    ```

2. Check the free space that TopoLVM reports for every Kafka node. The value is in
   bytes and already excludes the TopoLVM reserve:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get nodes -l omnia.dell.com/kafka-storage=true \
      -o custom-columns=NODE:.metadata.name,FREE_BYTES:.metadata.annotations.'capacity\.topolvm\.io/omnia-kafka-vg'
    ```

    To read the free space of the volume group on one node directly:

    ```bash title="Run on: Kafka worker node"
    vgs omnia-kafka-vg -o vg_name,vg_free
    ```

### Expand the volumes

Patch the PVC. The patch changes the volume size online and does not change the
StorageClass.

1. Expand one broker or controller. Replace `<pod_name>` with the pod, for example
   `kafka-broker-0`, and `<new_size>` with a size larger than the current size,
   for example `16Gi`:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl patch pvc data-0-<pod_name> -n telemetry \
      --type merge \
      -p '{"spec":{"resources":{"requests":{"storage":"<new_size>"}}}}'
    ```

2. To expand all brokers to the same size, for example from `8Gi` to `16Gi`:

    ```bash title="Run on: OIM or Kubernetes control plane"
    for broker in kafka-broker-0 kafka-broker-1 kafka-broker-2; do
      kubectl patch pvc "data-0-${broker}" -n telemetry \
        --type merge \
        -p '{"spec":{"resources":{"requests":{"storage":"16Gi"}}}}'
    done
    ```

    To expand the controllers, repeat the loop with `kafka-controller-3`,
    `kafka-controller-4`, and `kafka-controller-5`.

3. Set `persistence_size` in `telemetry_config.yml` to the same value, so that a
   later Telemetry run uses the size that the volumes already have. See
   [Configure Kafka on Local Storage](../HowTo/orchestrator/configure_kafka_local_storage.md#expand-kafka-volumes).

### Verify the expansion

1. Confirm that the PVC capacity changed:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get pvc -n telemetry -l strimzi.io/pool-name=broker
    ```

    `CAPACITY` shows the new size, and the status is `Bound`.

2. Confirm that the filesystem expanded inside the pod:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl exec -n telemetry <pod_name> -c kafka -- df -h /var/lib/kafka/data-0
    ```

    The filesystem size shows the new capacity.

3. Confirm that the pods did not restart:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get pods -n telemetry -l strimzi.io/pool-name=broker
    ```

    The `RESTARTS` count of each pod does not increase.

4. Confirm the cluster health:

    ```bash title="Run on: OIM or Kubernetes control plane"
    kubectl get kafka kafka -n telemetry
    ```

    Kafka reports `Ready: True`.

!!! note "Not enough free space"

    If you request more space than `omnia-kafka-vg` has free on the node, TopoLVM
    does not expand the volume. The PVC keeps its current size, Kafka keeps running
    with no data loss, and `kubectl describe pvc data-0-<pod_name> -n telemetry`
    shows the resize failure in its events. Free space on the node, or request a
    smaller size.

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
   [Fallback: Reprovision the node](#fallback-reprovision-the-node), step 6.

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
    ansible-playbook cleanup_orchestrator.yml --tags k8s -e delete_sinks_volume=true
    ```

    Kubernetes cleanup also unmounts the shared Kubernetes storage and removes
    its `/etc/fstab` entries. Full cleanup, run with
    `./omnia.sh --run orchestrator --tags cleanup -e delete_sinks_volume=true`,
    performs the same Kafka teardown and also cleans every other enabled
    Orchestrator component.

    With `delete_sinks_volume=true`, Orchestrator:

    - Deletes the `omnia-kafka-local` StorageClass.
    - Removes the `omnia.dell.com/kafka-storage` label from the nodes.
    - Uninstalls the TopoLVM Helm release and deletes the `topolvm-system`
      namespace.
    - On each Kafka node, removes the logical volumes, deactivates and removes
      the volume group, and wipes the disk signature.
    - Removes the `local_disk_mapping` directory from the `nfs_k8s` share.

    Without `delete_sinks_volume=true`, Orchestrator keeps the Kafka volume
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

# Debugging Snapshot Metadata Service

## Overview

This document describes the debugging process and fixes for issues encountered when using the CSI Snapshot Metadata Service with the hostpath CSI driver.

## Initial Problem

When attempting to list snapshot metadata using the `snapshot-metadata-lister` tool, the following error occurred:

```bash
kubectl exec -n csi-client csi-client -c run-client -- /tools/snapshot-metadata-lister -n default -s raw-pvc-snap-1

Error: GetMetadataAllocated(default,raw-pvc-snap-1).Recv: rpc error: code = Unavailable desc = failed to get VolumeSnapshotClass 'csi-hostpath-snapclass': volumesnapshotclasses.snapshot.storage.k8s.io "csi-hostpath-snapclass" is forbidden: User "system:serviceaccount:csi-driver:csi-snapshot-metadata" cannot get resource "volumesnapshotclasses" in API group "snapshot.storage.k8s.io" at the cluster scope
```

## Environment Details

- **Snapshot Name:** `raw-pvc-snap-1`
- **Namespace:** `default`
- **PVC:** `pvc-raw` (raw block volume)
- **VolumeSnapshotClass:** `csi-hostpath-snapclass`
- **CSI Driver:** `hostpath.csi.k8s.io`
- **Snapshot Status:** Ready to use (`readyToUse: true`)
- **Snapshot Handle:** `bf040519-c561-11f0-9b2e-028b4c803a3d`

### VolumeSnapshot Details

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: raw-pvc-snap-1
  namespace: default
spec:
  source:
    persistentVolumeClaimName: pvc-raw
  volumeSnapshotClassName: csi-hostpath-snapclass
status:
  boundVolumeSnapshotContentName: snapcontent-78f3099c-7f1d-4577-bf6c-3c401b543a16
  creationTime: "2025-11-19T16:06:45Z"
  readyToUse: true
  restoreSize: 10Mi
```

---

## Issue #1: RBAC Permission Error

### Problem

The service account `system:serviceaccount:csi-driver:csi-snapshot-metadata` did not have permission to access `volumesnapshotclasses` at the cluster scope.

**Error Message:**
```
volumesnapshotclasses.snapshot.storage.k8s.io "csi-hostpath-snapclass" is forbidden: 
User "system:serviceaccount:csi-driver:csi-snapshot-metadata" cannot get resource "volumesnapshotclasses" 
in API group "snapshot.storage.k8s.io" at the cluster scope
```

### Root Cause

The ClusterRole `external-snapshot-metadata-runner` defined in `deploy/snapshot-metadata-cluster-role.yaml` was missing the `volumesnapshotclasses` resource in its permissions list.

**Original ClusterRole:**
```yaml
# To access volumesnapshot and volumesnapshotcontents
- apiGroups:
  - snapshot.storage.k8s.io
  resources:
  - volumesnapshots
  - volumesnapshotcontents
  # volumesnapshotclasses was MISSING
  verbs:
  - get
  - list
```

### Solution

Add `volumesnapshotclasses` to the resources list in the ClusterRole.

**Updated ClusterRole:**
```yaml
# To access volumesnapshot and volumesnapshotcontents
- apiGroups:
  - snapshot.storage.k8s.io
  resources:
  - volumesnapshots
  - volumesnapshotcontents
  - volumesnapshotclasses  # ← ADDED
  verbs:
  - get
  - list
```

### Fix Applied

1. **Updated the file:** `deploy/snapshot-metadata-cluster-role.yaml`

2. **Applied the changes:**
   ```bash
   kubectl apply -f deploy/snapshot-metadata-cluster-role.yaml
   ```

3. **Output:**
   ```
   clusterrole.rbac.authorization.k8s.io/external-snapshot-metadata-runner configured
   ```

### Verification

After applying the fix, the RBAC error was resolved, but a new error appeared:

```
Error: GetMetadataAllocated(default,raw-pvc-snap-1).Recv: rpc error: code = NotFound desc = cannot find the snapshot
```

---

## Issue #2: Cannot Find Snapshot

### Problem

After fixing the RBAC issue, the snapshot metadata service reported that it could not find the snapshot, even though the snapshot existed and was ready to use.

**Error Message:**
```
rpc error: code = NotFound desc = cannot find the snapshot
```

### Investigation

1. **Checked the snapshot existence:**
   ```bash
   kubectl get volumesnapshot raw-pvc-snap-1 -n default
   ```
   Result: Snapshot exists and `readyToUse: true`

2. **Checked the CSI driver logs:**
   ```bash
   kubectl logs -n csi-driver csi-snapshot-metadata-0 --all-containers=true --tail=50
   ```
   Found error:
   ```
   E1119 16:08:46.505050 failed to get response from CSI driver: 
   rpc error: code = NotFound desc = cannot find the snapshot
   ```

3. **Located the snapshot file in the main CSI driver pod:**
   ```bash
   kubectl exec -n default csi-hostpathplugin-0 -c hostpath -- find /csi-data-dir -name "*bf040519*"
   ```
   Result: `/csi-data-dir/bf040519-c561-11f0-9b2e-028b4c803a3d.snap` (Found!)

4. **Checked the snapshot file in the metadata pod:**
   ```bash
   kubectl exec -n csi-driver csi-snapshot-metadata-0 -c hostpath -- find /csi-data-dir -name "*bf040519*"
   ```
   Result: No files found!

### Root Cause

The `csi-snapshot-metadata-0` StatefulSet in the `csi-driver` namespace runs its own instance of the hostpath CSI driver. However, this pod was **missing the `csi-data-dir` volume mount** that points to `/var/lib/csi-hostpath-data/` on the host.

**Architecture:**
- **Main CSI driver pod:** `csi-hostpathplugin-0` (namespace: `default`)
  - Has hostPath volume: `/var/lib/csi-hostpath-data/` → `/csi-data-dir`
  - Contains the actual snapshot data

- **Metadata service pod:** `csi-snapshot-metadata-0` (namespace: `csi-driver`)
  - Contains: `csi-snapshot-metadata` sidecar + `hostpath` driver
  - **Missing:** hostPath volume to access snapshot data
  - Result: The hostpath driver in this pod couldn't find the snapshot files

### Original StatefulSet Configuration

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: csi-snapshot-metadata
  namespace: csi-driver
spec:
  template:
    spec:
      containers:
      - name: csi-snapshot-metadata
        volumeMounts:
        - mountPath: /csi
          name: socket-dir
        - mountPath: /tmp/certificates
          name: csi-snapshot-metadata-server-certs
      - name: hostpath
        volumeMounts:
        - mountPath: /csi
          name: socket-dir
        # ← MISSING: /csi-data-dir mount
      volumes:
      - name: socket-dir
        emptyDir: {}
      - name: csi-snapshot-metadata-server-certs
        secret:
          secretName: csi-snapshot-metadata-certs
      # ← MISSING: csi-data-dir hostPath volume
```

### Solution

Add the `csi-data-dir` hostPath volume to the StatefulSet and mount it in the `hostpath` container.

### Fix Applied

1. **Patched the StatefulSet:**
   ```bash
   kubectl patch statefulset csi-snapshot-metadata -n csi-driver --type='json' -p='[
     {
       "op": "add",
       "path": "/spec/template/spec/volumes/-",
       "value": {
         "name": "csi-data-dir",
         "hostPath": {
           "path": "/var/lib/csi-hostpath-data/",
           "type": "DirectoryOrCreate"
         }
       }
     },
     {
       "op": "add",
       "path": "/spec/template/spec/containers/1/volumeMounts/-",
       "value": {
         "name": "csi-data-dir",
         "mountPath": "/csi-data-dir"
       }
     }
   ]'
   ```

2. **Output:**
   ```
   statefulset.apps/csi-snapshot-metadata patched
   ```

3. **Deleted the pod to trigger recreation:**
   ```bash
   kubectl delete pod csi-snapshot-metadata-0 -n csi-driver
   ```

4. **Waited for the pod to be ready:**
   ```bash
   kubectl wait --for=condition=ready pod/csi-snapshot-metadata-0 -n csi-driver --timeout=60s
   ```

### Verification After Fix

1. **Verified the volume is mounted:**
   ```bash
   kubectl get pod csi-snapshot-metadata-0 -n csi-driver -o jsonpath='{.spec.volumes[?(@.name=="csi-data-dir")]}'
   ```
   Output:
   ```json
   {"hostPath":{"path":"/var/lib/csi-hostpath-data/","type":"DirectoryOrCreate"},"name":"csi-data-dir"}
   ```

2. **Verified snapshot file accessibility:**
   ```bash
   kubectl exec -n csi-driver csi-snapshot-metadata-0 -c hostpath -- find /csi-data-dir -name "*.snap"
   ```
   Output:
   ```
   /csi-data-dir/bf040519-c561-11f0-9b2e-028b4c803a3d.snap
   ```

---

## Final Verification

### Test Command

```bash
kubectl exec -n csi-client csi-client -c run-client -- /tools/snapshot-metadata-lister -n default -s raw-pvc-snap-1
```

### Successful Output

```
Record#   VolCapBytes  BlockMetadataType   ByteOffset     SizeBytes
------- -------------- ----------------- -------------- --------------
      1       10485760      FIXED_LENGTH           4096           4096
      1       10485760      FIXED_LENGTH          12288           4096
      1       10485760      FIXED_LENGTH          20480           4096
      1       10485760      FIXED_LENGTH          28672           4096
      1       10485760      FIXED_LENGTH          36864           4096
```

✅ **Success!** The snapshot metadata service is now fully functional.

---

## Summary of Changes

### 1. Code Changes

**File:** `deploy/snapshot-metadata-cluster-role.yaml`

Added `volumesnapshotclasses` to the RBAC permissions:

```diff
 # To access volumesnapshot and volumesnapshotcontents
 - apiGroups:
   - snapshot.storage.k8s.io
   resources:
   - volumesnapshots
   - volumesnapshotcontents
+  - volumesnapshotclasses
   verbs:
   - get
   - list
```

### 2. Runtime Configuration Changes

**StatefulSet:** `csi-snapshot-metadata` (namespace: `csi-driver`)

Added the missing hostPath volume and volume mount:

```yaml
# Added to spec.template.spec.volumes
- name: csi-data-dir
  hostPath:
    path: /var/lib/csi-hostpath-data/
    type: DirectoryOrCreate

# Added to spec.template.spec.containers[1].volumeMounts (hostpath container)
- name: csi-data-dir
  mountPath: /csi-data-dir
```

---

## Lessons Learned

1. **RBAC Completeness:** When a sidecar needs to access Kubernetes resources, ensure all related resources are included in the ClusterRole. The `volumesnapshotclasses` resource is required to retrieve snapshot class details, not just `volumesnapshots` and `volumesnapshotcontents`.

2. **Storage Access for Metadata Services:** When deploying a snapshot metadata service separately from the main CSI driver, ensure both pods have access to the same underlying storage where snapshot data is stored. This is especially critical for hostPath-based drivers.

3. **Pod Architecture:** The `csi-snapshot-metadata-0` pod contains both:
   - The `csi-snapshot-metadata` sidecar (handles the gRPC API)
   - A separate `hostpath` CSI driver instance (provides snapshot data)
   
   These two containers communicate via a Unix socket in `/csi`, but the hostpath driver needs access to the actual snapshot files on disk.

4. **Debugging Approach:**
   - Start with RBAC errors (they're usually straightforward)
   - Check if resources exist and are in the correct state
   - Verify data accessibility from all relevant pods
   - Compare volume mounts between working and non-working pods

---

## Related Pod Information

### pod-raw (Consumer Pod)

**Original Issue:** ImagePullBackOff with deprecated busybox image

**Status:** `pod-raw` (namespace: `default`)
- **Image:** Changed from `gcr.io/google_containers/busybox` to `busybox:1.36`
- **Volume Device:** `/dev/loop3` mounted from PVC `pvc-raw` (raw block device)
- **Status:** Running successfully

This pod was fixed earlier by updating to a modern busybox image that uses OCI format instead of the deprecated Docker Image Format v1.

---

## Additional Resources

- **CSI Snapshot Metadata Specification:** Part of the CSI spec for retrieving changed block metadata
- **SnapshotMetadataService CRD:** `cbt.storage.k8s.io/v1alpha1`
- **Example Deployment Files:** Located in `deploy/example/` directory

---

## Commands Reference

### Check Snapshot Status
```bash
kubectl get volumesnapshot <snapshot-name> -n <namespace>
kubectl describe volumesnapshot <snapshot-name> -n <namespace>
```

### Check Snapshot Content
```bash
kubectl get volumesnapshotcontent
kubectl describe volumesnapshotcontent <content-name>
```

### Check SnapshotMetadataService
```bash
kubectl get snapshotmetadataservice
kubectl describe snapshotmetadataservice <driver-name>
```

### Check Metadata Service Logs
```bash
kubectl logs -n csi-driver csi-snapshot-metadata-0 -c csi-snapshot-metadata
kubectl logs -n csi-driver csi-snapshot-metadata-0 -c hostpath
```

### List Snapshot Metadata
```bash
kubectl exec -n csi-client csi-client -c run-client -- \
  /tools/snapshot-metadata-lister -n <namespace> -s <snapshot-name>
```

---

## Conclusion

Both issues have been resolved:

1. ✅ **RBAC permissions updated** - Added `volumesnapshotclasses` access
2. ✅ **Storage access fixed** - Added hostPath volume mount to metadata service pod

The CSI Snapshot Metadata Service is now fully operational and can successfully retrieve changed block metadata from snapshots.


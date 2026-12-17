## Creating a SnapshotInplaceRestore
Restores to the original namespace/ Pulls all application data, including kubernetes objects from the appVault and applies directly back into the source namespace.

* Deletes all objects in the namespace that are in scope for restoration (see application and resourceFilters)
* Disables all the snapshot and backup schedules
* Re Creates all objects in the namespace that are in scope for restoration
* Workloads scale backup identical to the state when the backup was created.

### Inner workings of the restore Process
* The data on the exising PV (volume) is deleted (erased)
* The PVC is deleted in the application namespace
* The snapshot associated with the $ARCHIVE_PATH is used to create a temporary flex volume in OnTap
  * A temporary PV & PVC are created 
* A new PVC is created on the original (erased) volume on the application namespace
* Pod is created in trident-protect where all the data is copied from the temporary flex volume (PV/PVC) to the new PVC / exisitng PV in the application namespace.
* The temporary pod, flex volume (PV/PVC) are deleted.
* The flex volume is deleted in OnTap skipping the restore queue.



## Delete data from the pod PVC

`Note`: The /nfs filesystem will report capacity as the `/nfs/.snapshot` directory has snapshot associated in the volume.

```bash
YOUR_PROJECT=andrew
oc rsh httpd-xxx-bbbb
Defaulted container "httpd" out of: httpd, update (init)
sh-4.4$ rm /nfs/*
sh-4.4$ rm /iscsi/*
sh-4.4$ df -h /nfs /iscsi
Filesystem                                                 Size  Used Avail Use% Mounted on
10.0.0.151:/prod_pvc_c2ca31f3_0a10_4b61_a55b_f1bc8ce0fa6c  3.0G  205M  2.9G   7% /nfs
/dev/mapper/3600a09806c574232645d61413841616d              2.0G   24K  1.8G   1% /iscsi
```

## Identify desired snapshot to restore from
```bash
YOUR_PROJECT=andrew
oc get snapshot -n $YOUR_PROJECT
NAME                          APP      RECLAIM POLICY   STATE       ERROR   AGE
custom-5fd2f-20261217032000   andrew   Delete           Completed           23m
custom-5fd2f-20261217032500   andrew   Delete           Completed           18m
custom-5fd2f-20261217033000   andrew   Delete           Completed           13m
custom-5fd2f-20261217033500   andrew   Delete           Completed           8m6s
custom-5fd2f-20261217034000   andrew   Delete           Completed           3m6s
```

## Locate the appArchivepath and appVault
```bash
ARCHIVE_PATH=$(oc get snapshot custom-5fd2f-20261217033000 -o jsonpath='{.status.appArchivePath}' -n andrew)

APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')

echo $ARCHIVE_PATH
echo $APP_VAULT_NAME
```

## Create the SnapshotInplaceRestore
```bash
YOUR_PROJECT=andrew
oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: SnapshotInplaceRestore
metadata:
  name: snapshot-in-place-restore-1
  namespace: ${YOUR_PROJECT}
spec:
  appArchivePath: ${ARCHIVE_PATH}
  appVaultRef: ${APP_VAULT_NAME}
EOF
```

## Review the status - 1
```bash
YOUR_PROJECT=andrew
oc get SnapshotInplaceRestore,pods,schedule,pvc -n $YOUR_PROJECT
NAME                                                                         STATE     ERROR   AGE
snapshotinplacerestore.protect.trident.netapp.io/snapshot-in-place-restore-1  Running           6s

NAME                       READY   STATUS    RESTARTS   AGE
pod/httpd-79bf7457c6-5ppp2   1/1     Running   0          55m

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   true      Custom                        153m

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS          VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-1f6130ea-af1f-4438-9aa8-7e4968c319f4   2Gi        RWO            storage-class-iscsi   <unset>                 55m
persistentvolumeclaim/nfs     Bound    pvc-c2ca31f3-0a10-4b61-a55b-f1bc8ce0fa6c   3Gi        RWO            storage-class-nfs     <unset>                 55m
```


## Review the status - 2
```bash
YOUR_PROJECT=andrew
oc get SnapshotInplaceRestore,pods,schedule,pvc -n $YOUR_PROJECT
NAME                                                                         STATE     ERROR   AGE
snapshotinplacerestore.protect.trident.netapp.io/snapshot-in-place-restore-1   Running           38s

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   false     Custom                        153m
```

## Review the status - 3
```bash
YOUR_PROJECT=andrew
oc get SnapshotInplaceRestore,pods,schedule,pvc -n $YOUR_PROJECT
NAME                                                                         STATE       ERROR   AGE
snapshotinplacerestore.protect.trident.netapp.io/snapshot-in-place-restore-1   Completed           76s

NAME                       READY   STATUS    RESTARTS   AGE
pod/httpd-79bf7457c6-2kw8t   1/1     Running   0          27s

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   true      Custom                        154m

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS          VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-1f6130ea-af1f-4438-9aa8-7e4968c319f4   2Gi        RWO            storage-class-iscsi   <unset>                 33s
persistentvolumeclaim/nfs     Bound    pvc-c2ca31f3-0a10-4b61-a55b-f1bc8ce0fa6c   3Gi        RWO            storage-class-nfs     <unset>                 33s
```

## Review restored data
```
oc rsh httpd-yyy-aaa
Defaulted container "httpd" out of: httpd, update (init)
sh-4.4$ ls -la /nfs
total 205620
drwxrwxrwx. 2 root       root      4096 Dec 17 02:09 .
dr-xr-xr-x. 1 root       root        85 Dec 17 03:54 ..
-rw-r--r--. 1 1000940000 root 104857600 Dec 17 02:09 file3
-rw-r--r--. 1 1000940000 root 104857600 Dec 17 02:09 file4
sh-4.4$
sh-4.4$ ls -la /iscsi
total 204808
drwxrwsr-x. 3 root       1000940000      4096 Dec 17 02:09 .
dr-xr-xr-x. 1 root       root              85 Dec 17 03:54 ..
-rw-rw-r--. 1 1000940000 1000940000 104857600 Dec 17 02:09 file1
-rw-rw-r--. 1 1000940000 1000940000 104857600 Dec 17 02:09 file2
drwxrws---. 2 root       1000940000      4096 Dec 16 23:54 lost+found
```

## Cleanup
Delete the completed SnapshotInplaceRestore object
```bash
YOUR_PROJECT=andrew
oc delete SnapshotInplaceRestore snapshot-in-place-restore-1 -n $YOUR_PROJECT
```

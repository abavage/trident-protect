## Creating a backupinplacerestore
Restores to the original namespace/ Pulls all application data, including kubernetes objects from the appVault and applies directly back into the source namespace.

* Deletes all objects in the namespace that are in scope for restoration (see application and resourceFilters)
* Disables all the snapshot and backup schedules
* Re Creates all objects in the namespace that are in scope for restoration
* Workloads scale backup identical to the state when the backup was created.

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

## Identify desired backup to restore from
```bash
YOUR_PROJECT=andrew
oc get backup -n $YOUR_PROJECT
oc get backup 
NAME                          APP      RECLAIM POLICY   STATE       ERROR   AGE
custom-5fd2f-20261217020000   andrew   Retain           Completed           29m
custom-5fd2f-20261217020500   andrew   Retain           Completed           24m
custom-5fd2f-20261217021000   andrew   Retain           Completed           19m
custom-5fd2f-20261217021500   andrew   Retain           Completed           14m
custom-5fd2f-20261217022000   andrew   Retain           Completed           9m8s
```

## Locate the appArchivepath and appVault
```bash
ARCHIVE_PATH=$(oc get backup custom-5fd2f-20261217022000 -o jsonpath='{.status.appArchivePath}' -n andrew)

APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')

echo $ARCHIVE_PATH
echo $APP_VAULT_NAME

```

## Create the BackupInplaceRestore
```bash
YOUR_PROJECT=andrew
oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: BackupInplaceRestore
metadata:
  name: backup-in-place-restore-1
  namespace: ${YOUR_PROJECT}
spec:
  appArchivePath: ${ARCHIVE_PATH}
  appVaultRef: ${APP_VAULT_NAME}
EOF
```

## Review the status - 1
```bash
YOUR_PROJECT=andrew
oc get BackupInplaceRestore,pods,schedule,pvc -n $YOUR_PROJECT
NAME                                                                       STATE     ERROR   AGE
backupinplacerestore.protect.trident.netapp.io/backup-in-place-restore-1   Running           25s

NAME                       READY   STATUS    RESTARTS   AGE
pod/httpd-79bf7457c6-k5vq4   1/1     Running   0          168m

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   false     Custom                        81m

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS          VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Lost     pvc-1f6130ea-af1f-4438-9aa8-7e4968c319f4   0                         storage-class-iscsi   <unset>                 168m
persistentvolumeclaim/nfs     Lost     pvc-c2ca31f3-0a10-4b61-a55b-f1bc8ce0fa6c   0                         storage-class-nfs     <unset>                 168m
```

## Review the status - 2
Pods, pvc, svc have been deleted.
Schedule is disabled
```bash
YOUR_PROJECT=andrew
oc get BackupInplaceRestore,pods,schedule -n $YOUR_PROJECT
NAME                                                                       STATE     ERROR   AGE
backupinplacerestore.protect.trident.netapp.io/backup-in-place-restore-1   Running           2m5s

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   false     Custom                        83m
```

## Review the status - 3
Pods, pvc, svc have been re-created
```bash
YOUR_PROJECT=andrew
oc get BackupInplaceRestore,pods,schedule,pvc -n $YOUR_PROJECT
NAME                                                                       STATE       ERROR   AGE
backupinplacerestore.protect.trident.netapp.io/backup-in-place-restore-1   Completed           3m44s

NAME                       READY   STATUS    RESTARTS   AGE
pod/httpd-79bf7457c6-zgf8m   1/1     Running   0          56s

NAME                                             ENABLED   GRANULARITY   STATE   ERROR   AGE
schedule.protect.trident.netapp.io/snap-sched1   true      Custom                        84m

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS          VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-1f6130ea-af1f-4438-9aa8-7e4968c319f4   2Gi        RWO            storage-class-iscsi   <unset>                 78s
persistentvolumeclaim/nfs     Bound    pvc-c2ca31f3-0a10-4b61-a55b-f1bc8ce0fa6c   3Gi        RWO            storage-class-nfs     <unset>                 78s
```

## Review restored data
```
oc rsh httpd-yyy-aaa
Defaulted container "httpd" out of: httpd, update (init)
sh-4.4$ ls -la /nfs
total 205620
drwxrwxrwx. 2 root       root      4096 Dec 17 02:09 .
dr-xr-xr-x. 1 root       root        85 Dec 17 02:53 ..
-rw-r--r--. 1 1000940000 root 104857600 Dec 17 02:09 file3
-rw-r--r--. 1 1000940000 root 104857600 Dec 17 02:09 file4

sh-4.4$ ls -la /iscsi
total 204808
drwxrwsr-x. 3 root       1000940000      4096 Dec 17 02:09 .
dr-xr-xr-x. 1 root       root              85 Dec 17 02:53 ..
-rw-rw-r--. 1 1000940000 1000940000 104857600 Dec 17 02:09 file1
-rw-rw-r--. 1 1000940000 1000940000 104857600 Dec 17 02:09 file2
drwxrws---. 2 root       1000940000      4096 Dec 16 23:54 lost+found

```

## Cleanup
Delete the completed BackupInplaceRestore object
```bash
YOUR_PROJECT=andrew
oc delete BackupInplaceRestore backup-in-place-restore-1 -n $YOUR_PROJECT
```







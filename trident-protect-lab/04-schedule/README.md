## Schedule Creation
A `schedule` is a defined process where both `backups` AND OR `snapshots` are run at a sepecific time, with prescribed retention counts of both `backups` and `snasphots`. Think, cronjob when a schedule is run.

The exmple below is running every 5 minutes, retaining 5 snapshots on the local disk arrary and 5 backups in the appVault.

Schedules need to be created on both Primary and Secondary clusters. 

Note: The schedule is `disabled` on the secondary cluster.


## Required Information
Get the appVault name

```
$ YOUR_PROJECT=andrew
$ APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')
$ echo $APP_VAULT_NAME
```

Get the application name
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
$ echo $APPLICATION_NAME
```


## Primary Cluster

```
oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: Schedule
metadata:
  name: snap-sched1
spec:
  appVaultRef: ${APP_VAULT_NAME}
  applicationRef: ${APPLICATION_NAME}
  backupRetention: "5"
  enabled: true
  granularity: Custom
  recurrenceRule: |-
    DTSTART:20261001T000000Z
    RRULE:FREQ=MINUTELY;INTERVAL=5
  snapshotRetention: "5"
EOF
```

## Secondary Cluster
Note: The schedule is disabled.
```
oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: Schedule
metadata:
  name: snap-sched1
spec:
  appVaultRef: ${APP_VAULT_NAME}
  applicationRef: ${APPLICATION_NAME}
  backupRetention: "5"
  enabled: false
  granularity: Custom
  recurrenceRule: |-
    DTSTART:20261001T000000Z
    RRULE:FREQ=MINUTELY;INTERVAL=5
  snapshotRetention: "5"
EOF
```

## Schedule review on the Primary Cluster
```
$ oc get schedule snap-sched1
NAME          ENABLED   GRANULARITY   STATE   ERROR   AGE
snap-sched1   true      Custom                        1m
```

## Schedule review on the Secondary Cluster
```
$ oc get schedule snap-sched1
NAME          ENABLED   GRANULARITY   STATE   ERROR   AGE
snap-sched1   false     Custom                        1m
```


## Review snapshots and backups on the Primary Cluster
The schedule will create snashots and backup every 5 minutes.

```
$ oc get snapshot,backup
NAME                                                             APP   RECLAIM POLICY   STATE       ERROR   AGE
snapshot.protect.trident.netapp.io/custom-cf177-20261207071500   andrew   Delete           Completed           2m1s

NAME                                                           APP   RECLAIM POLICY   STATE       ERROR   AGE
backup.protect.trident.netapp.io/custom-cf177-20261207071500   andrew  Retain           Completed             2m1s

```

## Review the application
The application will now report "PROTECTION STATE" as Protected.
```
$ YOUR_PROJECT=andrew
$ oc get application ${YOUR_PROJECT}
NAME         PROTECTION STATE   AGE
andrew       Protected          19m
```


### Review the s3 bucket
```
$ aws s3 ls s3://<bucket-name>/ --recursive --human-readable --summarize
...
...
2026-12-12 16:25:16    4.4 KiB andrew_131bd8eb-861a-4b86-80a1-de67aaef80f5/snapshots/20261212062500_custom-249a0-20261212062500_21578fb9-5e9c-4b9b-ad20-13d8dc7d2836/volume_snapshots.json
2026-12-12 16:17:53   39 Bytes appVault.json
2026-12-12 16:17:53  191 Bytes metadata-key.json

Total Objects: 76
   Total Size: 400.3 MiB
```


## Review snapshot directory in the pod
When a schedule is created and snapshots have been created the source snapshots and contents can be viewed on the nfs volumes in the pod.

This feature is only avilable on nfs volumes. This is not possible with iscsi or other block volumes.

```
$ oc rsh httpd-69dbcd4db5-lnmkb ls -al /nfs/.snapshot/
Defaulted container "httpd" out of: httpd, update (init)
total 32
drwxrwxrwx. 8 root root 4096 Dec 12 06:45 .
drwxrwxrwx. 2 root root 4096 Dec 12 06:05 ..
drwxrwxrwx. 2 root root 4096 Dec 12 06:05 snapshot-bd92e625-2841-440a-8422-0a83b51975d9
```

The data in the snapshots can be viewed AND copied out to the same or different directory in the pod or `oc cp` to the local system.
```
$ oc rsh httpd-69dbcd4db5-lnmkb ls -al /nfs/.snapshot/
sh-4.4$ ls /nfs/
file3 file4

sh-4.4$ ls -al /nfs/.snapshot
total 32
drwxrwxrwx. 8 root root 4096 Dec 12 06:55 .
drwxrwxrwx. 2 root root 4096 Dec 12 06:05 ..
drwxrwxrwx. 2 root root 4096 Dec 12 06:05 snapshot-bd92e625-2841-440a-8422-0a83b51975d9

sh-4.4$ ls -al /nfs/.snapshot/snapshot-bd92e625-2841-440a-8422-0a83b51975d9
total 205624
drwxrwxrwx. 2 root       root      4096 Dec 12 06:05 .
drwxrwxrwx. 8 root       root      4096 Dec 12 06:55 ..
-rw-r--r--. 1 1000900000 root 104857600 Dec 12 06:05 file3
-rw-r--r--. 1 1000900000 root 104857600 Dec 12 06:05 file4

sh-4.4$ cp /nfs/.snapshot/snapshot-bd92e625-2841-440a-8422-0a83b51975d9/file4 /tmp/
sh-4.4$ ls -al /tmp/file4
-rw-r--r--. 1 1000900000 root 104857600 Dec 12 06:58 /tmp/file4

```


Note: The `.snapshot` directory in the root of the nfs needs to be explicity addressed.

This will work as advertised
```bash
ls -la /nfs/.snapshot/
```

This will fail and the .snapshot won't be displayed.
```bash
ls -la /nfs/
```
## Schedule Creation
A `schedule` is a defined process where both `backups` AND OR `snapshots` are run at a sepecific time, with prescribed retention counts of both `backups` and `snasphots`. Think, cronjob when a schedule is run.

The exmple below is running every 5 minutes, retaining 5 snapshots on the local disk arrary and 5 backups in the appVault.

Schedules need to be created on both Primary and Secondary clusters. 

Note: The schedule is `disabled` on the secondary cluster.


## Required Information
Get the appVault name

```
$ YOUR_PROJECT=andrew
APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')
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
  appVaultRef: ${$APP_VAULT_NAME}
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
  appVaultRef: ${$APP_VAULT_NAME}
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
The application will now report PROTECTION STATE as Partial.
It display as protected till the `appmirrorrelationship` has been set on the Secondary Cluster.
```
$ YOUR_PROJECT=andrew
$ oc get application ${YOUR_PROJECT}
NAME         PROTECTION STATE   AGE
andrew       Partial            19m
```
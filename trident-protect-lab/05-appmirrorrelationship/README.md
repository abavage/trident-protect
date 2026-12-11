## AppMirrorRelationship (AMR)
The `amr` is the CR that enables and drives cross cluster replication utilizing  SnapMirror within OnTap. AN `amr` directly references the `appVault`, `application` and target `storageClasses`.

## Creating an AMR
The `amr` is `always` created on the Secondary cluster eg the cluster that is `NOT` running the live application.

## Required Information
Several items of information are required to populate the `amr`

Get the appVault name - Primary Cluster
```
$ YOUR_PROJECT=andrew
APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')
$ echo $APP_VAULT_NAME
```

Get the application name - Primary Cluster
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
$ echo $APPLICATION_NAME
```

Get the application UID - Primary Cluster
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
APPLICATION_UID=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.spec.sourceApplicationUID}')

$ echo $APPLICATION_NAME
$ echo $APPLICATION_UID
```

## Create the `amr`on the Secondary Cluster
The `amr` will:
* Initiate the SnapMirror relationship between Secondary & Primary disk arrays.
* Create a relationship between the source namespace and destination namespace.
* Replicate snapshots every 5 minutes
  * The replciated snapshots are not the snapshots created by the schedule.
* With a desired state of `Established`


```
$ YOUR_PROJECT=andrew
$ oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: AppMirrorRelationship
metadata:
  name: ${YOUR_PROJECT}
  namespace: ${YOUR_PROJECT}
spec:
  desiredState: Established
  destinationAppVaultRef: ${APP_VAULT_NAME}
  namespaceMapping:
  - destination: ${YOUR_PROJECT}
    source: ${YOUR_PROJECT}
  recurrenceRule: |-
    DTSTART:20261001T000000Z
    RRULE:FREQ=MINUTELY;INTERVAL=5
  sourceAppVaultRef: ${APP_VAULT_NAME}
  sourceApplicationName: ${APPLICATION_NAME}
  sourceApplicationUID: ${APPLICATION_UID}
  storageClassMapping:
    - source: storage-class-iscsi
      destination: storage-class-iscsi
    - source: storage-class-nfs
      destination: storage-class-nfs
EOF
```

## Review the AMR status on the Secondary Cluster
The `amr` will transition though the Establishing and Established as the data is transfered between the Primary -> Secondary disk arrays.

```
$ oc get amr andrew -n andrew -w
NAME         DESIREDSTATE   STATE          ERROR   AGE
andrew       Established                           2s
andrew       Established    Establishing           5s
andrew       Established    Establishing           38s
andrew       Established    Established            1m12s

```

## Review the application status - Primary Cluster

The expected output is to have a `PROTECTION STATE` of `Protected` as both the `schedule` and `amr` have been created and operational.

```
$ YOUR_PROJECT=andrew
$ oc get application ${YOUR_PROJECT}
NAME         PROTECTION STATE        AGE
andrew       Protected               10m
```
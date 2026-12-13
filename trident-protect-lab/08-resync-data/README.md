## Replication Status
At this point the application is running on the Secondary cluster. No replication is enabled between the Secondary -> Primary arrays. A Re Sync Process needs to be initiated.

## Resyncing Data
The high level steps to resync data from the Secondary Cluster -> Primary Cluster:
* Deleteing the exising AMR on the Secondary Cluster
* Create the AMR on the Primary Cluster.

## Delete the exising AMR on the Secondary Cluster

```
$ YOUR_PROJECT=andrew
$ AMR_SECONDARY=$(oc get amr  andrew -o jsonpath='{.metadata.name}' -n ${YOUR_PROJECT})
$ oc delete amr ${AMR_SECONDARY} -n ${YOUR_PROJECT}
```

## Gather Required information - Secondary Cluster

Get the appVault name - Secondary Cluster
```
$ YOUR_PROJECT=andrew
$ APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')
$ echo $APP_VAULT_NAME
```

Get the application name - Secondary Cluster
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
$ echo $APPLICATION_NAME
```

Get the application UID - Secondary Cluster
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
$ APPLICATION_UID=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.uid}')

$ echo $APPLICATION_NAME
$ echo $APPLICATION_UID
```

## Re-Create the AMR - Primary Cluster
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

## Review the AMR status on the Primary Cluster
The `amr` will transition though the Establishing and Established as the data is transfered between the Secondary -> Primary disk arrays.

```
$ oc get amr ${YOUR_PROJECT} -n ${YOUR_PROJECT} -w
NAME     DESIRED STATE   STATE          ERROR   AGE
andrew   Established     Establishing           51s
andrew   Established     Established            61s
```

## Cluster and Replication Status
At this point the all the work loads are running on the Secondary cluster and the replication is flowing Secondary -> Primary disk arrays.

## Snapshots and Backups on Primary Cluster
Once the AMR has been recreated on the Primary cluster all the Snapshots on the Primary cluster will be removed due to their Retention Policy (delete). Backups will remain in the appVault as their retention policy is Retain.



## Cut Back to Primary
To cut back to the Primary Cluster run all the steps from  [06-cutover-to-secondary](../06-cutover-to-secondary/README.md), [07-promote-secondary](../07-promote-secondary/README.md), and [08-resync-data](../08-resync-data/README.md). All steps are run in an inverse fashion.


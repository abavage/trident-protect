## Controller cut over Primary to Secondary 
The preferred method to cutover in a controlled mannner is via a `ShutdownSnapshot` on the Primary Cluster. 

The `ShutdownSnapshot` will perform the following tasks:
* Shutdown all work loads associated with the `application`
* Snapshots are taken of the PVC's and metadata copied into the appVault
* Backups are taken of the PVC's and metadata copied into the appVault
* ALL namespace objects are removed from the namespace / application.

The `ShutdownSnapshot` will `NOT` perform the following tasks:
* Disabling any `schedules` associated with the `application`.

## Disable Schedules associted with the application - Primary Cluster
```
$ oc get schedule snap-sched1
$ oc patch schedule snap-sched1 --type=merge -p '{"spec":{"enabled":false}}'
```

## Required Information
Several items of information are required to populate the `ShutdownSnapshot`

Get the appVault name - Primary Cluster
```
$ YOUR_PROJECT=andrew
$ APP_VAULT_NAME=$(oc get appvault "${YOUR_PROJECT}-appvault" -n trident-protect -o jsonpath='{.metadata.name}')
$ echo $APP_VAULT_NAME
```

Get the application name - Primary Cluster
```
$ YOUR_PROJECT=andrew
$ APPLICATION_NAME=$(oc get application "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}')
$ echo $APPLICATION_NAME
```


## Apply the `ShutdownSnapshot` 
```
$ YOUR_PROJECT=andrew
oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: ShutdownSnapshot
metadata:
  name: cutover-shutdown-snap
  namespace: ${YOUR_PROJECT}
spec:
  appVaultRef: ${APP_VAULT_NAME}
  applicationRef: ${APPLICATION_NAME}
EOF
```


## Review the status of the ShutdownSnapshot
```
$ oc get shutdownsnapshot cutover-shutdown-snap  -w
NAME                    APP      STATE       ERROR   AGE
cutover-shutdown-snap   andrew   Running             2s
cutover-shutdown-snap   andrew   Running             18s
cutover-shutdown-snap   andrew   Running             47s
cutover-shutdown-snap   andrew   Completed           64s
```

## Confirm the running workloads have been removed
Any `PVCs` will remain in a Bound state.
All other resources will be removed.
```
$ oc get pods,pvc,route,svc
NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-010acef3-aa44-4fb4-9383-286093810e73   1Gi        RWO            storage-class-iscsi        <unset>                 5h26m
persistentvolumeclaim/nfs     Bound    pvc-0d01fbd8-4372-4ee3-a8f2-b66ab02a1492   2Gi        RWO            storage-class-nfs        <unset>                 5h26m
```

## ShutdownSnapshot Completed
At this point the ShutdownSnapshot has been completed.
The next steps will be to Promote the AMR on the Secondary Cluster to start the workloads.
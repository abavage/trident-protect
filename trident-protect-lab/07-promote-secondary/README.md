## Promoting Secondary Cluster to run the workloads
The main step is to promote the `amr` on the Secondary cluster from `Established` to `Promoted` and seed the `amr` with the data captured from the ShutdownSnapshot.

## Get the appArchivePath out of the ShutdownSnapshot - Primary Cluster
When the ShutdownSnapshot is executed the metadata is pushed to appVault on a sepcific path within the appVault.

```
$ YOUR_PROJECT=andrew
$ oc get shutdownsnapshot cutover-shutdown-snap -n $YOUR_PROJECT
$ SNAP_PATH=$(oc get shutdownsnapshot cutover-shutdown-snap -n $YOUR_PROJECT -o jsonpath='{.status.appArchivePath}' | awk -F/ '{print $3}')
$ echo $SNAP_PATH
```

## On the Secondary Cluster Promote the AMR
Patch the `amr` on the Secondary cluster and seed it with the data generated from the ShutdownSnapshot.

```
$ YOUR_PROJECT=andrew
$ AMR=$(oc get amr "${YOUR_PROJECT}" -o jsonpath='{.metadata.name}' -n ${YOUR_PROJECT})
$ oc patch amr ${AMR} -n ${YOUR_PROJECT} --type=merge -p '{"spec":{"desiredState":"Promoted","promotedSnapshot":"${SNAP_PATH}"}}'
```

## Review the `amr` status
```
$ YOUR_PROJECT=andrew
$ oc get amr andrew -n ${YOUR_PROJECT} -w
NAME     DESIREDSTATE   STATE         ERROR    AGE
andrew   Established    Established            2h
andrew   Promoted       Established            2h
andrew   Promoted       Promoting              2h
andrew   Promoted       Promoting              2h
andrew   Promoted       Promoted               2h
```

## Review the workloads
Once the `amr` has been Promoted all the workloads will start with the `exact` same configuration as they were running before the shutdownsnapshot was created.

Note: The route has been re created EXACTLY as it was on the Primary Cluster. It is not going to work on the Secondary cluster. It needs to be adjusted.


```
$ YOUR_PROJECT=andrew
$ oc get pods,pvc,route,svc -n ${YOUR_PROJECT}
NAME                         READY   STATUS    RESTARTS   AGE
pod/httpd-7c6c5cbdb4-thzcv   1/1     Running   0          2m

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-010acef3-aa44-4fb4-9383-286093810e73   1Gi        RWO            storage-class-iscsi        <unset>                 6h32m
persistentvolumeclaim/nfs     Bound    pvc-0d01fbd8-4372-4ee3-a8f2-b66ab02a1492   2Gi        RWO            storage-class-nfs        <unset>                 6h32m

NAME                             HOST/PORT                                              PATH   SERVICES   PORT        TERMINATION     WILDCARD
route.route.openshift.io/httpd   httpd-andrew.apps.rosa.one.b0ur.p3.openshiftapps.com          httpd      8080-8080   edge/Redirect   None

NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/httpd   ClusterIP   172.30.13.23   <none>        8080/TCP   2m
```

## Enable Schedules associted with the application - Secondary Cluster
```
$ oc get schedule snap-sched1
$ oc patch schedule snap-sched1 --type=merge -p '{"spec":{"enabled":true}}'
```


## Review the Application status
The application will report as Partial protected as no snapshots or backups have been created.
```
$ oc get application
NAME     PROTECTION STATE   AGE
andrew   Partial            55m
```


## Snapshots, Backups, and Applications
Once the snapshots or backups have been created the application will report as Protected.

```
oc get snapshot,backup,application
NAME                                                             APP      RECLAIM POLICY   STATE       ERROR   AGE
snapshot.protect.trident.netapp.io/custom-c519f-20261212074500   andrew   Delete           Completed           4m14s

NAME                                                           APP      RECLAIM POLICY   STATE       ERROR   AGE
backup.protect.trident.netapp.io/custom-c519f-20261212074500   andrew   Retain           Completed           4m15s

NAME                                           PROTECTION STATE   AGE
application.protect.trident.netapp.io/andrew   Protected          73m
```


## Review the data on the PVC
The data will be will be identical on the PVC's when the workloads were running on the Primary cluster. The shutdownsnapshot has ensured that the absolute latest data was caputured in the snapshot and backup. The delta will be zero.

```
$ oc rsh httpd-69dbcd4db5-t8wws ls -la /nfs/
Defaulted container "httpd" out of: httpd, update (init)
total 205620
drwxrwxrwx. 2 root       root      4096 Dec 12 06:05 .
dr-xr-xr-x. 1 root       root        85 Dec 12 07:21 ..
-rw-r--r--. 1 1000900000 root 104857600 Dec 12 06:05 file3
-rw-r--r--. 1 1000900000 root 104857600 Dec 12 06:05 file4
```

## Replication Status
At this point the application is running on the Secondary cluster. No replication is enabled between the Secondary -> Primary arrays. A Re Sync Process needs to be initiated.

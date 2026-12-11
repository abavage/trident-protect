## Deployment Creation and data generation

Create a basic deployment with svc, route, and pvc's. Plus add junk data into the each pvc.

Change to assigned project and apply the file.
```
$ YOUR_PROJECT=andrew
$ oc project $ YOUR_PROJECT
$ oc apply -f 01.deploy.svc.route.pvc.yaml
```


Check that deployment has started.
```
$ oc get pods,pvc,route,svc
NAME                         READY   STATUS    RESTARTS   AGE
pod/httpd-7c6c5cbdb4-thzcv   1/1     Running   0          7m34s

NAME                          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/iscsi   Bound    pvc-010acef3-aa44-4fb4-9383-286093810e73   1Gi        RWO            storage-class-iscsi       <unset>                 7m33s
persistentvolumeclaim/nfs     Bound    pvc-0d01fbd8-4372-4ee3-a8f2-b66ab02a1492   2Gi        RWO            storage-class-nfs        <unset>                 7m33s

NAME                             HOST/PORT                                              PATH   SERVICES   PORT        TERMINATION     WILDCARD
route.route.openshift.io/httpd   httpd-andrew.apps.rosa.one.b0ur.p3.openshiftapps.com          httpd      8080-8080   edge/Redirect   None

NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/httpd   ClusterIP   172.30.13.23   <none>        8080/TCP   7m34s

```

Generate junk data on each pvc /iscsi & /nfs
```
$ oc rsh <pod>
sh-4.4$ cd /iscsi
sh-4.4$ dd if=/dev/urandom bs=1024k count=100 of=file1
sh-4.4$ dd if=/dev/urandom bs=1024k count=100 of=file2
sh-4.4$ du -sh file1 file2
100M	file1
100M	file2


sh-4.4$ cd /nfs
sh-4.4$ dd if=/dev/urandom bs=1024k count=100 of=file3
sh-4.4$ dd if=/dev/urandom bs=1024k count=100 of=file3
sh-4.4$ du -sh file3 file4
100M	file3
100M	file4

sh-4.4$ df -h /nfs /iscsi
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme4n1    2.0G  201M  1.7G  11% /nfs
/dev/nvme5n1    974M  201M  758M  21% /iscsi
```

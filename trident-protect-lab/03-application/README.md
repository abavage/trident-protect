## Create the application
The `application` is the top level object in trident-protect. It is created in on the Primary Cluster and only created once. It is referenced by all other ojects when interacting with trident-protect.

For simplicity in the lab use your project name as the `application` name. 

`Note: The resourceFilter has been left as an exampe only on how to Include or Exclude resources in the application`.


```
$ YOUR_PROJECT=andrew
$ oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: Application
metadata:
  name: ${YOUR_PROJECT}
  namespace: ${YOUR_PROJECT}
spec:
  includedNamespaces:
  - namespace: ${YOUR_PROJECT}
  #resourceFilter:
  #  resourceMatchers:
  #  - kind: PersistentVolumeClaim
  #    version: v1
  #    names:
  #    - nfs
  #  resourceSelectionCriteria: Include
EOF
```

## Review the application status

The expected output is to have a `PROTECTION STATE` and None till a schedule has been created.

```
$ YOUR_PROJECT=andrew
$ oc get application ${YOUR_PROJECT}
NAME         PROTECTION STATE   AGE
andrew       None               10m
```

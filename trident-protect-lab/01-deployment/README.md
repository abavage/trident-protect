# Deploy the application and generate test data

In this exercise, you will deploy a sample HTTP application on the **primary cluster** and create test data on two persistent volumes.

The manifest creates:

- An `httpd` Deployment.
- A Service and an HTTPS Route.
- A 1 GiB PersistentVolumeClaim (PVC) named `iscsi`, mounted at `/iscsi`.
- A 2 GiB PVC named `nfs`, mounted at `/nfs`.

The lab storage classes must be configured to provide iSCSI and NFS storage respectively.

## Before you begin

- Connect to the primary OpenShift cluster.
- Confirm that your assigned project exists.
- Confirm that the `storage-class-iscsi` and `storage-class-nfs` storage classes are available.
- Run the following commands from the `01-deployment` directory.

## Deploy the application

Replace `andrew` with your assigned project name.

```bash
YOUR_PROJECT=andrew
oc project "$YOUR_PROJECT"
oc apply -f 01.deploy.svc.route.pvc.yaml
```

Wait for the Deployment to become available:

```bash
oc rollout status deployment/httpd --timeout=300s
```

Review the application resources:

```bash
oc get pods,pvc,route,svc
```


## Generate test data

Find the application pod:

```bash
oc get pods -l app=httpd
```

Replace `<pod-name>` with the name shown, then open a shell:

```bash
oc rsh <pod-name>
```

### Write data to the iSCSI volume

Create two files containing 100 MiB of random data each:

```bash
cd /iscsi
dd if=/dev/urandom of=file1 bs=1024k count=100
dd if=/dev/urandom of=file2 bs=11024k count=100
du -sh file1 file2
```


### Write data to the NFS volume

Create another two files containing 100 MiB of random data each:

```bash
cd /nfs
dd if=/dev/urandom of=file3 bs=1024k count=100
dd if=/dev/urandom of=file4 bs=1024k count=100
du -sh file3 file4
```


## Expected outcome

The application is running on the primary cluster, both PVCs are bound, and each persistent volume contains two test files.

The application is ready to be registered with Trident Protect in a later exercise.

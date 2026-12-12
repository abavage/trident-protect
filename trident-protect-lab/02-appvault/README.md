## Create the appVault and secrets for the appVault

### Primary & Secondary Clusters
This process needs to be run on `BOTH` the primary and secondary clusters.

Each cluster is connecting to the same appVault for all snapshot, backup, and restoration activities.

---


### Create the secret for accessing the appVault in the trident-protect namespace.


The name of the secret will be prefixed with your project name.

Both `aws_access_key_id` & `aws_secret_access_key` will be supplied on the meeting chat.

The `bucketName` will also be provided with all the initial config items. 

`KOPIA_PASSWORD` is any random sting used as an encryption key and is used to authenticate with and encrypt the Kopia data mover repository stored in your AppVault object storage bucket.

```
$ YOUR_PROJECT=andrew
$ oc create secret generic -n trident-protect $YOUR_PROJECT-aws-s3-keys --from-literal=accessKeyID=<aws_access_key_id> --from-literal=secretAccessKey=<aws_secret_access_key>

$ oc create secret generic -n trident-protect $YOUR_PROJECT-appvault-secret --from-literal=KOPIA_PASSWORD=918631d81bb94296
```

### Create the appVault

Update `bucketName: <UPDATE_HERE>` with the supplied bucketName.

```
$ YOUR_PROJECT=andrew

$ oc apply -f - <<EOF
apiVersion: protect.trident.netapp.io/v1
kind: AppVault
metadata:
  name: ${YOUR_PROJECT}-appvault
  namespace: trident-protect
spec:
  dataMoverPasswordSecretRef: $YOUR_PROJECT-appvault-secret
  providerConfig:
    azure:
      accountName: ""
      bucketName: ""
      endpoint: ""
    gcp:
      bucketName: ""
      projectID: ""
    s3:
      bucketName: <UPDATE_HERE>
      endpoint: s3.us-east-1.amazonaws.com
  providerCredentials:
    accessKeyID:
      valueFromSecret:
        key: accessKeyID
        name: ${YOUR_PROJECT}-aws-s3-keys
    secretAccessKey:
      valueFromSecret:
        key: secretAccessKey
        name: ${YOUR_PROJECT}-aws-s3-keys
  providerType: AWS
EOF
```

### Get the status of the appVault
```
$ YOUR_PROJECT=andrew
$ oc get appvault ${YOUR_PROJECT}-appvault -n trident-protect 

```

### Expected Status
```
$ oc get appvault -n trident-protect
NAME              STATE       ERROR   MESSAGE   AGE
andrew-appvault   Available                     45s

```

### Review the s3 bucket
```
$ aws s3 ls s3://<bucket-name>
2026-12-12 16:17:53         39 appVault.json
2026-12-12 16:17:53        191 metadata-key.json
```

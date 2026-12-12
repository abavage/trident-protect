# Trident Protect Lab

This hands-on lab introduces application protection and disaster recovery with NetApp Trident Protect across two OpenShift clusters.

You will deploy a sample application on a primary cluster, protect its configuration and persistent data, replicate it to a secondary cluster, and perform a controlled cutover.

![Trident Protect lab architecture](images/lab_diagram.png)

## Lab goals

By completing this lab, you will learn how to:

- Deploy a sample application using both iSCSI and NFS persistent storage.
- Configure AppVault resources so both clusters can access the object storage used for protection and recovery.
- Define an Application resource to identify the Kubernetes resources and persistent volumes to protect.
- Schedule snapshots and backups with retention policies.
- Configure an AppMirrorRelationship to replicate application data using ONTAP SnapMirror.
- Perform a controlled shutdown of the primary application using a ShutdownSnapshot.
- Promote the replicated application on the secondary cluster and verify its recovery.

## Architecture

The lab uses two OpenShift clusters backed by NetApp ONTAP storage:

- **Primary cluster:** Runs the application and creates its protection copies.
- **Secondary cluster:** Receives replicated data and hosts the application after cutover.
- **Object storage:** Stores application metadata and backup data through AppVault resources.
- **ONTAP SnapMirror:** Replicates persistent volume data between the storage systems.

Snapshots provide recovery points on the storage system. Backups store application data in object storage. SnapMirror provides storage replication for recovery on the secondary cluster.

## Lab walkthrough

1. [Deploy the sample application and generate data](01-deployment/README.md)
2. [Configure AppVault access on both clusters](02-appvault/README.md)
3. [Define the protected application](03-application/README.md)
4. [Create protection schedules](04-schedule/README.md)
5. [Configure application replication](05-appmirrorrelationship/README.md)
6. [Shut down the primary application for cutover](06-cutover-to-secondary/README.md)
7. [Promote the application on the secondary cluster](07-promote-secondary/README.md)
8. [Resyc the data from secondary cluster to primary cluster](08-resync-data/README.md)

## Before you begin

The facilitator will provide cluster access, an assigned project name, object storage details, and credentials.

Both clusters will have Trident and Trident Protect installed, the required storage classes and snapshot support configured, and the ONTAP connectivity, and peering needed for SnapMirror replication.

Follow the cluster designation in each exercise carefully. Replace example project names and placeholders with the values assigned to you.

## Expected outcome

At the end of the lab, you will understand how Trident Protect combines Kubernetes application metadata, storage snapshots, object storage backups, and SnapMirror replication to recover an application on a secondary cluster.


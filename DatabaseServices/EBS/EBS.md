# **AWS EBS (Elastic Block Store)**

## **1. What is EBS?**

**Amazon Elastic Block Store (EBS)** is a block-level storage service provided by AWS that allows you to attach additional storage volumes (virtual hard disks) to EC2 instances.

- EBS provides additional disk space to EC2 instances.
- It is used when an EC2 instance runs out of its existing storage capacity.
- An EBS volume can be attached to an EC2 instance and used like a physical hard drive.
- You can increase the size of an EBS volume when additional storage is required.
- You can create snapshots of EBS volumes for backup and recovery.
- Snapshots can be used to create new EBS volumes and attach them to other EC2 instances.

**Example:**

Suppose your EC2 instance has 30 GB of storage, but your application requires 100 GB.

You can:

1. Create a 70 GB EBS volume.
2. Attach it to your EC2 instance.
3. Format and mount the volume.
4. Use it as additional storage.

## **2. EBS Volume Types**

AWS provides different EBS volume types based on performance requirements.

There are two major categories:

**1. General Purpose SSD**

Used for applications requiring balanced storage performance and cost.

- `gp3`
- `gp2`

**2. Provisioned IOPS SSD**

Used for applications requiring high IOPS and consistent, intensive read/write operations.

- `io2`
- `io1`

### **3. Comparison of EBS Volume Types**

| Feature        | gp3               | gp2               | io2                     | io1                     |
| -------------- | ----------------- | ----------------- | ----------------------- | ----------------------- |
| Category       | General Purpose   | General Purpose   | Provisioned IOPS        | Provisioned IOPS        |
| Max IOPS       | 16,000            | 16,000            | 256,000\*               | 64,000                  |
| Max throughput | 1,000 MiB/s       | 250 MiB/s         | 4,000 MiB/s\*           | 1,000 MiB/s\*           |
| Typical use    | General workloads | General workloads | I/O-intensive workloads | I/O-intensive workloads |

\*Figures are maximums under supported configurations; actual limits depend on volume size, instance capabilities and other configuration constraints.

### **4. Understanding IOPS and Throughput**

These two terms are important when comparing EBS volume performance.

**IOPS (Input/Output Operations Per Second)**

- Measures how many read/write operations a storage volume can perform per second.
- Higher IOPS means the volume can handle more individual storage operations.
- Important for databases and transaction-heavy applications.

**Throughput**

- Measures how much data can be transferred per second.
- Usually measured in MiB/s.
- Higher throughput means more data can be read or written per second.
- Important for workloads involving large files and sequential data transfers.

**Example:**

Consider a database application handling thousands of transactions.

- IOPS determines how many individual storage operations it can handle.
- Throughput determines how much data it can transfer per second.

### **5. When to Use Each EBS Volume Type**

| Volume | When to use                                                   |
| ------ | ------------------------------------------------------------- |
| gp3    | Recommended general-purpose storage for most workloads        |
| gp2    | General-purpose workloads and existing deployments            |
| io2    | Mission-critical databases and highly demanding I/O workloads |
| io1    | Applications requiring provisioned IOPS                       |

**Important points:**

- `gp3` generally provides better price-performance and independent configuration of IOPS and throughput.
- `gp2` performance scales with volume size.
- `io2` is designed for high-performance, high-durability workloads.
- `io1` is an older provisioned IOPS option.
- Provisioned IOPS volumes are generally more expensive than general-purpose volumes.

## **6. Topics covered in this EBS session**

The instructor plans to cover the following practical operations:

1. Creating an EBS volume.
2. Increasing the capacity/size of an existing EBS volume.
3. Creating an EBS snapshot.
4. Creating a new EBS volume from a snapshot.
5. Attaching the volume to another EC2 instance.
6. Mounting an EBS volume inside an EC2 instance using Linux commands.

## **7. Important AWS Exam Concepts**

- **EBS = Persistent block storage for EC2.**
- EBS volumes are AZ-specific resources.
- An EBS volume must generally be in the same Availability Zone as the EC2 instance to which it is attached.
- EBS snapshots are point-in-time backups stored in AWS-managed S3 infrastructure.
- You can create new EBS volumes from snapshots.
- EBS volumes can be resized without recreating the EC2 instance, although OS-level partition and filesystem expansion may also be required.


Revision tip

&#x20;Remember this distinction:


- **IOPS** → Number of operations per second.
- **Throughput** → Amount of data transferred per second.
- **gp3** → General-purpose workloads.
- **io2** → High-performance, I/O-intensive workloads.

**Note:** The lecture's figures are useful for understanding the comparison, but AWS limits can change. The notes above use the standard maximum specifications for these volume families.

## Steps

<img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/e0c9ce3d-cfd9-49e1-b16f-828c0b7c5a8a" />


## Step 1: Launch an EC2 Instance

<img width="527" height="392" alt="image" src="https://github.com/user-attachments/assets/aa7125d0-f540-435b-89a1-c5ad7de5c311" />

### Choose AMI
<img width="561" height="306" alt="image" src="https://github.com/user-attachments/assets/39e81029-8572-450a-bc9c-23ea003c2043" />

## Key Pair

<img width="407" height="417" alt="image" src="https://github.com/user-attachments/assets/6ab5a6c9-ba9e-460c-8994-c50a88725815" />

### (Private Key)
<img width="445" height="391" alt="image" src="https://github.com/user-attachments/assets/99c324e2-8232-4f2a-80ac-5c29190b8ab4" />


### Go to Networking

<img width="661" height="388" alt="image" src="https://github.com/user-attachments/assets/aad6fdf8-4d41-4dbb-ba8c-5620ef681198" />

#### Select a VPC in networking

<img width="499" height="275" alt="image" src="https://github.com/user-attachments/assets/883e09b2-6e81-47fc-9887-4b43e068aef7" />

#### Enable SSH 

<img width="566" height="329" alt="image" src="https://github.com/user-attachments/assets/7673e7af-1a0e-4f3c-bd4b-b2da63686b6f" />

#### Attaching a Default Volume to EC2 Instance (Different thna EBS Volume)

<img width="532" height="256" alt="image" src="https://github.com/user-attachments/assets/9b92b9cb-1cb2-4e39-891b-ae04668ae350" />



#### Launch an Instance

<img width="831" height="236" alt="image" src="https://github.com/user-attachments/assets/74f6b02d-7056-457a-b742-b245f8bece60" />


### Instance Summary

<img width="683" height="408" alt="image" src="https://github.com/user-attachments/assets/706338f3-663a-42f1-bafa-a937c84aafb1" />


### Copy the SSH Command
<img width="574" height="313" alt="image" src="https://github.com/user-attachments/assets/54265b28-80c0-4525-abe9-59361684c87f" />

## Connect to EC2 Instance

<img width="523" height="339" alt="image" src="https://github.com/user-attachments/assets/e4ec9831-60e5-4c5f-a486-b612e90af93f" />

## Check list of volumes

<img width="477" height="249" alt="image" src="https://github.com/user-attachments/assets/3b4fc510-b3d4-4e7f-b1a0-b2f4ce42501f" />

----------

## Step 2: Configuring EBS Volume
# **AWS EBS – Configuring and Attaching an EBS Volume**

## **1. Creating an EBS Volume**

EBS volumes can be created from the EC2 dashboard.

**Steps:**

1. Open the AWS Management Console.
2. Search for **EC2**.
3. In the left navigation panel, find **Elastic Block Store → Volumes**.
4. Click **Create volume**.
5. Select the required volume type, such as `gp3`.
6. Specify the volume size (e.g., 100 GB).
7. Select the Availability Zone.
8. Optionally provide a snapshot ID if creating the volume from an existing snapshot.
9. Click **Create volume**.

### **Important configuration parameters**

| Parameter         | Description                                             |
| ----------------- | ------------------------------------------------------- |
| Volume type       | Storage performance category, e.g. gp3                  |
| Size              | Storage capacity, e.g. 100 GB                           |
| Availability Zone | AZ in which the volume will be created                  |
| Snapshot ID       | Existing snapshot used to create a volume               |
| Tags              | Key-value pairs used to identify and organize resources |

## **2. Understanding Availability Zone (AZ)**

Important for AWS exams

**An EBS volume and its EC2 instance must be in the same Availability Zone to attach the volume.**

For example:

| Resource     | Region     | Availability Zone |
| ------------ | ---------- | ----------------- |
| EC2 Instance | EU North 1 | eu-north-1a       |
| EBS Volume   | EU North 1 | eu-north-1a       |



Correct configuration

&#x20;The volume can be attached because both resources are in the same AZ.



If the EBS volume is in `eu-north-1b` and the EC2 instance is in `eu-north-1a`, you cannot directly attach it.

**Remember:**

- Region = Geographic AWS location.
- Availability Zone = Isolated location within a Region.
- EBS volumes are AZ-specific resources.

## **3. Naming an EBS Volume**

After creating the volume:

1. Select the volume.
2. Add a Name tag.
3. Example: `ebs1-100gb-gp3`.
4. Save the changes.

Naming resources helps identify them when managing multiple volumes.

## **4. Attaching an EBS Volume to EC2**

Volume status: Available

After creation, the volume is not automatically attached to an EC2 instance.

**Steps:**

1. Navigate to EC2 → Elastic Block Store → Volumes.
2. Select the newly created EBS volume.
3. Click **Actions → Attach volume**.
4. Select the target EC2 instance.
5. Specify a device name.
6. Click **Attach volume**.

### **Understanding Device Names**

When attaching an EBS volume, AWS asks for a device name.

Examples:

- `/dev/sdf`
- `/dev/sdg`
- `/dev/sdh`
- `/dev/sdk`

The device name identifies the requested block device attachment.

**Important:** The device name requested in AWS does not necessarily match the actual Linux device name. For example, an EC2 instance using Nitro-based virtualization may expose the volume as `/dev/nvme1n1`.

## **5. Verify the Attached EBS Volume in Linux**

Once attached, connect to your EC2 instance through SSH or EC2 Instance Connect.

Run:

```
lsblk
```

**Purpose:** Lists available block devices, their sizes and partition information.

Example output:

```
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0    8G  0 disk
├─nvme0n1p1 259:1    0    8G  0 part /
nvme1n1     259:2    0  100G  0 disk
```

Here:

- `nvme0n1` → Existing 8 GB disk.
- `nvme1n1` → Newly attached 100 GB EBS volume.

The new volume is visible, but it is not necessarily ready for storing files.

## **6. Identify Disk Partitions**

Run:

```
sudo fdisk -l
```

**Purpose:** Lists available disks, their sizes, partition tables and partition information.

Look for the newly attached 100 GB disk.

Example:

```
Disk /dev/nvme1n1: 100 GiB
```

Copy or note its actual device path because you will need it for subsequent commands.

## **7. Important distinction: Attached vs Mounted**

This is particularly important.

| Stage     | Meaning                                             |
| --------- | --------------------------------------------------- |
| Created   | EBS volume exists in AWS.                           |
| Attached  | Volume is connected to the EC2 instance.            |
| Formatted | A filesystem has been created on the disk.          |
| Mounted   | Filesystem is accessible through a Linux directory. |

**An attached EBS volume is not automatically usable for storing files.** It generally needs filesystem preparation and mounting first.

## **Practical workflow – Remember this sequence**

1

**Create EBS Volume**

Choose gp3, size and AZ

2

**Attach to EC2**

Select instance and device name

3

**Identify Disk**

Run lsblk

4

**Inspect Disk**

Run sudo fdisk -l

5

**Check Filesystem**

Determine whether formatting is needed

6

**Mount Volume**

Make storage accessible to Linux

## **Commands covered so far**

| Command         | Purpose                   |
| --------------- | ------------------------- |
| `lsblk`         | List block devices        |
| `sudo fdisk -l` | List disks and partitions |

**Important safety note:** Do not format a disk blindly. Formatting an already-used disk can destroy existing data. First inspect its filesystem using `lsblk -f` or `sudo blkid`.

The next part of the lecture will cover checking the filesystem, formatting the new EBS volume, creating a mount directory and mounting the volume.


<img width="272" height="372" alt="image" src="https://github.com/user-attachments/assets/fa3e7d26-aa80-4234-91fc-295a1fc639b1" />

<img width="700" height="308" alt="image" src="https://github.com/user-attachments/assets/f3cc940f-70c0-4f31-aed8-8b082b07ae98" />

<img width="208" height="136" alt="image" src="https://github.com/user-attachments/assets/7a0338f8-9d8e-4016-90f6-e1b6a66a55ba" />

<img width="534" height="404" alt="image" src="https://github.com/user-attachments/assets/aa8ceab4-13d7-4517-94b3-0fcca65bf059" />

<img width="595" height="367" alt="image" src="https://github.com/user-attachments/assets/459bf019-bc0e-4f24-9118-8c210a35e400" />

<img width="693" height="253" alt="image" src="https://github.com/user-attachments/assets/317d736e-bef2-4032-bf59-02945d264731" />

<img width="813" height="333" alt="image" src="https://github.com/user-attachments/assets/83808ea6-3d7a-4880-b6a8-25b2e249d5c4" />

<img width="736" height="363" alt="image" src="https://github.com/user-attachments/assets/a4eecc3a-1092-4cb3-a1e7-5f23ee63ab88" />

<img width="642" height="443" alt="image" src="https://github.com/user-attachments/assets/6ca70d6e-2b59-40e3-979e-8924b8acaf83" />

<img width="717" height="342" alt="image" src="https://github.com/user-attachments/assets/f0711dda-0d03-4bf7-b114-c3ebfaa5953e" />

<img width="733" height="321" alt="image" src="https://github.com/user-attachments/assets/27975424-ad43-4bb9-8384-99c6156b482e" />

<img width="246" height="235" alt="image" src="https://github.com/user-attachments/assets/260226b3-e1a7-40d4-a62b-6b8b7c8c4d95" />


## Attach Volume

<img width="662" height="436" alt="image" src="https://github.com/user-attachments/assets/adb45446-3418-4dbd-8802-af297e1d52df" />

#### Select Instance ID

<img width="484" height="384" alt="image" src="https://github.com/user-attachments/assets/621de19d-1603-43a4-9cf4-6d90564af4f4" />


#### Assign Device Name

<img width="614" height="383" alt="image" src="https://github.com/user-attachments/assets/2efcf860-7023-4e2a-827b-c3efa92d23bd" />

#### Successfully Attached

<img width="754" height="403" alt="image" src="https://github.com/user-attachments/assets/c3c39c6d-aac0-48ab-bb35-684bdad151ad" />


#### Verify the volumes

<img width="626" height="360" alt="image" src="https://github.com/user-attachments/assets/76d5cb2e-3bd4-4263-8533-fffcffa10eeb" />



<img width="419" height="53" alt="image" src="https://github.com/user-attachments/assets/b52d84ce-2fe8-444e-bc1b-b2c5de54a170" />

<img width="383" height="363" alt="image" src="https://github.com/user-attachments/assets/79f2d027-aa93-438c-a992-7147119e7f77" />


#### Check file system

<img width="419" height="77" alt="image" src="https://github.com/user-attachments/assets/88429f37-6cab-4f16-9e9c-1e8d42368125" />

---------

## Step 3: Mounting the volumes


<img width="567" height="182" alt="image" src="https://github.com/user-attachments/assets/a6eda053-e482-4aef-9bb0-feab45047c48" />

<img width="546" height="136" alt="image" src="https://github.com/user-attachments/assets/c6da1a59-bbe7-46e5-ae13-b483f506e497" />


<img width="449" height="183" alt="image" src="https://github.com/user-attachments/assets/17555bde-f208-44ae-bf10-a3c1d3b6d08b" />


<img width="479" height="322" alt="image" src="https://github.com/user-attachments/assets/b26098d5-d571-402f-ba31-42ca519ba9b3" />


<img width="388" height="217" alt="image" src="https://github.com/user-attachments/assets/1a12b487-b05c-4ecd-b797-37270d5d1bac" />



## Step 4: Resizing Volumes

- **Go to Volumes and select a volume**
<img width="668" height="378" alt="image" src="https://github.com/user-attachments/assets/db33249f-a2bf-479e-a21c-92cff27d9bf7" />

- **Modify Volume**

<img width="682" height="274" alt="image" src="https://github.com/user-attachments/assets/a16b493a-5a0a-4d3a-8cd5-89becd2e1cf4" />

- **Volume Details**

<img width="600" height="430" alt="image" src="https://github.com/user-attachments/assets/8742c387-98e6-4acd-9747-69da56c162fe" />
<img width="212" height="88" alt="image" src="https://github.com/user-attachments/assets/a4608a21-9e14-4cdd-aebf-35e99177362a" />

<img width="457" height="316" alt="image" src="https://github.com/user-attachments/assets/2b5f3bdb-0494-4ce2-a785-dee7ad94c942" />
<img width="753" height="353" alt="image" src="https://github.com/user-attachments/assets/b6207200-ae21-43be-8029-710e863399a5" />

<img width="447" height="369" alt="image" src="https://github.com/user-attachments/assets/a46bb1ae-59e9-4c01-8cda-b259ab9a27c8" />


## Step 5: Creating a Snapshot

<img width="338" height="396" alt="image" src="https://github.com/user-attachments/assets/97d3a8ac-c621-4744-a8e7-de2102cd11f7" />

<img width="608" height="400" alt="image" src="https://github.com/user-attachments/assets/6eb299bd-0730-425a-9e3c-0c3cdd430714" />

<img width="507" height="364" alt="image" src="https://github.com/user-attachments/assets/3212881e-5968-4458-a4ff-bd6285b9e31d" />



### Create another EC2 Instance
<img width="523" height="312" alt="image" src="https://github.com/user-attachments/assets/17a30a34-b7f2-4a32-bf24-36ea19d3f343" />

### Launch Instnace
<img width="576" height="405" alt="image" src="https://github.com/user-attachments/assets/7a40fb91-190c-499b-bbba-5ae13e75e24a" />


<img width="683" height="275" alt="image" src="https://github.com/user-attachments/assets/b747e1c4-f19a-4c0a-ac2f-b6316607ec79" />


### Connect to that instance
<img width="592" height="372" alt="image" src="https://github.com/user-attachments/assets/0bf937f0-8f2e-4cc8-9d63-0fd9cbe49197" />


### Comparing the instances

<img width="764" height="502" alt="image" src="https://github.com/user-attachments/assets/080ed34a-08d4-41b2-83d1-9d28cb31f157" />


The First Instance has a disk volume extra attached to it via EBS
Volume.

<img width="299" height="426" alt="image" src="https://github.com/user-attachments/assets/d1557c7b-2fd4-4adb-ac05-7ae8be93fb9a" />



### Create a snapshot via EC2 > Volumes > Actions Button > Create snapshot

<img width="863" height="403" alt="image" src="https://github.com/user-attachments/assets/33bc65d2-9b5b-405a-9c52-c99345420be5" />

<img width="622" height="378" alt="image" src="https://github.com/user-attachments/assets/60312c7b-8956-4b9e-b549-13fe1a402ea3" />


### Successfull Snapshot

<img width="642" height="339" alt="image" src="https://github.com/user-attachments/assets/c9269f8b-c038-403e-85f1-4ef312456b8e" />


<img width="675" height="113" alt="image" src="https://github.com/user-attachments/assets/5dea0cd4-dcf5-4e12-81c6-6eea978c9ed2" />


<img width="477" height="249" alt="image" src="https://github.com/user-attachments/assets/fbf34e95-523f-4b76-ad75-fa62bf2e7a1f" />


<img width="522" height="110" alt="image" src="https://github.com/user-attachments/assets/83418b60-d2d6-441d-8bfa-98634953f1ee" />



<img width="469" height="333" alt="image" src="https://github.com/user-attachments/assets/0db6376c-78ed-47a9-b554-08bf50e0e88a" />


## Select Instance & Device Name & Then attach volume

<img width="638" height="367" alt="image" src="https://github.com/user-attachments/assets/af91ed99-e3a5-461b-8723-5a45a2da1eb6" />

<img width="1080" height="354" alt="1000253370" src="https://github.com/user-attachments/assets/6c99d962-759f-4cab-a159-bfd88ec755ce" />
<img width="1080" height="416" alt="1000253367" src="https://github.com/user-attachments/assets/66d285bf-f4bf-4e52-a61c-aeba2c39d03e" />

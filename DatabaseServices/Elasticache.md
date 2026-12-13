# Elasticache Handson

# **Amazon ElastiCache – Hands-on Notes (AWS DOP-C02)**

## **1. Engine Selection**

When creating an ElastiCache database, AWS provides three engine options:

- **Valkey:** Open-source alternative to Redis, recommended by AWS.
- **Redis OSS:** Open-source Redis engine.
- **Memcached:** Distributed in-memory caching engine.

For this hands-on, we use **Redis OSS**.

## **2. Deployment Options**

| Option             | Description                                                      |
| ------------------ | ---------------------------------------------------------------- |
| Serverless         | AWS manages scaling and infrastructure automatically.            |
| Node-based cluster | Manually configure nodes, replicas, shards and cluster settings. |

For learning and understanding configurations, choose **Node-based cluster**.

You can also:

- Restore from an existing backup.
- Use Easy Create with recommended configurations (Production or Dev/Test).
- Use Custom Create to configure everything manually.

## **3. Cluster Mode**

Cluster mode determines how Redis distributes data across shards.

| Cluster Mode Disabled | Cluster Mode Enabled                         |
| --------------------- | -------------------------------------------- |
| Single shard          | Multiple shards                              |
| One primary node      | Each shard has a primary node                |
| Up to 5 read replicas | Replicas can be configured per shard         |
| Simpler architecture  | Supports horizontal scaling through sharding |

**For this hands-on:** Cluster mode Disabled.

## **4. Cluster Configuration**

| Setting            | Selected Configuration     |
| ------------------ | -------------------------- |
| Cluster name       | DemoCluster                |
| Location           | AWS Cloud                  |
| On-premises option | AWS Outposts               |
| Multi-AZ           | Disabled (to reduce cost)  |
| Auto-failover      | Enabled                    |
| Engine version     | Select required version    |
| Port               | Redis default: 6379        |
| Parameter group    | Configure Redis parameters |
| Node type          | t2.micro                   |
| Number of replicas | 0 (to reduce cost)         |

**Important concepts:**

- **Multi-AZ:** Distributes nodes across Availability Zones for high availability.
- **Auto-failover:** Automatically promotes a replica if the primary node fails.
- **Read replicas:** Help distribute read traffic and provide failover capability.

Note: Auto-failover requires an eligible replica. Enabling it with zero replicas does not provide actual failover protection.

## **5. Subnet Group**

A subnet group specifies which subnets ElastiCache can use to deploy its cache nodes.

Configuration:

1. Create a subnet group.
2. Provide a name (e.g. `my-first-subnet-group`).
3. Select the VPC.
4. Select the required subnets.
5. Configure Availability Zone placement if required.

## **6. Security Configuration**

### **A. Encryption at Rest**

- Encrypts data stored on disk.
- Requires an encryption key (AWS KMS).

### **B. Encryption in Transit**

- Encrypts communication between application clients and Redis.
- When enabled, Redis authentication/access control becomes available.

### **C. Authentication Options**

| Option                    | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| Redis AUTH                | Uses an AUTH token/password to authenticate clients.               |
| User Group Access Control | Uses users and access control lists (ACLs) to control permissions. |

### **D. Security Groups**

Control network-level access to the ElastiCache cluster by specifying which applications or resources can connect.

**Remember:** Encryption protects data; authentication controls who can access it; security groups control network connectivity.

## **7. Backup, Maintenance & Monitoring**

| Configuration      | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| Backup             | Create backups for recovery.                     |
| Maintenance Window | Schedule maintenance and minor version upgrades. |
| Slow Logs          | Monitor slow Redis commands.                     |
| Engine Logs        | Capture Redis engine events.                     |
| CloudWatch Logs    | Centralize and monitor logs.                     |
| Tags               | Organize resources and track costs.              |

## **8. Connecting to ElastiCache**

After creating the Redis cluster, AWS provides endpoints.

| Endpoint         | Purpose                                              |
| ---------------- | ---------------------------------------------------- |
| Primary Endpoint | Used for read/write operations on the primary node.  |
| Reader Endpoint  | Distributes read requests across available replicas. |

Applications use these endpoints to connect to Redis.

**Important:** ElastiCache is generally accessed from applications running inside an appropriately connected network, such as the same VPC. Creating the cluster alone does not automatically connect it to your application.

## **9. Monitoring & Management**

From the ElastiCache console, you can view:

- Cluster details and configuration.
- Individual nodes.
- Metrics.
- Logs.
- Network and security settings.
- Endpoints.

The management experience is similar to Amazon RDS.

## **10. Hands-on Cleanup**

To avoid unnecessary AWS charges:

1. Select the Redis cluster.
2. Choose Actions → Delete.
3. Select whether to create a final backup (No for this demo).
4. Confirm the cluster name.
5. Delete the cluster.

## **Quick AWS DOP-C02 Revision**

| Concept               | Remember                                                     |
| --------------------- | ------------------------------------------------------------ |
| Valkey                | Open-source Redis alternative; AWS-recommended engine option |
| Serverless            | AWS-managed scaling                                          |
| Node-based            | Manual node and cluster configuration                        |
| Cluster mode Disabled | Single shard                                                 |
| Cluster mode Enabled  | Multiple shards                                              |
| Multi-AZ              | High availability across AZs                                 |
| Auto-failover         | Promotes replica when primary fails                          |
| Subnet Group          | Defines eligible subnets                                     |
| Encryption at Rest    | Protects stored data                                         |
| Encryption in Transit | Protects network communication                               |
| Redis AUTH            | Password/token authentication                                |
| User Groups           | ACL-based access control                                     |
| Security Groups       | Network-level access                                         |
| Primary Endpoint      | Read/write access                                            |
| Reader Endpoint       | Read traffic distribution                                    |
| Slow Logs             | Identify slow Redis commands                                 |

Key takeaway

ElastiCache cluster creation is similar to RDS, but instead of configuring relational database instances, you configure cache engines, shards, primary nodes, replicas, caching security and endpoints.


# Screenshots
<img width="1094" height="497" alt="image" src="https://github.com/user-attachments/assets/df85f305-4cff-410c-abea-19db3453ffce" />

<img width="489" height="197" alt="image" src="https://github.com/user-attachments/assets/5f0d13e0-a55d-4031-8fcd-2c3d56dd4d82" />

<img width="364" height="182" alt="image" src="https://github.com/user-attachments/assets/9efd6512-ab11-4ef3-ad49-e9bbdcba4e91" />

<img width="383" height="161" alt="image" src="https://github.com/user-attachments/assets/8a4d3837-2519-4955-a184-057dca9fd9bf" />

<img width="410" height="230" alt="image" src="https://github.com/user-attachments/assets/902f9aea-08ad-4fee-8242-8dc24f5316a3" />

<img width="378" height="198" alt="image" src="https://github.com/user-attachments/assets/b6207037-55e4-468c-84ae-3bb58a7267e0" />

<img width="349" height="174" alt="image" src="https://github.com/user-attachments/assets/a9a4696c-6b15-43f3-bbdb-80fb7c9a8252" />

<img width="326" height="184" alt="image" src="https://github.com/user-attachments/assets/8b2efb10-a8f4-47aa-9334-0c77ec4daad6" />

<img width="351" height="154" alt="image" src="https://github.com/user-attachments/assets/bdfa4362-dabb-4540-bfe3-cbc765a0ec68" />

<img width="372" height="312" alt="image" src="https://github.com/user-attachments/assets/17b4d4e4-a7b6-4735-9217-53bb2a3ced52" />

<img width="397" height="234" alt="image" src="https://github.com/user-attachments/assets/71f18aa7-63d3-4dd1-ad24-008d3e72187e" />

<img width="470" height="256" alt="image" src="https://github.com/user-attachments/assets/6fbf5ae6-6d93-4e1e-925e-e41dcf863320" />

<img width="469" height="271" alt="image" src="https://github.com/user-attachments/assets/fb670ff9-9d41-4886-90be-3767dd165800" />

<img width="422" height="235" alt="image" src="https://github.com/user-attachments/assets/9dbb17b2-9567-4e71-b990-c65090283fb7" />

<img width="470" height="240" alt="image" src="https://github.com/user-attachments/assets/b8470371-8b54-480d-be4e-41271b7e0d9f" />



-------

# Redis Cluster Nodes

# **Amazon ElastiCache – Redis Replication & Cluster Modes (AWS DOP-C02)**

Redis in Amazon ElastiCache supports **two cluster modes**:

1. Cluster Mode Disabled
2. Cluster Mode Enabled

The main difference is how data is distributed across shards and how the cluster scales.

## **1. Cluster Mode Disabled**

[Caching | Implementing Scalability and Elasticity | Pearson IT Certification](https://images.openai.com/static-rsc-4/Tqyg1UFp2gcTliinc41jBOvlVl_2dznM3sIs5fM5WbCVjveNHdtZmRM5v2HmiX6gkmg4loK01-cdliedAfom518cuPRJ_VL6lu9UaZTlpFWjJxxv4y6H7LBSkmDMyreY1afUGkENWYSjksd78672LamY9Ekbg2RTTrnaqsZ193A?purpose=inline)

[pearsonitcertification.com](https://www.pearsonitcertification.com/articles/article.aspx?p=3145771\&seqNum=2\&utm_source=chatgpt.com)

- Uses **one shard** containing the entire dataset.
- Has one Primary node and 0–5 Read Replicas.
- All nodes contain the same data through replication.
- Replication from primary to replicas is asynchronous.
- Primary handles both read and write operations.
- Replicas are read-only.
- Replicas provide read scalability and help with failover.
- Supports Multi-AZ automatic failover when configured with replicas.

### **Scaling**

Two types of scaling are available:

**A. Horizontal Scaling (Scale Out)**

- Add or remove read replicas.
- Maximum: 5 read replicas.
- Increases read capacity.
- Does not increase write capacity because there is still only one primary.

**B. Vertical Scaling (Scale Up)**

- Change the node type to a larger or smaller instance.
- AWS creates a new node group.
- Data is replicated to the new node group.
- DNS endpoints are updated to point to the new nodes.

**Remember:** Cluster Mode Disabled = One shard, one primary, up to five replicas, limited write scalability.

## **2. Cluster Mode Enabled**

[AWS ElastiCache Deep Dive | Joud W. Awad | Medium](https://images.openai.com/static-rsc-4/OBH6gZpY-gIyDwpbWihkJlAfaFE0o50a81gt49BXBV0jGAAcJ-0y_PRuhUB2B0dUpR5WJiXsfdbO1uW9pyvy5ZQOeRl4aTCGRs3lodq1FE7PNuYGDc6djxJ4qPnkOLghN2gcDZvJhfLG8ITOdoMIXmdpBtt4GM4-YcEB4WZDZnk?purpose=inline)

[medium.com](https://medium.com/%40joudwawad/aws-elasticache-deep-dive-8012d0220475?utm_source=chatgpt.com)

- Data is **partitioned (sharded)** across multiple shards.
- Each shard has one Primary node and optionally up to 5 Read Replicas.
- Each shard stores only a portion of the total dataset.
- Replicas contain copies of their respective shard's data.
- Primary handles read and write operations.
- Replicas handle read operations and support failover.
- Supports Multi-AZ and automatic failover.

### **Example**

Suppose you have 3 shards:

| Shard   | Data stored  |
| ------- | ------------ |
| Shard 1 | Products A–C |
| Shard 2 | Products D–F |
| Shard 3 | Products G–I |

Each shard independently has its own primary and replicas.

[Designing a Distributed Rate Limiter](https://images.openai.com/static-rsc-4/B2LqUItELgb0C0SQYAm-fSPr6TEXSFTGdHVUe6noRrmvucz___Kmx03I1Wa-TKBzFvDtbr67JjNBKA31DwE1g4adoVWUEa-3S042H788SvpD1p_f_bjFw8HH83HIgnUp25WijQ0Qa1V8aDyYY7r4E8iJMZEnkTl9VSapcLCK9Vs?purpose=inline)

[blog.algomaster.io](https://blog.algomaster.io/p/designing-a-distributed-rate-limiter?utm_source=chatgpt.com)

### **Node capacity**

The lecture describes a maximum of 500 nodes per cluster.

| Replicas per shard | Maximum shards | Total nodes |
| ------------------ | -------------- | ----------- |
| 0                  | 500            | 500         |
| 1                  | 250            | 500         |
| 5                  | 83             | 498         |

**Formula:**

\\[ \text{Total Nodes} = \text{Shards} \times (1+\text{Replicas}) \\]

### **Why use Cluster Mode Enabled?**

- Distributes data across multiple shards.
- Scales write capacity by distributing writes across multiple primary nodes.
- Scales read capacity through replicas.
- Supports larger datasets.
- Provides horizontal scaling.

**Remember:** Cluster Mode Enabled = Multiple shards, partitioned data, better read and write scalability.

## **3. Auto Scaling in Redis**

Cluster Mode Enabled only

Redis supports Auto Scaling to automatically increase or decrease:

- Number of shards.
- Number of replicas per shard.

### **Supported scaling policies**

1. **Target Tracking Scaling:** Maintains a target metric value.
2. **Scheduled Scaling:** Changes capacity according to a predefined schedule.

### **Example: Target Tracking**

Suppose we want CPU utilization to remain around 60%.

[Clústeres de escalado automático de Valkey y Redis OSS - Amazon ElastiCache](https://images.openai.com/static-rsc-4/R3pW8mPA6mQxjjEmYlyOyblZf79p3tvrU1qRdGCmbFc6kJbWWObZg_Xr41jPQzGUaMSrCqBhxvGXIN4sUe2HZNiCKFZ1i1GtoVzXrAY4F0K-hnR5qbXJuiXWO3K1jfxW2uKgUQjzaEwASATJmfrL1sNy6Lew_cTXk1TKu5ghBEs?purpose=inline)

[docs.aws.amazon.com](https://docs.aws.amazon.com/es_es/AmazonElastiCache/latest/dg/AutoScaling.html?utm_source=chatgpt.com)

1. CloudWatch monitors CPU utilization.
2. CPU utilization increases beyond the scaling target.
3. Scaling policy triggers.
4. AWS adds shards.
5. Application distributes data and requests across the expanded cluster.

**Important:** Your application must use a compatible Redis Cluster client to handle the additional shards.

## **4. ElastiCache Endpoints**

Different deployment configurations provide different endpoints.

| Deployment            | Endpoint               | Purpose                                               |
| --------------------- | ---------------------- | ----------------------------------------------------- |
| Standalone node       | Node Endpoint          | Read and Write                                        |
| Cluster Mode Disabled | Primary Endpoint       | Read and Write                                        |
| Cluster Mode Disabled | Reader Endpoint        | Read across replicas                                  |
| Cluster Mode Disabled | Node Endpoint          | Access individual nodes (read replicas are read-only) |
| Cluster Mode Enabled  | Configuration Endpoint | Cluster-compatible Read and Write                     |
| Cluster Mode Enabled  | Node Endpoint          | Access individual nodes for reads                     |

### **Important endpoints explained**

**A. Primary Endpoint**

- Used for all write operations.
- Points to the primary node.
- Available in Cluster Mode Disabled.

**B. Reader Endpoint**

- Distributes read requests across available read replicas.
- Helps scale read traffic.
- Does not guarantee perfectly even distribution.

**C. Configuration Endpoint**

- Used in Cluster Mode Enabled.
- Provides a single connection entry point to the entire cluster.
- The Redis Cluster-compatible client handles routing requests to the appropriate shards.
- Supports both read and write operations.

**D. Node Endpoint**

- Allows direct access to an individual node.
- Useful when you want to target a specific node.

[AWS Elasticache service update를 하면 일어나는 일](https://images.openai.com/static-rsc-4/A-Nx29xYqHmmzZLP8s50PcGGVSC4yVTMWQYz9PNNfPaIr1Sexmq7nxReWjaF8FE3omjn4qjix_MpD6lnPQwK-Xm3L9evIWjzzN3Uk9Q3sJEFNc_5X4AqHqnWwbfpg2ojwd8hppB4uu2lWdLC9Z6jjeHzk09CbcINTtHDTdq6ETs?purpose=inline)

[aimb.tistory.com](https://aimb.tistory.com/311?utm_source=chatgpt.com)

## **5. Cluster Mode Disabled vs Enabled**

| Feature            | Disabled                    | Enabled                    |
| ------------------ | --------------------------- | -------------------------- |
| Shards             | 1                           | Multiple                   |
| Data distribution  | Entire dataset in one shard | Partitioned across shards  |
| Primary per shard  | 1                           | 1                          |
| Replicas per shard | 0–5                         | 0–5                        |
| Replication        | Asynchronous                | Asynchronous               |
| Read scaling       | Add replicas                | Add replicas               |
| Write scaling      | Limited to one primary      | Multiple primaries         |
| Multi-AZ           | Supported                   | Supported                  |
| Auto Scaling       | No shard auto scaling       | Shard/replica auto scaling |
| Main endpoint      | Primary / Reader            | Configuration              |

## **6. AWS DOP-C02 Exam Quick Revision**

| Exam scenario                                   | Answer                                   |
| ----------------------------------------------- | ---------------------------------------- |
| One shard with one primary and up to 5 replicas | Cluster Mode Disabled                    |
| Data partitioned across multiple shards         | Cluster Mode Enabled                     |
| Scale read operations                           | Add read replicas                        |
| Scale write operations                          | Add shards (Cluster Mode Enabled)        |
| Increase node capacity                          | Vertical Scaling                         |
| Add more replicas                               | Horizontal Scaling                       |
| Automatic failover                              | Multi-AZ with replicas and auto-failover |
| Automatically scale number of shards            | Cluster Mode Enabled                     |
| Maintain target CPU utilization                 | Target Tracking                          |
| Scale at predefined times                       | Scheduled Scaling                        |
| Write operations in Disabled mode               | Primary Endpoint                         |
| Read operations across replicas                 | Reader Endpoint                          |
| Read/write access across enabled cluster        | Configuration Endpoint                   |
| Directly access individual node                 | Node Endpoint                            |

**The most important distinction to remember**

# **Cluster Mode Disabled**

One shard → One primary → Up to 5 replicas → Read scaling, but not distributed write scaling.

# **Cluster Mode Enabled**

Multiple shards → Multiple primaries → Replicas per shard → Read and write scaling.

**Endpoint trick:**

- Disabled → Primary + Reader endpoints.
- Enabled → Configuration endpoint.

*Note: These are the limits and configurations described in the lecture. AWS service limits and available features can vary by engine version and deployment type.*

<img width="504" height="295" alt="image" src="https://github.com/user-attachments/assets/85f0a29f-5f74-47c5-a139-46ed21788b84" />


<img width="506" height="269" alt="image" src="https://github.com/user-attachments/assets/85a0beff-ca2e-43f9-ba8c-04c527f97211" />


<img width="479" height="259" alt="image" src="https://github.com/user-attachments/assets/c12af8ee-00ae-42f6-a321-247e7643091d" />


<img width="526" height="221" alt="image" src="https://github.com/user-attachments/assets/6c35dce2-bb18-43d1-8fc0-8c23c38e58e1" />


<img width="520" height="307" alt="image" src="https://github.com/user-attachments/assets/1de86e78-3cb9-4cb2-9f68-db2ddfb255af" />

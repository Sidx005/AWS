
# **Amazon RDS – Read Replicas vs Multi-AZ**

> AWS Certified Developer Associate / Solutions Architect – Exam Notes

## **1. RDS Read Replicas**

**RDS Read Replicas** are used to **scale read operations** on an RDS database.

Imagine your application has an RDS database that handles both read and write requests.

As the application grows, the database might receive too many read requests, affecting its performance.

Instead of putting all the read traffic on the primary database, you can create Read Replicas.

### **How Read Replicas Work**

[AWS RDS Read Replica Architecture](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/read-replica.png)

1. Your application performs READ and WRITE operations on the primary RDS database.
2. You create additional Read Replicas.
3. The primary database asynchronously replicates data to the Read Replicas.
4. Applications can send read requests to the replicas instead of the primary database.

### **Key Features**

- You can create up to **15 Read Replicas** (as covered in the lecture; limits can vary by engine).
- Read Replicas can be located:
  - Within the same Availability Zone.
  - Across different Availability Zones.
  - Across different AWS Regions.
- Replication happens asynchronously.
- Replicas are eventually consistent.
- Read Replicas can be promoted to become standalone databases.

### **Asynchronous Replication**

Asynchronous replication means the primary database does not need to wait for the replica to receive every change before completing a write.

**Example:**

1. Application inserts a new customer into the primary database.
2. The primary database accepts the write.
3. The change is replicated to the Read Replica.
4. Before replication completes, another application reads from the replica.
5. It might receive old data because the latest change has not arrived yet.

This is called **eventual consistency**.

### **Promoting a Read Replica**

A Read Replica can be promoted to become an independent database.

After promotion:

- It becomes a standalone database.
- It can accept read and write operations.
- It is no longer part of the original replication mechanism.

### **Important Application Configuration**

Your application must update its database connection configuration to use the Read Replicas.

```
Production Application
        |
        v
   Primary RDS
   (Read + Write)
        |
        | Asynchronous Replication
        |
   +----+----+
   |         |
   v         v
Replica 1  Replica 2
(Read)     (Read)
   ^         ^
   |         |
Reporting  Analytics
Application Application
```

**Important:** Read Replicas are intended for read operations.

They support SELECT statements, not INSERT, UPDATE or DELETE operations through their read-only endpoint.

## **2. Real-World Use Case of Read Replicas**

Imagine your production application is already running on an RDS database.

A new analytics team wants to run reporting queries on the production data.

If you connect the reporting application directly to the production database, it might overload the database and slow down the production application.

### **Solution: Create a Read Replica**

[AWS RDS Read Replica for Production and Reporting Workloads](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/read-replica.png)

1. Production application continues using the primary RDS database.
2. Create a Read Replica.
3. Primary database asynchronously replicates its data to the replica.
4. Reporting and analytics applications connect to the Read Replica.
5. Production application remains unaffected by the additional reporting read workload.

**Exam takeaway:**

If the requirement is to separate reporting or analytics read traffic from production database traffic, choose **RDS Read Replicas**.

## **3. Networking Costs for Read Replicas**

AWS generally charges for data transfer between Availability Zones.

However, there is an important exception for RDS Read Replicas.

### **Same Region, Different AZ**

Example:

```
Primary RDS
us-east-1a
     |
     | Asynchronous Replication
     | No inter-AZ data transfer charge
     |
Read Replica
us-east-1b
```

If your primary database and Read Replica are in different Availability Zones but within the same AWS Region:

\- Replication traffic is free of inter-AZ data transfer charges.

### **Cross-Region Read Replica**

Example:

```
Primary RDS
us-east-1
     |
     | Cross-Region Replication
     | Data Transfer Charges Apply
     |
Read Replica
eu-west-1
```

If your Read Replica is in another AWS Region:

- Replication involves cross-region data transfer.
- Network data transfer charges apply.

| Configuration             | Replication Data Transfer Cost |
| ------------------------- | ------------------------------ |
| Same AZ, same Region      | No inter-AZ charge             |
| Different AZ, same Region | Free                           |
| Different Region          | Charges apply                  |

**Exam takeaway:** Same-region RDS Read Replica replication does not incur inter-AZ data transfer charges. Cross-region replication does incur data transfer charges.

## **4. RDS Multi-AZ Deployment**

Unlike Read Replicas, **RDS Multi-AZ is primarily used for High Availability and Disaster Recovery, not read scaling.**

The idea is to maintain a standby database in another Availability Zone.

### **How Multi-AZ Works**

[AWS RDS Multi-AZ Synchronous Replication Architecture](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/con-multi-AZ.png)

1. Your application connects to the primary RDS database.
2. A standby database is maintained in another Availability Zone.
3. Changes are synchronously replicated from the primary database to the standby.
4. If the primary database experiences a failure, AWS automatically performs a failover.
5. The standby database becomes the new primary database.

### **Synchronous Replication**

Synchronous replication means that database changes are synchronously replicated to the standby.

The primary database coordinates the transaction with the standby before confirming successful completion.

This helps maintain data consistency between the primary and standby.

### **Automatic Failover**

The application connects to the database using a single DNS endpoint.

```
Application
     |
     v
RDS DNS Endpoint
     |
     v
Primary Database
(AZ A)
     |
     | Synchronous Replication
     |
Standby Database
(AZ B)
```

Suppose the primary database experiences:

- Availability Zone failure.
- Network failure.
- Database instance failure.
- Storage failure.

AWS automatically initiates failover to the standby database.

The standby is promoted to become the new primary.

The application continues using the same database DNS endpoint. It does not need to manually change its connection string.

### **Important Features**

- Primarily designed for High Availability and Disaster Recovery.
- Uses synchronous replication.
- Maintains a standby database in another Availability Zone.
- Automatic failover.
- Uses one DNS endpoint.
- No manual intervention is required to initiate the failover.
- Standby database is not used for read or write traffic.

**Exam important:** Multi-AZ standby is not used for read scaling. It exists for failover and availability.

## **5. Can Read Replicas Also Be Multi-AZ?**

Yes!

This is an important exam concept.

You can configure a Read Replica with Multi-AZ deployment.

This means:

- Read Replica provides read scaling.
- Multi-AZ provides high availability for that replica.

### **Architecture**

[AWS RDS Read Replica with Multi-AZ Standby Architecture](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/read-and-standby-replica.png)

Here:

- The primary database accepts read and write operations.
- The Read Replica receives changes asynchronously and handles read requests.
- The standby receives changes synchronously and is reserved for failover.
- The standby does not serve read traffic.

**Exam takeaway:** Read Replicas and Multi-AZ are not mutually exclusive. You can use both together.

## **6. Converting Single-AZ RDS to Multi-AZ**

A common AWS exam question asks:

How can you convert an existing Single-AZ RDS database into a Multi-AZ deployment without downtime?

### **Answer: Modify the RDS Database and Enable Multi-AZ.**

According to the lecture, this is a zero-downtime operation.

You do not need to stop the database or manually create the standby.

### **What Happens Behind the Scenes?**

[AWS RDS Single-AZ to Multi-AZ Conversion Architecture](https://docs.aws.amazon.com/images/AmazonRDS/latest/UserGuide/images/con-multi-AZ.png)

The process:

1. AWS automatically takes a snapshot of the primary database.
2. The snapshot is restored into a new standby database in another Availability Zone.
3. Synchronization is established between the primary and standby.
4. The standby catches up with the primary database.
5. Multi-AZ deployment is established.

The entire process happens without requiring you to manually stop the database.

**Exam takeaway:** To convert Single-AZ RDS into Multi-AZ, simply modify the database configuration and enable Multi-AZ.

## **7. RDS Read Replicas vs Multi-AZ – Most Important Exam Comparison**

| Feature                | Read Replicas                      | Multi-AZ                                          |
| ---------------------- | ---------------------------------- | ------------------------------------------------- |
| Primary purpose        | Read scaling                       | High availability                                 |
| Replication            | Asynchronous                       | Synchronous                                       |
| Consistency            | Eventually consistent              | Synchronous replication                           |
| Read operations        | Yes                                | Standby cannot serve reads                        |
| Write operations       | No, read-only                      | Standby cannot accept writes                      |
| Failover               | Not the primary purpose            | Automatic failover                                |
| Number of databases    | Primary + replicas                 | Primary + standby                                 |
| Cross-region support   | Yes                                | Standard Multi-AZ is within a Region              |
| Can promote replica?   | Yes                                | Standby is automatically promoted during failover |
| Application connection | Can use separate replica endpoints | Single DNS endpoint                               |
| Main use case          | Reporting and analytics            | Disaster recovery and availability                |

## **8. Exam Scenario-Based Revision**

| Exam Scenario                                          | Correct Choice                 |
| ------------------------------------------------------ | ------------------------------ |
| Application has too many read requests                 | Read Replicas                  |
| Need to scale SELECT queries                           | Read Replicas                  |
| Reporting workload affecting production database       | Read Replicas                  |
| Need asynchronous replication                          | Read Replicas                  |
| Need cross-region database replicas                    | Cross-Region Read Replicas     |
| Need automatic database failover                       | Multi-AZ                       |
| Need high availability                                 | Multi-AZ                       |
| Need synchronous replication                           | Multi-AZ                       |
| Need standby database in another AZ                    | Multi-AZ                       |
| Need to avoid changing application DNS during failover | Multi-AZ                       |
| Need both read scaling and high availability           | Read Replicas + Multi-AZ       |
| Convert Single-AZ to Multi-AZ without downtime         | Modify RDS and enable Multi-AZ |

## **9. Quick Memory Trick**

### **Read Replicas = READ SCALING**

- Asynchronous replication.
- Eventual consistency.
- Reporting and analytics.
- Multiple read endpoints.

### **Multi-AZ = HIGH AVAILABILITY**

- Synchronous replication.
- Automatic failover.
- Standby database.
- Single DNS endpoint.

**The one thing to remember for the AWS exam:**

- If the question talks about **scaling reads**, think Read Replicas.
- If the question talks about **automatic failover or high availability**, think Multi-AZ.
- If the question requires **both**, use Read Replicas with Multi-AZ.

## **10. Official AWS References**

- [Working with RDS Read Replicas – AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html?utm_source=chatgpt.com)
- [RDS Multi-AZ Deployments – AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html?utm_source=chatgpt.com)
- [Converting Single-AZ to Multi-AZ – AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Migrating.html?utm_source=chatgpt.com)

GitHub tip: The images use direct AWS documentation image URLs, so GitHub can render them through standard Markdown image syntax. The images are hosted by AWS, not stored inside your repository. For permanent offline availability, download the images into your repository and replace the URLs with relative paths such as `![Read Replica](images/rds-read-replica.png)`.

**One technical update:** AWS now also offers Multi-AZ DB cluster deployments with readable standby instances. These are different from the traditional Multi-AZ DB instance deployment covered in these lecture notes. For this exam topic, keep the traditional single-standby distinction clear.

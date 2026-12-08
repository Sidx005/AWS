## Dynamo DB Streams
<img width="690" height="393" alt="image" src="https://github.com/user-attachments/assets/57cbe5c7-3913-4d5d-8d5a-25369b29a5c2" />

## Dynamo DB Global Tables
<img width="654" height="358" alt="image" src="https://github.com/user-attachments/assets/25ea3f6d-b7ee-49cc-8585-2b639f3a52e3" />

## TTL
<img width="701" height="326" alt="image" src="https://github.com/user-attachments/assets/57a51d79-0206-4cd0-b58d-a3222d83b5b4" />

<img width="680" height="374" alt="image" src="https://github.com/user-attachments/assets/9b25548b-1e48-4d20-89d5-de9a7cbfb969" />


## Integration with Amazon S3

<img width="665" height="340" alt="image" src="https://github.com/user-attachments/assets/7c9c82f3-6f89-45a2-8777-4f9fd89658a2" />


Sure! I'll keep all your AWS notes directly in the chat in **Markdown format**, with headings, tables, code blocks, exam tips and practice questions. No downloadable files.

# **Amazon DynamoDB – Advanced Features**

## **1. DynamoDB Accelerator (DAX)**

**DynamoDB Accelerator (DAX)** is a fully managed, highly available, in-memory caching service specifically designed for DynamoDB.

### **Why do we need DAX?**

Imagine an application receiving millions of read requests from a DynamoDB table.

Even though DynamoDB is fast, repeated reads can create heavy read traffic.

DAX solves this problem by caching frequently accessed data in memory.

### **How DAX works**

1. Application sends a read request to the DAX cluster.
2. DAX checks whether the requested data exists in its cache.
3. If the data is available (**Cache Hit**), DAX returns it directly.
4. If the data is unavailable (**Cache Miss**), DAX retrieves it from DynamoDB and caches it.
5. Subsequent requests can be served from the cache.

### **Key Features**

- Fully managed and highly available.
- In-memory caching for DynamoDB.
- Provides **microsecond latency** for cached data.
- Compatible with existing DynamoDB APIs through the DAX client.
- Requires minimal application code changes.
- Default cache TTL is **5 minutes**, but it can be changed.

### **DAX vs ElastiCache**

| Feature             | DynamoDB DAX                          | Amazon ElastiCache                                   |
| ------------------- | ------------------------------------- | ---------------------------------------------------- |
| Purpose             | Caching DynamoDB data                 | General-purpose caching                              |
| Integration         | Specifically designed for DynamoDB    | Works with multiple applications and data sources    |
| Latency             | Microseconds for cached data          | Microseconds for in-memory operations                |
| Use case            | Individual objects, queries and scans | Aggregation results and application-specific caching |
| Application changes | Minimal with DAX client               | Requires cache integration                           |

**Remember:**

- DynamoDB read congestion → DAX.
- Caching aggregation results → ElastiCache.
- DAX and ElastiCache are complementary, not direct replacements.

## **2. DynamoDB Streams**

**DynamoDB Streams** captures changes made to items in a DynamoDB table.

It maintains a time-ordered sequence of item-level modifications.

These modifications include:

- **INSERT** – New item created.
- **MODIFY** – Existing item updated.
- **REMOVE** – Item deleted.

### **Why do we need DynamoDB Streams?**

Suppose you have an application with a Users table.

Whenever a new user registers, you might want to:

- Send a welcome email.
- Update another DynamoDB table.
- Generate real-time usage analytics.
- Trigger a Lambda function.
- Implement cross-region replication.

Instead of continuously checking the table for changes, DynamoDB Streams allows you to react to changes as they happen.

### **Architecture**

[DynamoDB Streams Use Cases and Design Patterns | AWS Database Blog](https://images.openai.com/static-rsc-4/atZEyFTlCAeLDBtSYpM9XjNWa57OtGOv0yINqoUbFKzftBDsFKd9fQsMjBb7G3kOIQmYrJ1AH0RwA3px14oVX70ky8WcGwTH39GTsjGS_6z_E9kRD7saMi3pkVUI3auNooGuslVgthwaZSdIJ6If6NzETJrMzocwtBcKR0aIw44?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/database/dynamodb-streams-use-cases-and-design-patterns/?utm_source=chatgpt.com)

The architecture works as follows:

1. Application performs CREATE, UPDATE or DELETE operations on DynamoDB.
2. Changes are captured by DynamoDB Streams or sent to Kinesis Data Streams.
3. A processing layer consumes these changes.
4. Processed data can be sent to different AWS services.

| Destination       | Purpose                               |
| ----------------- | ------------------------------------- |
| AWS Lambda        | Execute functions when records change |
| Amazon SNS        | Send notifications                    |
| DynamoDB          | Update another table                  |
| Amazon S3         | Archive data                          |
| Amazon Redshift   | Analytics                             |
| Amazon OpenSearch | Indexing and searching                |

### **Two Ways to Process DynamoDB Changes**

#### **A. DynamoDB Streams**

Key features:

- **24-hour retention** of stream records.
- Limited number of concurrent consumers.
- Commonly integrated with Lambda triggers.
- Can be consumed using the DynamoDB Streams API.
- Can also be consumed by applications using the **DynamoDB Streams Kinesis Adapter (KCL Adapter)**.

#### **B. Kinesis Data Streams**

Instead of using DynamoDB Streams directly, you can send DynamoDB changes to Kinesis Data Streams.

Key features:

- Supports up to **1 year of retention**.
- Supports a higher number of consumers.
- Provides more flexibility for stream processing.
- Integrates with multiple AWS services.

Examples of consumers:

- AWS Lambda
- Kinesis Data Analytics
- Kinesis Data Firehose
- AWS Glue Streaming ETL
- EC2 applications

### **DynamoDB Streams vs Kinesis Data Streams**

| Feature                | DynamoDB Streams                 | Kinesis Data Streams                |
| ---------------------- | -------------------------------- | ----------------------------------- |
| Retention              | 24 hours                         | Up to 365 days                      |
| Consumers              | Limited                          | More consumers supported            |
| Main purpose           | Capture DynamoDB changes         | General-purpose real-time streaming |
| Lambda integration     | Yes                              | Yes                                 |
| Processing flexibility | More limited                     | More flexible                       |
| KCL Adapter            | DynamoDB Streams Kinesis Adapter | KCL directly                        |

**Exam scenarios:**

- Need to trigger Lambda whenever a DynamoDB item changes → DynamoDB Streams.
- Need to retain streaming records for longer than 24 hours → Kinesis Data Streams.
- Need multiple consumers and complex stream processing → Kinesis Data Streams.
- Need to send DynamoDB changes to SNS or another DynamoDB table → DynamoDB Streams with a processing layer.

## **3. DynamoDB Global Tables**

**DynamoDB Global Tables** allow you to replicate a DynamoDB table across multiple AWS Regions.

### **Why do we need Global Tables?**

Imagine your application is deployed globally.

- Users in the USA access your application.
- Users in Singapore access your application.
- Your DynamoDB table is located only in the USA.

Users in Singapore might experience higher latency because their requests must travel to another region.

Global Tables solve this problem by maintaining replicas of the table in multiple regions.

[Common financial services use cases for Amazon DynamoDB | AWS Database Blog](https://images.openai.com/static-rsc-4/OwzUrzhpt0hOqWztBqV-JPgLyGgr94udPXr61YTTuV3r3aRYOODOQxfcHXv9tC4Z2lv2xbjJDLNhB5BY_85ogSIeZ-DZvZvyhSStuEvU-q9_kmQsyZ9nM0PHyFFj8zsmcH8AUcJZtg5a_dk6RBHNSJGIj8jPjbFGzrreXSl-z3c?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/database/common-financial-services-use-cases-for-amazon-dynamodb/?utm_source=chatgpt.com)

### **Key Features**

**1. Multi-Region Replication**

A DynamoDB table can have replicas in multiple AWS Regions.

Example:

- US East – `us-east-1`
- Asia Pacific Singapore – `ap-southeast-1`

**2. Active-Active Replication**

Applications can READ and WRITE to the table in any replica region.

For example:

- A user in the USA writes data to the US table.
- A user in Singapore writes data to the Singapore table.
- Changes are replicated between the regions.

**3. Low Latency**

Users can access a nearby regional replica instead of communicating with a distant region.

**4. High Availability and Disaster Recovery**

If one region becomes unavailable, applications can use another available regional replica, provided the application is configured to fail over.

### **Prerequisite**

Exam important

You must enable **DynamoDB Streams** as a prerequisite for Global Tables.

DynamoDB Streams provides the change information required for cross-region replication.

### **Exam Takeaway**

| Requirement                        | Solution      |
| ---------------------------------- | ------------- |
| Multi-region database              | Global Tables |
| Active-Active replication          | Global Tables |
| Read and write in multiple regions | Global Tables |
| Low latency for global users       | Global Tables |
| Cross-region replication           | Global Tables |

## **4. DynamoDB Time To Live (TTL)**

TTL stands for **Time To Live**.

It automatically expires and eventually deletes items from a DynamoDB table after a specified expiration timestamp.

### **Why do we need TTL?**

Imagine an application storing user sessions.

Whenever a user logs in, the application creates a session record.

You only want that session to remain valid for two hours.

Instead of manually deleting expired sessions, DynamoDB TTL can automatically handle their removal.

[DynamoDB TTL - Scaler Topics](https://images.openai.com/static-rsc-4/QRwDcci8y0pveng9UHO5gEPixccbiDDqQ8h0bZ9axHmJ8HRoRrdsCUBRdNUso7I20_egVpZrVsDR0Hm1QYdFt1CkbErkYUQ2Tlw3aRe4H_iy8ltTIsVQk9LhKzKNTwevSAjrdmbom5ZZeg7qvZq_o5B_6iMikCDE3nOVDW8SJhY?purpose=inline)

[scaler.com](https://www.scaler.com/topics/aws/dynamodb-ttl/?utm_source=chatgpt.com)

### **How TTL Works**

1. Create a TTL attribute in your DynamoDB table.
2. Store an expiration timestamp in that attribute.
3. DynamoDB compares the timestamp against the current time.
4. When the expiration time passes, DynamoDB identifies the item for deletion.
5. The expired item is eventually deleted automatically.

**Important:** TTL deletion is asynchronous. An expired item is not guaranteed to disappear immediately when its expiration timestamp is reached.

### **Example**

Consider a `SessionData` table:

| User_ID | Session_ID | ExpTime (TTL) |
| ------- | ---------- | ------------- |
| U101    | S101       | 1796800000    |
| U102    | S102       | 1796803600    |
| U103    | S103       | 1796807200    |

The `ExpTime` attribute stores the expiration time as a Unix Epoch timestamp in **seconds**.

Once the timestamp expires, DynamoDB eventually deletes the corresponding item.

### **Common Use Cases**

- Web session management.
- Temporary authentication tokens.
- Temporary application data.
- Removing outdated records.
- Automatically deleting data after a retention period.

**Exam takeaway:** If a question asks for automatic deletion of DynamoDB items after a specified time, choose TTL.

## **5. DynamoDB Backups and Disaster Recovery**

DynamoDB provides multiple backup options.

Two important backup mechanisms are:

1. Point-in-Time Recovery (PITR).
2. On-Demand Backups.

### **A. Point-in-Time Recovery (PITR)**

PITR provides continuous backups of your DynamoDB table.

It allows you to restore the table to a specific point in time within the backup retention window.

**Key Features:**

- Optional feature that must be enabled.
- Provides recovery for the previous **35 days**.
- Allows restoration to any supported point in time within the recovery window.
- Useful for recovering from accidental deletes or unwanted updates.
- Restoring creates a **new DynamoDB table**.

**Example:**

Suppose your table was working correctly at 10 AM.

At 11 AM, an application accidentally deletes thousands of records.

With PITR, you can restore the table to a point before the accidental deletion.

### **B. On-Demand Backups**

On-Demand Backups allow you to manually create backups whenever required.

**Key Features:**

- Backups are retained until explicitly deleted.
- Suitable for long-term backup requirements.
- Do not affect the performance or latency of your DynamoDB table.
- Restoring a backup creates a new DynamoDB table.

### **C. AWS Backup**

AWS Backup is a centralized backup management service.

It can manage DynamoDB backups along with backups for other AWS services.

Features:

- Centralized backup management.
- Backup lifecycle policies.
- Backup retention policies.
- Cross-region backup copies.
- Disaster recovery management.

### **Backup Comparison**

| Feature                      | PITR                  | On-Demand Backup      | AWS Backup                |
| ---------------------------- | --------------------- | --------------------- | ------------------------- |
| Backup type                  | Continuous            | Manual                | Centralized management    |
| Retention                    | 35 days               | Until deleted         | Policy-based              |
| Point-in-time recovery       | Yes                   | Restores backup point | Depends on recovery point |
| Cross-region management      | Export/copy workflows | Backup copy support   | Supported                 |
| Creates new table on restore | Yes                   | Yes                   | Yes                       |

**Exam scenarios:**

- Recover from accidental deletion that happened recently → PITR.
- Keep backups for several months or years → On-Demand Backup.
- Manage backups across multiple AWS services with lifecycle policies → AWS Backup.
- Restore a DynamoDB table → A new table is created.

## **6. DynamoDB Integration with Amazon S3**

DynamoDB supports exporting data to S3 and importing data from S3.

There are two operations:

1. Export from DynamoDB to S3.
2. Import from S3 into DynamoDB.

### **A. Export DynamoDB to S3**

[Simplify querying your archive data in Amazon S3 with Amazon Athena | AWS Storage Blog](https://images.openai.com/static-rsc-4/e4tSxkt1UUDgdMcPNFOnwr_M8XMA5OMOLtj_6_wG0HthLsKTNGsWixZr8vHQmuocVOsqB3G8MnPwtl43Kn_sloi4mlFmG_DDHWAz0L64uDEZSOCuWETzd4waL5Y2jqzkljPYQmoWioOc8XHiv21Ol2u9smHThgNIDonuDCgzzo4?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/storage/simplify-querying-your-archive-data-in-amazon-s3-with-amazon-athena/?utm_source=chatgpt.com)

Why would you export DynamoDB data to S3?

Suppose you have a DynamoDB table containing millions of records.

You want to perform analytics using Amazon Athena without putting additional read load on your DynamoDB table.

You can export the table to S3 and query the exported data using Athena.

### **Key Features**

- Requires **Point-in-Time Recovery (PITR)** to be enabled.
- Can export data from any point in time within the previous 35 days.
- Does not consume DynamoDB read capacity.
- Does not affect the performance of the DynamoDB table.
- Useful for auditing and maintaining historical snapshots.
- Useful for ETL and data transformation workflows.

**Supported export formats:**

- DynamoDB JSON
- Amazon Ion

### **Common Architecture**

```
Amazon DynamoDB
       |
       | Export
       v
    Amazon S3
       |
       | Query
       v
   Amazon Athena
```

### **Use Cases**

- Retain snapshots for auditing.
- Perform large-scale analytics.
- Run ETL transformations on S3 data.
- Transform data before importing it into another DynamoDB table.

### **B. Import S3 into DynamoDB**

You can also import data stored in S3 into DynamoDB.

**Supported Formats:**

- CSV
- DynamoDB JSON
- Amazon Ion

**Key Features:**

- Does not consume DynamoDB write capacity.
- Creates a **new DynamoDB table**.
- Import errors are logged in Amazon CloudWatch Logs.

### **Export vs Import**

| Feature           | Export to S3              | Import from S3             |
| ----------------- | ------------------------- | -------------------------- |
| Direction         | DynamoDB → S3             | S3 → DynamoDB              |
| PITR required     | Yes                       | No                         |
| Formats           | DynamoDB JSON, Ion        | CSV, DynamoDB JSON, Ion    |
| Capacity consumed | No read capacity consumed | No write capacity consumed |
| Creates new table | No                        | Yes                        |
| Error logging     | Not the main focus        | CloudWatch Logs            |

## **7. Complete DynamoDB Advanced Features – Exam Revision**

| Requirement / Keyword                  | AWS Feature           |
| -------------------------------------- | --------------------- |
| Microsecond read latency               | DAX                   |
| Read congestion on DynamoDB            | DAX                   |
| Cache aggregation results              | ElastiCache           |
| Capture INSERT, MODIFY, REMOVE         | DynamoDB Streams      |
| Trigger Lambda on table changes        | DynamoDB Streams      |
| Stream retention for 24 hours          | DynamoDB Streams      |
| Stream retention up to 1 year          | Kinesis Data Streams  |
| Multiple stream consumers              | Kinesis Data Streams  |
| Real-time stream processing            | Kinesis Data Streams  |
| Active-Active multi-region replication | Global Tables         |
| Low latency across multiple regions    | Global Tables         |
| Automatically delete expired items     | TTL                   |
| Session expiration                     | TTL                   |
| Recover from accidental deletion       | PITR                  |
| Continuous backups for 35 days         | PITR                  |
| Long-term backups                      | On-Demand Backups     |
| Centralized backup management          | AWS Backup            |
| Export DynamoDB data to S3             | Export to S3          |
| Analyze DynamoDB data using Athena     | Export to S3 + Athena |
| Import CSV/JSON/Ion from S3            | Import from S3        |

## **8. AWS Exam Practice – DynamoDB Advanced Features**

Try answering these questions before checking the explanations.

### **Q1. DAX**

An application experiences heavy read traffic on DynamoDB. You need microsecond latency without significantly changing the application's existing DynamoDB API calls. What should you use?

A. Amazon ElastiCache

B. DynamoDB Accelerator (DAX)

C. Kinesis Data Streams

D. DynamoDB Global Tables

**Answer: B – DynamoDB Accelerator (DAX)**

DAX is an in-memory cache specifically designed for DynamoDB.

### **Q2. DynamoDB Streams**

A Lambda function must execute whenever an item is inserted, updated, or deleted in a DynamoDB table. Which feature should you enable?

A. DynamoDB TTL

B. DynamoDB Streams

C. PITR

D. Global Tables

**Answer: B – DynamoDB Streams**

DynamoDB Streams captures item-level changes and integrates with Lambda triggers.

### **Q3. Kinesis Data Streams**

Your application needs to retain streaming records from DynamoDB for 6 months and process them using multiple consumers. What should you use?

A. DynamoDB Streams only

B. DAX

C. Kinesis Data Streams

D. TTL

**Answer: C – Kinesis Data Streams**

Kinesis Data Streams supports extended retention of up to 365 days and multiple consumers.

### **Q4. Global Tables**

A global application needs low-latency reads and writes across the USA and Asia. Which DynamoDB feature should you choose?

A. DAX

B. PITR

C. Global Tables

D. On-Demand Capacity

**Answer: C – Global Tables**

Global Tables provide multi-region active-active replication.

### **Q5. TTL**

You need to automatically delete user session records after two hours. Which feature should you use?

A. DynamoDB Streams

B. TTL

C. DAX

D. PITR

**Answer: B – TTL**

TTL automatically expires and eventually deletes items based on an expiration timestamp.

### **Q6. PITR**

An application accidentally deletes important DynamoDB records. You need to restore the table to a point before deletion within the last 35 days. What should you use?

A. On-Demand Backup only

B. DAX

C. PITR

D. Global Tables

**Answer: C – PITR**

PITR provides continuous backups and point-in-time restoration within the 35-day window.

### **Q7. Export to S3**

You need to perform analytics on DynamoDB data using Athena without consuming the table's read capacity. What should you do?

A. Enable DAX

B. Export DynamoDB data to S3

C. Enable TTL

D. Use Global Tables

**Answer: B – Export DynamoDB data to S3**

DynamoDB export to S3 does not consume read capacity. Athena can query the exported data.

### **Q8. Import from S3**

You want to import CSV data from S3 into DynamoDB without consuming write capacity. What happens?

A. Existing table is overwritten

B. A new DynamoDB table is created

C. Data is stored in DAX

D. A Global Table is automatically created

**Answer: B – A new DynamoDB table is created**

Import from S3 creates a new DynamoDB table and does not consume write capacity.

## **9. What to Study Next?**

After DynamoDB basics and its advanced architectural features, the recommended next topic is **DynamoDB Indexes – Global Secondary Index (GSI) and Local Secondary Index (LSI)**.

These explain how DynamoDB supports queries using attributes other than the table's primary key.

Suggested order:

1. DynamoDB Indexes – GSI and LSI.
2. DynamoDB Conditional Writes and Transactions.
3. DynamoDB Consistency Models.
4. DynamoDB Streams and event-driven architecture revision.
5. DynamoDB design patterns and partition-key design.

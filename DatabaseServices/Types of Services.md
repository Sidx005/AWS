# AWS Database Services – Summary and Study Notes


<img width="860" height="481" alt="image" src="https://github.com/user-attachments/assets/416dc225-b6ee-4615-8d49-b6dbc8dac3a0" />


Amazon Web Services (AWS) provides several database services to store, manage, retrieve, and analyze data. Different services are designed for different data types, workloads, and application requirements.

## 1. Overview of AWS Database Services

AWS RDS Service Icon | Free SVG

1. Amazon RDS (Relational Database Service)

- Managed relational database service.
- Supports MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Db2.
- Handles backups, patching, and maintenance.
- Used for business applications and transactional systems.

Powers - Kiro

2. Amazon Aurora

- High-performance relational database.
- Compatible with MySQL and PostgreSQL.
- Provides high availability and automatic storage scaling.
- Used for enterprise applications and high-traffic websites.

Amazon DynamoDB Snap Pack Integration | SnapLogic

3. Amazon DynamoDB

- Fully managed NoSQL database.
- Supports key-value and document data models.
- Provides low-latency performance at scale.
- Used for gaming, shopping carts, and real-time applications.

AWS Redshift Logo Vector PNG | Amazon Redshift Data Warehouse Icon - freepng

4. Amazon Redshift

- Cloud-based data warehouse.
- Used for large-scale data analytics.
- Supports SQL queries.
- Used for reporting, BI, and business intelligence.

ElastiCache SVG and PNG Icons | AWS Icons

5. Amazon ElastiCache

- Managed in-memory caching service.
- Supports Redis OSS and Memcached.
- Improves application performance.
- Used for session storage and frequently accessed data.

Aws-documentdb SVG Icon - Free Aws-documentdb PNG & SVG Download

6. Amazon DocumentDB

- Managed document database.
- Compatible with MongoDB APIs.
- Stores data in JSON-like documents.
- Used for content management and catalog applications.

Cloud Icons | Amazon Neptune

7. Amazon Neptune

- Fully managed graph database.
- Stores relationships between data points.
- Supports graph query languages.
- Used for social networks, recommendation engines, and fraud detection.

AWS Timestream Dashboards - SquaredUp - SquaredUp

8. Amazon Timestream

- Time-series database.
- Designed for timestamp-based data.
- Used for IoT applications, sensor data, and monitoring.

AWS SES vs AWS Pinpoint. Amazon Web Services (AWS) offers two… | by Cagdas Ozbey | TysonWorks | Medium

9. Amazon Keyspaces

- Managed Apache Cassandra-compatible database.
- NoSQL wide-column database.
- Used for applications requiring high scalability.

## 2. AWS Database Services Comparison

| Service | Database type | Main purpose |
| --- | --- | --- |
| Amazon RDS | Relational | Structured data |
| Amazon Aurora | Relational | High-performance SQL |
| DynamoDB | NoSQL | Key-value/document |
| Redshift | Data warehouse | Analytics |
| ElastiCache | In-memory | Caching |
| DocumentDB | Document | JSON-like data |
| Neptune | Graph | Relationships |
| Timestream | Time-series | Timestamp data |
| Keyspaces | Wide-column | Cassandra workloads |

## 3. Important Concepts and Notes

### A. SQL vs NoSQL

| SQL Database | NoSQL Database |
| --- | --- |
| Relational structure | Non-relational structure |
| Tables and rows | Documents, key-value, graphs, etc. |
| Usually fixed schema | Often flexible schema |
| Supports SQL | Query methods vary |
| Example: Amazon RDS | Example: DynamoDB |

### B. Important AWS Database Features

- High Availability: Keeps database applications available during failures.
- Backup: Creates copies of data for recovery.
- Replication: Maintains copies of data across database instances or locations.
- Scalability: Handles increasing workloads.
- Encryption: Protects data at rest and in transit.
- Monitoring: Tracks database performance and health.

### C. Important AWS Database Terms

| Term | Meaning |
| --- | --- |
| Primary Key | Uniquely identifies a record |
| Read Replica | Copy used to handle read traffic |
| Multi-AZ | Deployment across multiple Availability Zones |
| Snapshot | Point-in-time database backup |
| Failover | Switching to a standby system |
| Provisioned Capacity | Resources configured in advance |
| Serverless | Capacity managed automatically |

## 4. Which AWS Database Should You Choose?

Need a traditional SQL database?

ChooseAmazon RDS

Need high-performance SQL?

ChooseAmazon Aurora

Need a scalable NoSQL database?

ChooseDynamoDB

Need data analytics and reporting?

ChooseRedshift

Need fast caching?

ChooseElastiCache

Need relationship-based data?

ChooseNeptune

Need time-series data?

ChooseTimestream

## 5. Important Exam and Interview Questions

Q1. What is Amazon RDS?

Amazon RDS is a managed relational database service that simplifies database setup, operation, maintenance, and backups.

Q2. What is DynamoDB?

DynamoDB is a fully managed NoSQL database designed for fast and scalable data access.

Q3. What is the difference between RDS and DynamoDB?

RDS uses relational tables and SQL, whereas DynamoDB uses NoSQL data models such as key-value and documents.

Q4. What is Amazon Aurora?

Aurora is a cloud-native relational database compatible with MySQL and PostgreSQL.

Q5. What is Amazon Redshift used for?

Redshift is used for data warehousing, large-scale analytics, and reporting.

Q6. What is Multi-AZ in RDS?

Multi-AZ provides high availability by maintaining database infrastructure across multiple Availability Zones.

Q7. What is a Read Replica?

A Read Replica is a database copy used to distribute read operations and improve read scalability.

Q8. Which AWS database is best for caching?

Amazon ElastiCache.

Q9. Which AWS database is used for graph data?

Amazon Neptune.

Q10. Which AWS database is used for IoT time-series data?

Amazon Timestream.

## 6. Quick Revision – Remember These

| Service | Remember |
| --- | --- |
| RDS | Relational database |
| Aurora | High-performance SQL |
| DynamoDB | NoSQL |
| Redshift | Data warehouse |
| ElastiCache | In-memory caching |
| DocumentDB | Document database |
| Neptune | Graph database |
| Timestream | Time-series |
| Keyspaces | Cassandra-compatible |

Key takeaway: AWS offers different databases for different workloads. Choose a database based on data structure, performance, scalability, availability, and application requirements.

## 7. Test Your Knowledge

AWS Database MCQ

0/5 answered

1. Which AWS service is a NoSQL database?

Amazon RDS

Amazon DynamoDB

Amazon Redshift

Amazon Aurora

2. Which service is mainly used for data warehousing?

Neptune

ElastiCache

Redshift

DocumentDB

3. Which service is used for in-memory caching?

ElastiCache

RDS

Timestream

Keyspaces

4. Which database is designed for graph relationships?

Aurora

Neptune

DynamoDB

Redshift

5. Which service is compatible with MySQL and PostgreSQL?

Amazon Aurora

Amazon Neptune

Amazon Keyspaces

Amazon Timestream

 Submit answers

I can also prepare detailed AWS Database Services notes with architecture diagrams, real-world examples, and interview questions for AWS certification (Cloud Practitioner / Solutions Architect Associate).

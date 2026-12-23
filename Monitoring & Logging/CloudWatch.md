# **AWS CloudWatch – CloudWatch Metrics**

## **1. What is Amazon CloudWatch?**

**Amazon CloudWatch** is an AWS monitoring and observability service that helps you monitor AWS resources, applications, and infrastructure.

It collects and tracks metrics, logs, and events to help you understand what is happening in your AWS account.

**Example:**

- EC2 – CPU utilization, network traffic.
- S3 – Bucket size, number of objects.
- EBS – Read/write operations.
- ELB – Request count, latency.

## **2. What are CloudWatch Metrics?**

A **metric** is a variable that you want to monitor over time.

Examples:

| AWS Service | Example Metrics                       |
| ----------- | ------------------------------------- |
| EC2         | CPUUtilization, NetworkIn, NetworkOut |
| S3          | BucketSizeBytes, NumberOfObjects      |
| EBS         | VolumeReadBytes, VolumeWriteBytes     |
| ELB         | RequestCount, TargetResponseTime      |

Metrics help you understand the performance and health of your AWS resources.

## **3. Important Components of CloudWatch Metrics**

There are four important concepts to understand.

### **A. Namespace**

- A namespace is a container that groups related CloudWatch metrics.
- AWS services generally publish metrics under their own namespaces.
- It helps organize metrics based on their source.

Examples:

| Namespace  | Service    |
| ---------- | ---------- |
| AWS/EC2    | Amazon EC2 |
| AWS/S3     | Amazon S3  |
| AWS/EBS    | Amazon EBS |
| AWS/Lambda | AWS Lambda |
| AWS/RDS    | Amazon RDS |

### **B. Dimensions**

- Dimensions are attributes or name-value pairs associated with a metric.
- They help identify and filter metrics for specific resources.
- A metric can have up to **30 dimensions**.

Example:

Suppose you want to monitor EC2 CPU utilization.

Your metric could have these dimensions:

| Dimension   | Value        |
| ----------- | ------------ |
| InstanceId  | i-0123456789 |
| Environment | Production   |

This allows you to identify which instance or environment the metric belongs to.

**Remember:** Dimensions help distinguish metrics belonging to different resources.

### **C. Timestamp**

- CloudWatch metrics are time-based.
- Every metric data point has a timestamp.
- This allows CloudWatch to track changes over time and display them in graphs.

Example:

| Timestamp | CPU Utilization |
| --------- | --------------- |
| 10:00 AM  | 25%             |
| 10:05 AM  | 40%             |
| 10:10 AM  | 65%             |
| 10:15 AM  | 30%             |

### **D. Metric Data Points**

A data point represents a metric value recorded at a particular time.

For example, CPU utilization of 40% at 10:05 AM is one data point.

## **4. CloudWatch Dashboards**

CloudWatch allows you to create custom dashboards to visualize multiple metrics in one place.

You can:

- Monitor multiple EC2 instances.
- View CPU and network utilization together.
- Monitor multiple AWS services.
- Create graphs and visualizations.
- Track infrastructure performance centrally.

[Update your Amazon CloudWatch dashboards automatically using Amazon EventBridge and AWS Lambda | AWS Cloud Operations Blog](https://images.openai.com/static-rsc-4/0SuUKb80jOmHdWy9iKHcdTXFYe2YEgWT9aZVszusb0tDCb0yAlhxvuXPHcZQ2HvfC7tYBEFFUsB89fmTqRB25q1_f_zMb2m8SAAkiEeNpSUqdtYpcrUMk6P_TYMFkOyx_8fJkRLpDUBrax6Tz6FQThGOXC4NZnuEQiwt7Hp168Q?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/mt/update-your-amazon-cloudwatch-dashboards-automatically-using-amazon-eventbridge-and-aws-lambda/?utm_source=chatgpt.com)

**Use case:** A DevOps engineer can create one dashboard to monitor CPU utilization, memory usage, network traffic, and application health.

## **5. CloudWatch Custom Metrics**

AWS provides many built-in metrics, but sometimes you need to monitor information that AWS doesn't provide by default.

This is where **Custom Metrics** come in.

You can publish your own application or infrastructure metrics to CloudWatch.

**Classic example: EC2 Memory Utilization**

- EC2 provides basic CPU utilization metrics by default.
- However, memory utilization is not available by default.
- You can install and configure the CloudWatch Agent on EC2.
- The agent collects memory utilization and publishes it as a custom metric to CloudWatch.

Other examples:

- Application response time.
- Number of active users.
- Application-specific error count.
- Disk utilization.

[AWS Cloudwatch Monitoring & Alerts using Bash Scripts | The Mythical Engineer](https://images.openai.com/static-rsc-4/C46x1_3IvoVevfhffaoz-587ifKHA1VzEuvvCN3C39STt-Q14NF4l2LGB6EaaQB-_Y0egymSGEU-9S8fX5kS7xhCJfgX9Ry41ZI2CHqe9z56M34knwM1Frma5_I-ePeWLwwl1G9SXeThSNEIhouaYjkV3om4EP-lblbFi0hG08Q?purpose=inline)

[themythicalengineer.com](https://themythicalengineer.com/setup-aws-cloudwatch-monitoring-and-alarms.html?utm_source=chatgpt.com)

**Important exam point:** EC2 memory utilization is not available as a default EC2 metric. You need the CloudWatch Agent or another custom metric publishing mechanism.

## **6. Streaming CloudWatch Metrics**

CloudWatch also allows you to continuously stream metrics to external destinations.

This is useful when you want to analyze metrics outside CloudWatch or integrate with third-party monitoring platforms.



Important concept

&#x20;Near-real-time metric streaming



### **How does it work?**

**Amazon CloudWatch Metrics**

Metrics from AWS services

**Amazon Kinesis Data Firehose**

Receives and delivers metric streams

**Amazon S3**

Store metrics

**Amazon Redshift**

Data warehousing

**Amazon OpenSearch**

Analytics and dashboards

**Third-party tools**

External monitoring

S3 data can also be queried using Amazon Athena.

### **Why use Kinesis Data Firehose?**

Kinesis Data Firehose:

- Receives streaming metric data.
- Delivers data to supported destinations.
- Supports near-real-time delivery.
- Reduces the need to manage streaming infrastructure.

### **Third-party monitoring services**

CloudWatch Metric Streams can also send metrics to third-party monitoring platforms, including:

- Datadog
- Dynatrace
- New Relic
- Splunk
- Sumo Logic

### **Filtering Metrics**

You don't necessarily need to stream every metric.

You can:

- Stream metrics from all namespaces.
- Filter specific namespaces.
- Stream only the metrics relevant to your monitoring requirements.

**Example:** Stream only EC2 and RDS metrics instead of all AWS service metrics.

## **7. CloudWatch Metrics – Monitoring Frequency**

This is an important AWS exam concept.

EC2 metrics have different monitoring frequencies depending on the monitoring configuration.

| Monitoring Type     | Metric Frequency |
| ------------------- | ---------------- |
| Basic Monitoring    | Every 5 minutes  |
| Detailed Monitoring | Every 1 minute   |

**Basic Monitoring:**

- Enabled by default for EC2.
- Metrics are generally available at 5-minute intervals.
- No additional charge for standard EC2 basic monitoring metrics.

**Detailed Monitoring:**

- Provides metrics at 1-minute intervals.
- Additional charges apply.
- Useful when you need more granular monitoring.

[AWS CloudWatch Alarms and Metrics | by Sumit | Medium](https://images.openai.com/static-rsc-4/-4kI5J7RILSR9TJGqC59gUm-U85EFsvRs2xrq-N79OlQjyrWIPY-HEtLxGa6JutknOvwl38jU1m-CPJDbNiNLLFWihoWu9L9CjTsjRnJAHLdrbPfYGPB2ee1Cb2qsEsiwzkAmJtWtDHipCBkY2LkbbqOLiT6NRLyWsvcft4vSkc?purpose=inline)

[medium.com](https://medium.com/%40sumitnair89/aws-cloudwatch-alarms-and-metrics-bb461df95963?utm_source=chatgpt.com)

**Important:** Detailed monitoring does not mean CloudWatch collects every metric every second. Its standard EC2 metric resolution is one minute.

## **8. CloudWatch Metrics Console**

In the AWS Console:

1. Open Amazon CloudWatch.
2. Navigate to **Metrics**.
3. Select a namespace, such as AWS/EC2.
4. Select a metric category or dimension.
5. Choose the metric you want to monitor.
6. Select a time range.

You can also:

- Filter metrics by region and resource ID.
- Change the time range.
- View Line, Stacked Area, Number, or Pie visualizations where supported.
- Add metrics to dashboards.
- Download metric data as CSV.
- Share graphs.

[AWS CloudWatch: A Comprehensive Guide to Cloud Monitoring | DataCamp](https://images.openai.com/static-rsc-4/5yLdrGQnhCCS3_KOw95MEiQQHzVT6RnAyEP4twgzSVIu0zdq5YpcWbUGjKYbkP0cqMY9JerJ0IY0ZmWh1jz-l5PZx2pPZDhuhXY4YytYwBwE3-lSTPkzBYBTAq5ioVSrmBLmhL4XUrw3vW8T2gE2B19tg3G85yNfPYjpKwd1130?purpose=inline)

[How to Check CPU Credits Usage and Remaining Balance of a Burstable Performance Instance on AWS EC2 - CloudInsidr](https://images.openai.com/static-rsc-4/9FJdEZvqHlg2oOYJQ_XPjqZYPRR7VqYN61PZVHnADsKsfcKrh_9UZqO6qPEQ-g6g0_pGXFUdg4i15nFUVdLhNJHLfi8RJUQE-GkT9EfzADXVA5j8v_-I-fRb0_KWKEqMBB2AQTMkGnI9VGpT3Fra7zCX3fOk_GS5HmhiJqUZ_h8?purpose=inline)

[GitHub - otammato/Monitoring_and_logging_AWS_CloudWatch: \[ monitoring, bash scripting, AWS CloudWatch \] A two-tier service to monitor the processes and a folder content of a user · GitHub](https://images.openai.com/static-rsc-4/3tdL4gM-YORFr5r9xoW6d5z59VNb-TR7zxWqQlQcTDb4C2COzDV8AotiM9CqWjNc445XfDdG8Pkzuf_z8ojqvatRZANAsKFyy3_XZSMDHGcgEVH0RJ6DaKftKwLxJpiB7tx-YL6YHy_1tVrurxpbi3uY_d0OGhr1UanPmftzEVc?purpose=inline)

9

## **9. AWS DevOps Professional – Important Exam Points**

Focus on these facts:

| Concept                   | Remember                                   |
| ------------------------- | ------------------------------------------ |
| CloudWatch Metrics        | Numerical measurements monitored over time |
| Namespace                 | Container for grouping metrics             |
| Dimensions                | Attributes identifying a metric            |
| Maximum dimensions        | 30 per metric                              |
| Timestamp                 | Every metric data point has a timestamp    |
| Custom Metrics            | Publish application-specific metrics       |
| EC2 Memory                | Not available by default                   |
| CloudWatch Agent          | Collects memory and disk metrics           |
| Basic EC2 Monitoring      | 5-minute intervals                         |
| Detailed EC2 Monitoring   | 1-minute intervals                         |
| Metric Streams            | Stream metrics near real-time              |
| Metric Stream destination | Kinesis Data Firehose                      |
| Athena                    | Query metrics stored in S3                 |

## **10. Test Your Understanding**

**CloudWatch Metrics Quiz**

5/5 answered

**1. Which EC2 metric is NOT available by default?**

CPUUtilization

NetworkIn

MemoryUtilization

NetworkOut

**Correct**

Memory utilization requires the CloudWatch Agent or another custom metric publishing mechanism.

**2. What is the maximum number of dimensions per CloudWatch metric?**

10

20

30

50

**Correct**

A CloudWatch metric can have up to 30 dimensions.

**3. Which service can receive CloudWatch Metric Streams for delivery to external destinations?**

Amazon SQS

Kinesis Data Firehose

AWS Lambda only

Amazon SNS

**Correct**

CloudWatch Metric Streams can deliver metrics to Kinesis Data Firehose.

**4. What is the default EC2 basic monitoring interval?**

1 second

1 minute

5 minutes

15 minutes

**Correct**

Basic EC2 monitoring provides metrics at 5-minute intervals.

**5. What identifies the AWS resource associated with a metric?**

Namespace

Dimension

Timestamp

Dashboard

**Incorrect – Dimension**

Dimensions such as InstanceId identify the resource associated with a metric.

# **4/5 correct**

Retry quiz

**My recommendation:** For the AWS DevOps Professional exam (DOP-C02), don't just memorize CloudWatch Metrics. Understand how metrics, CloudWatch Agent, Metric Streams, dashboards, and alarms work together. The next topic to study should be **CloudWatch Alarms**, particularly alarm states, actions, composite alarms, and Auto Scaling integration.

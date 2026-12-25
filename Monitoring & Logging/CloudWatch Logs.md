# CloudWatch Logs

- **Log groups:** arbitary name, usually representing an application.
- **Log stream:** instances within application / log files / containers
- Log Expiration: 1 day to 10 years, or never expire.
- Encrypted by default (KMS key optional)
- KMS encrypts at rest only: readers still see the values.
- **CloudWatch Logs can send logs to:**
  - Amazon S3 (exports)
  - Kinesis Data Streams
  - Amazon Data Firehose
  - AWS Lambda
  - Amzaon Open Search Service.


# CloudWatch Logs Sources
- SDK, CloudWatch Logs Agent, CloudWatch Unified Agent.
- Elastic Beanstalk: Collection of logs from application.
- ECS: Collection from Containers.
- AWS Lambda: Collection from Function Logs
- VPC Flow Logs: VPC Specific Logs
- API Gateway
- CloudTrail based on filter
- Route 53: Log DNS Queries.


<img width="488" height="268" alt="image" src="https://github.com/user-attachments/assets/40071cab-9102-4120-81ba-ca083732884c" />

# CloudWatch Logs Insights

- Search and analyze log data stored in CloudWatch Logs
- Eg: find a specific IP inside a log,  count occurences of "ERROR" in your logs..
- Can query multiple Log Groups in different AWS accounts.
- It's a query engine, not a real-time engine.
  
<img width="476" height="247" alt="image" src="https://github.com/user-attachments/assets/608949f1-a6ab-48ca-a2d8-75364b657c03" />


## CloudWatch Logs- S3 Export

- Log Data can take upto 12 hours to become available for export
- The API is called CreateExportTask
<img width="472" height="237" alt="image" src="https://github.com/user-attachments/assets/bc299bd1-6aa2-4a5a-bda6-0d6c5e41a6f8" />


## CloudWatch Logs Subscriptions

- Get a real-time log events from CloudWatch Logs for processing and analysis
- Send to Kinesis Data Streams, Amazon Data Firehose, or Lambda
- **Subscription Filter:** - Filter which logs are events delivered to your destination.

  <img width="465" height="153" alt="image" src="https://github.com/user-attachments/assets/701286ec-5726-427e-bebd-3446fc95db8e" />


## CloudWatch Logs Aggregation Multi-Account & Multi-Region

<img width="1426" height="743" alt="image" src="https://github.com/user-attachments/assets/b44c4533-ff12-414b-9346-35986c028c31" />

<img width="512" height="262" alt="image" src="https://github.com/user-attachments/assets/5566a574-473c-4c36-b640-ba194185572c" />

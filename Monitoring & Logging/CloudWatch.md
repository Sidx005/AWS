# AWS CloudWatch Metrics

- Provides Metrics for every service in AWS.
- **Metric** is a variable to monitor (CPUUtilization, Networking...)
- Metrics belong to **namespaces**.
- **Dimension** is an attribute of a metric (instance id, environment, etc..)
- Up to 30 dimensions per metric
- Metrics have timestamps.
- Can create CloudWatch dashboards of metrics.
- Can create **CloudWatch Custom Metrics** (for the RAM for example)


## CloudWatchMetric Streams

- Continually stream CloudWatch Metrics to a destination of your choice, with **near-real-time delivery** and low latency.
  - Amazon Kinesis Data Firehose (and then its destinations)
  - 3rd Party service provider: Datadog, Dynatrace, New Relic, Splunk, Sumo Logic...

## Why use Kinesis Data Firehose?
Kinesis Data Firehose:
- Receives streaming metric data.
- Delivers data to supported destinations.
- Supports near-real-time delivery.
- Reduces the need to manage streaming infrastructure.


<img width="214" height="267" alt="image" src="https://github.com/user-attachments/assets/47fe4d45-5dab-49ac-a6ad-bcb3e218279d" />


<img width="521" height="253" alt="image" src="https://github.com/user-attachments/assets/ab57e217-371b-4bcc-8a3f-67fdba5b2583" />

<img width="516" height="255" alt="image" src="https://github.com/user-attachments/assets/8e559656-32e8-44c7-a4ac-4da58728f52f" />

<img width="522" height="260" alt="image" src="https://github.com/user-attachments/assets/56279ac6-1a84-41db-b5a1-82c037024d61" />

<img width="517" height="268" alt="image" src="https://github.com/user-attachments/assets/f1d8467c-6b35-461d-8ed5-f8bea048c989" />

<img width="525" height="251" alt="image" src="https://github.com/user-attachments/assets/c9bca42a-3088-43c8-8893-c9d725b6b1bc" />

<img width="521" height="257" alt="image" src="https://github.com/user-attachments/assets/61938099-80e1-4e3d-8899-590907fed83b" />

<img width="524" height="256" alt="image" src="https://github.com/user-attachments/assets/635939e8-675c-4e59-9a72-c74c09f7f47d" />

<img width="518" height="264" alt="image" src="https://github.com/user-attachments/assets/bcf3b741-cf56-4a7a-b2e2-9a0da7b3b247" />



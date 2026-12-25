# AWS CloudWatch Alarms – DOP-C02 Notes

## 1. CloudWatch Alarms

CloudWatch Alarms monitor metrics and perform actions when predefined conditions are met.

**Examples:**
- CPU utilization exceeds 80%.
- Disk read/write operations exceed a threshold.
- Application errors exceed 50 within a specified period.

### Three Alarm States

| State | Meaning |
|---|---|
| `OK` | Metric is within the configured threshold. |
| `ALARM` | The configured threshold has been breached. |
| `INSUFFICIENT_DATA` | Not enough data is available to determine the alarm state. |

> **Important:** Alarm actions are generally triggered when an alarm transitions into a configured state, not on every evaluation.

### Important Alarm Configuration Terms

| Term | Meaning |
|---|---|
| Metric | Metric being monitored, e.g. `CPUUtilization`. |
| Threshold | Value that triggers the alarm condition. |
| Period | Duration over which metric data is evaluated. |
| Statistic | Aggregation method: Average, Sum, Minimum, Maximum, etc. |
| Evaluation Periods | Number of periods considered. |
| Datapoints to Alarm | Number of breaching datapoints required to trigger the alarm. |

**Example:**

Suppose an alarm is configured as follows:

- Threshold: CPU utilization > 80%
- Period: 1 minute
- Evaluation periods: 5
- Datapoints to alarm: 3

The alarm triggers when at least 3 of the 5 evaluated datapoints breach the threshold.

### High-Resolution Alarms

CloudWatch supports high-resolution alarms when high-resolution metric data is available.

Supported periods include:

- 10 seconds
- 20 seconds
- 30 seconds
- Multiples of 60 seconds

**Remember:** High-resolution alarms require high-resolution metric data. Configuring a 10-second period does not make a standard-resolution metric produce data every 10 seconds.

---

## 2. CloudWatch Alarm Actions

When an alarm enters its configured state, it can trigger different actions.

| Target | Action |
|---|---|
| EC2 | Stop, terminate, reboot, or recover an instance (where supported). |
| Auto Scaling | Trigger scaling actions, such as scaling out or in. |
| Amazon SNS | Send notifications to subscribers. |
| CloudWatch Investigations | Start AI-assisted troubleshooting. |

### Example: SNS Notification Workflow

```mermaid
flowchart TD
    A["CloudWatch Alarm"] -->|"CPU > 80%"| B["Amazon SNS"]
    B --> C["Email Notification"]
    B --> D["SMS Notification"]
    B --> E["AWS Lambda"]
```

SNS distributes notifications to multiple subscribers, including email endpoints, SMS endpoints, and Lambda functions.

**Exam distinction:**
- CloudWatch Alarm detects a condition.
- SNS distributes notifications.

They serve different purposes.

---

## 3. Composite Alarms

A standard CloudWatch metric alarm typically monitors one metric.

When multiple conditions need to be evaluated together, use **Composite Alarms**.

A Composite Alarm monitors the states of multiple underlying CloudWatch alarms and combines them using logical conditions.

### Supported Logical Operators

- `AND`
- `OR`
- `NOT`

### Example: EC2 CPU and IOPS Monitoring

Suppose you have an EC2 instance.

Create two standard alarms:

- **Alarm A:** CPU utilization is high.
- **Alarm B:** Disk IOPS is high.

Then create a Composite Alarm:

```text
ALARM(A) AND ALARM(B)
```

### Architecture

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Alarm A: High CPU"]
    A --> C["Alarm B: High IOPS"]

    B --> D["Composite Alarm"]
    C --> D

    D -->|"ALARM(A) AND ALARM(B)"| E["Amazon SNS"]
    E --> F["Notification"]
```

The Composite Alarm enters ALARM only when both underlying alarms are in ALARM.

### Why Use Composite Alarms?

1. Reduce unnecessary notifications (alarm noise).
2. Combine multiple monitoring conditions.
3. Build complex alerting logic.
4. Trigger notifications only when a combination of conditions occurs.

### Standard Alarm vs Composite Alarm

| Standard Alarm | Composite Alarm |
|---|---|
| Monitors a metric or metric expression. | Monitors other alarm states. |
| Evaluates metric thresholds. | Evaluates logical conditions. |
| Can trigger supported EC2 and Auto Scaling actions. | Cannot directly trigger EC2 stop, terminate, reboot, recover, or Auto Scaling actions. |
| Can send SNS notifications. | Can send SNS notifications. |

---

## 4. EC2 Instance Recovery

EC2 provides status checks to identify problems affecting an instance.

There are three important status checks.

### Types of EC2 Status Checks

| Status Check | What It Monitors | Example Problem |
|---|---|---|
| Instance status check | EC2 instance itself, including OS and instance-level networking. | OS or network configuration issue. |
| System status check | Underlying AWS infrastructure supporting the instance. | Hardware or host infrastructure failure. |
| Attached EBS status check | Reachability of attached EBS volumes. | Attached EBS volume connectivity issue. |

### EC2 Recovery Workflow

You can configure a CloudWatch Alarm to monitor an appropriate EC2 status-check metric.

For example:

```text
StatusCheckFailed_System
```

If the system status check fails, the alarm can initiate an EC2 recovery action, provided the instance configuration supports recovery.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["System Status Check"]
    B --> C{"Status Check Failed?"}
    C -->|"No"| D["Instance Continues Running"]
    C -->|"Yes"| E["CloudWatch Alarm"]
    E --> F["EC2 Recovery Action"]
    F --> G["Move to Healthy Underlying Host"]
    G --> H["Send SNS Notification"]
```

### What Is Preserved During Recovery?

During standard EC2 instance recovery:

- Private IP address
- Public IP address
- Elastic IP address
- Instance metadata
- Placement group membership
- Instance ID

### Important Exam Distinction

| Failure Type | What to Investigate |
|---|---|
| System status check failure | Underlying AWS infrastructure; recovery may help. |
| Instance status check failure | Operating system and instance configuration. |
| Attached EBS status check failure | EBS volume connectivity and health. |

> **Remember:** EC2 recovery does not automatically fix application bugs, OS-level failures, or every EBS issue.

---

## 5. CloudWatch Logs Metric Filters + Alarms

Metric Filters connect CloudWatch Logs with CloudWatch Metrics.

They detect specific patterns in log events and publish matching events as CloudWatch metrics.

You can then create an alarm based on that metric.

### Example: Detect Application Errors

Suppose application logs contain:

```text
INFO: Application started
ERROR: Database connection failed
INFO: Request processed
ERROR: API request failed
```

You want an alert whenever too many errors occur.

### Architecture

```mermaid
flowchart TD
    A["Application Logs"] --> B["CloudWatch Metric Filter"]
    B -->|"Matches ERROR"| C["Custom CloudWatch Metric"]
    C --> D["CloudWatch Alarm"]
    D -->|"Threshold Breached"| E["Amazon SNS"]
    E --> F["Notification"]
```

### Important Exam Point

Metric Filters only process incoming/new log events.

They do not retroactively process historical log events when a filter is created.

---

## 6. Testing CloudWatch Alarms Using AWS CLI

AWS provides the `set-alarm-state` CLI command.

It allows you to manually change an alarm's state for testing purposes.

### Command

```bash
aws cloudwatch set-alarm-state \
  --alarm-name "MyTestAlarm" \
  --state-value ALARM \
  --state-reason "Testing alarm notification"
```

### Why Is This Useful?

Suppose you created an alarm that should send an SNS notification.

You want to verify:

- Whether the alarm action works.
- Whether SNS receives the notification.
- Whether email or other subscribers receive it.
- Whether your notification workflow is configured correctly.

You can manually set the alarm state to ALARM instead of waiting for the actual metric threshold to be breached.

> **Important:** This does not change the underlying metric data. The next normal alarm evaluation can change the state back to OK or another state.

---

## 7. Important DOP-C02 Exam Revision Table

| Topic | Remember This |
|---|---|
| Alarm states | `OK`, `ALARM`, `INSUFFICIENT_DATA` |
| Period | Duration of each metric evaluation period. |
| Evaluation periods | Number of periods considered. |
| Datapoints to alarm | Number of breaching datapoints needed. |
| High-resolution alarms | 10, 20, 30 seconds or multiples of 60 seconds. |
| SNS | Notification distribution. |
| Composite Alarm | Combines underlying alarm states. |
| Composite logic | `AND`, `OR`, `NOT`. |
| EC2 recovery | Helps recover from eligible underlying system failures. |
| Instance status check | Instance/OS-level health. |
| System status check | AWS underlying infrastructure. |
| EBS status check | Attached EBS reachability. |
| Metric Filter | Converts matching log events into metrics. |
| `set-alarm-state` | Manually changes alarm state for testing. |

---

## 8. Quick Revision: Key Differences

### CloudWatch Alarm vs Composite Alarm

| CloudWatch Alarm | Composite Alarm |
|---|---|
| Monitors metric data. | Monitors alarm states. |
| Threshold-based evaluation. | Logical-condition-based evaluation. |
| Can trigger supported EC2 and Auto Scaling actions. | Cannot directly trigger EC2 or Auto Scaling actions. |

### EC2 Status Checks

| Instance | System | Attached EBS |
|---|---|---|
| Instance/OS health | Underlying AWS infrastructure | EBS volume reachability |

### CloudWatch Metric Filter vs Alarm

| Metric Filter | CloudWatch Alarm |
|---|---|
| Matches patterns in log events. | Evaluates metric conditions. |
| Publishes matching events as metrics. | Changes state and can trigger actions. |
| Does not process historical logs retroactively. | Evaluates incoming metric datapoints. |

---

## 9. Practice Questions

1. An application needs to send an SNS notification when CPU utilization exceeds 80%. Which AWS service evaluates the threshold?
2. You want to alert only when CPU is high AND disk IOPS is high. What should you use?
3. Which EC2 status check is most directly associated with an underlying AWS host infrastructure failure?
4. What does the `set-alarm-state` CLI command do?
5. A Metric Filter is created today to detect ERROR messages. What happens to matching log events from last week?
6. Which alarm state means CloudWatch does not have enough data to evaluate the condition?
7. Can a Composite Alarm directly perform an EC2 stop action?

### Answers

<details>
<summary>Click to reveal answers</summary>

1. CloudWatch Alarm.
2. Composite Alarm.
3. System status check.
4. Manually changes the alarm state for testing.
5. They are not retroactively processed.
6. `INSUFFICIENT_DATA`.
7. No. Composite Alarms cannot directly perform EC2 stop or Auto Scaling actions.

</details>

---

## 10. Final Exam Takeaways

- CloudWatch Alarms monitor metrics and trigger actions based on configured conditions.
- Remember all three alarm states.
- Understand the difference between Period, Evaluation Periods, and Datapoints to Alarm.
- Composite Alarms combine underlying alarm states using `AND`, `OR`, and `NOT`.
- Composite Alarms help reduce alarm noise.
- Know the difference between EC2 Instance, System, and Attached EBS status checks.
- EC2 recovery is particularly relevant to eligible system status check failures.
- Metric Filters connect CloudWatch Logs to CloudWatch Metrics and Alarms.
- `set-alarm-state` is useful for testing alarm actions without waiting for a real threshold breach.

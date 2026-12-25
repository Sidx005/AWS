# **CloudWatch Metric Filter – NGINX HTTP 400 Errors**

## **1. Objective**

Create a CloudWatch Metric Filter to detect **HTTP 400 errors** in NGINX access logs and trigger an alarm when errors exceed a specified threshold.

## **2. Implementation Steps**

1. Open CloudWatch → Log Groups.
2. Select the NGINX access log group.
3. Create a Metric Filter.
4. Enter filter pattern: `400`.
5. Test the pattern against existing logs.
   - Example: 14 matches out of 50 log events.
6. Configure the metric:

| Setting       | Value               |
| ------------- | ------------------- |
| Filter Name   | MetricFilter400Code |
| Namespace     | MetricFilters       |
| Metric Name   | MyDemoFilter        |
| Metric Value  | 1                   |
| Default Value | 0                   |

## **3. Important: Metric Filters Are Not Retroactive**

Important exam point

Metric Filters only process **new incoming log events after their creation**.

- Existing historical logs are not automatically processed.
- Metrics are generated when new matching log events arrive.
- Therefore, the initial metric graph may be empty.

In the lecture, the instructor restarted the Elastic Beanstalk application servers and triggered new requests to generate fresh logs.

## **4. Create CloudWatch Alarm**

Once the custom metric is available:

1. Navigate to CloudWatch → Metrics.
2. Open the custom namespace `MetricFilters`.
3. Select `MyDemoFilter`.
4. Choose Create Alarm.
5. Configure the threshold.

Example configuration:

| Setting        | Value                 |
| -------------- | --------------------- |
| Metric         | MyDemoFilter          |
| Threshold Type | Static                |
| Condition      | Greater than 50       |
| Alarm Name     | DemoMetricFilterAlarm |
| Notification   | Existing SNS Topic    |

The alarm monitors the metric and triggers when the configured threshold is breached.

*Note: The evaluation period and statistic also matter. A threshold of 50 alone does not define how many errors must occur or over what time period.*

## **5. Complete Architecture**

**NGINX Access Logs**

HTTP 400 responses

**CloudWatch Logs**

**Metric Filter**

Matches HTTP 400 events

**Custom CloudWatch Metric**

Namespace: MetricFilters

**CloudWatch Alarm**

**Amazon SNS Notification**

## **6. AWS DevOps Exam Takeaways**

| Concept               | Remember                                                                        |
| --------------------- | ------------------------------------------------------------------------------- |
| Filter pattern        | Identifies specific log events                                                  |
| `400`                 | Matches log events containing 400                                               |
| Metric value = 1      | Publishes 1 for each match                                                      |
| Default value = 0     | Used when no matching event occurs in a reporting period with incoming log data |
| Namespace             | Groups custom metrics                                                           |
| Retroactive filtering | Not supported                                                                   |
| CloudWatch Alarm      | Monitors the generated metric                                                   |
| SNS                   | Sends alarm notifications                                                       |

**Key takeaway:** You can convert application log patterns (such as HTTP 400 errors) into CloudWatch Metrics and use those metrics to trigger automated alerts through CloudWatch Alarms and SNS.


# Metrics Filter

### Cloud Watch Logs
<img width="688" height="348" alt="image" src="https://github.com/user-attachments/assets/a2cda125-9178-45fb-94f0-27010c52eecb" />

### Metric Filter on Log Streams

<img width="680" height="360" alt="image" src="https://github.com/user-attachments/assets/b85286e6-9db9-4cd8-90ac-f0be5006609a" />

<img width="650" height="182" alt="image" src="https://github.com/user-attachments/assets/972a06eb-2792-4de4-9b9b-c5be8467d14a" />

<img width="709" height="354" alt="image" src="https://github.com/user-attachments/assets/820e0860-bbb5-44f4-9fa0-f03313550c51" />

## Filters and Patterns
<img width="704" height="372" alt="image" src="https://github.com/user-attachments/assets/659391d5-2f5a-479a-bf30-6c951cc92843" />

<img width="565" height="369" alt="image" src="https://github.com/user-attachments/assets/b775afda-535f-4af0-a2a5-55969071312b" />


## Assign Metric

<img width="623" height="410" alt="image" src="https://github.com/user-attachments/assets/77a63fd8-2dd6-4efa-a718-273513330ea6" />


<img width="534" height="361" alt="image" src="https://github.com/user-attachments/assets/1e18db87-9cb3-46fa-839f-315ff69e3513" />


<img width="691" height="360" alt="image" src="https://github.com/user-attachments/assets/72ce7511-6156-4653-8b82-7c906d3b646a" />


<img width="664" height="352" alt="image" src="https://github.com/user-attachments/assets/e3adaae6-081b-4e01-abd8-c04f8b9a118c" />


<img width="721" height="371" alt="image" src="https://github.com/user-attachments/assets/1e53272d-5ddc-4234-b7ec-86b4d306eb57" />

<img width="686" height="323" alt="image" src="https://github.com/user-attachments/assets/852c547d-1194-498b-ac9b-4f691205f413" />



## Beanstalk environment

<img width="690" height="357" alt="image" src="https://github.com/user-attachments/assets/38a5e0ec-ab7f-42cc-bebb-589e7fbba8c9" />

<img width="586" height="327" alt="image" src="https://github.com/user-attachments/assets/d4b85878-c2f5-458b-b84a-eee09e4afc23" />

<img width="413" height="272" alt="image" src="https://github.com/user-attachments/assets/f33be554-c794-4268-b3ae-ef60990733e1" />

<img width="1344" height="765" alt="image" src="https://github.com/user-attachments/assets/60b38a8c-ac0d-4246-95ed-ac72d1a310bc" />



## Viewing the Metrics

<img width="723" height="404" alt="image" src="https://github.com/user-attachments/assets/5814462e-f475-4f75-ae08-9c161937a87e" />

<img width="687" height="363" alt="image" src="https://github.com/user-attachments/assets/36797740-b0ff-4e05-a19d-3dff131a1d98" />


<img width="551" height="304" alt="image" src="https://github.com/user-attachments/assets/64428ef8-fd96-413f-b60d-52fab9c78876" />

<img width="592" height="333" alt="image" src="https://github.com/user-attachments/assets/8f4a0fe3-c134-4201-9c79-cc9b503918dc" />


<img width="586" height="327" alt="image" src="https://github.com/user-attachments/assets/1144d72a-e913-4777-8cb9-8e0f232b07d4" />

<img width="660" height="291" alt="image" src="https://github.com/user-attachments/assets/16b7208a-22fa-4329-b0e4-7e7758b532d1" />

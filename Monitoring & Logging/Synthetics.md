# **AWS CloudWatch Synthetics Canaries – Short Notes (DOP-C02)**

## **1. What is Synthetics Canary?**

CloudWatch Synthetics runs configurable scripts called **Canaries** to monitor websites, APIs, URLs, and application workflows.

Canaries simulate real customer actions to detect failures before customers experience them.

**Example:** Open product page → Add to Cart → Checkout → Verify payment workflow.

## **2. Key Features**

- Monitor application and API availability.
- Measure endpoint response time and latency.
- Simulate customer interactions.
- Capture screenshots and HTTP Archive (HAR) files.
- Run once or on a recurring schedule.
- Detect application failures proactively.

## **3. Configuration**

- Supported scripting languages: **Node.js and Python**.
- Browser-based testing uses a headless Google Chrome environment.
- Canaries can execute on a scheduled basis.

## **4. Canary Blueprints**

| Blueprint            | Purpose                                                 |
| -------------------- | ------------------------------------------------------- |
| Heartbeat Monitor    | Checks URL availability and captures screenshots.       |
| API Canary           | Tests REST API read/write operations.                   |
| Broken Link Checker  | Identifies broken website links.                        |
| Visual Monitoring    | Compares current screenshots with baseline screenshots. |
| Canary Recorder      | Records browser actions and generates scripts.          |
| GUI Workflow Builder | Creates browser-based workflows, e.g. login validation. |

## **5. Architecture: Automated Failover**

Example: Application in `us-east-1`, backup in `us-west-2`.

<img width="938" height="1484" alt="image" src="https://github.com/user-attachments/assets/92b49eaa-2cd5-4dd6-8aae-d13259236754" />


## **6. Synthetics vs CloudWatch Alarms**

| Synthetics Canary                      | CloudWatch Alarm                   |
| -------------------------------------- | ---------------------------------- |
| Executes application tests.            | Monitors metrics and thresholds.   |
| Simulates customer actions.            | Detects configured conditions.     |
| Checks functionality and availability. | Triggers notifications or actions. |

## **7. DOP-C02 Exam Takeaways**

- Canaries simulate real customer interactions.
- Supports Node.js and Python.
- Uses headless Chrome for browser testing.
- Supports scheduled execution.
- Heartbeat = URL availability.
- API Canary = REST API testing.
- Broken Link Checker = broken links.
- Visual Monitoring = screenshot comparison.
- Canary Recorder = records browser actions.
- GUI Workflow Builder = browser workflow testing.
- Canaries can work with CloudWatch Alarms, Lambda, and Route 53 for automated remediation.

**Remember:** Synthetics Canaries proactively test applications; CloudWatch Alarms monitor conditions and trigger actions.
<img width="484" height="292" alt="image" src="https://github.com/user-attachments/assets/4b037eef-8bc9-4f95-b27d-8bbc0770691c" />

<img width="486" height="261" alt="image" src="https://github.com/user-attachments/assets/1353bb9d-5db5-4185-a11e-e74de9dbc3ad" />

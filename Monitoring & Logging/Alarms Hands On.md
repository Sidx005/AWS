# 1. Launch an EC2 Instance

<img width="509" height="243" alt="image" src="https://github.com/user-attachments/assets/12d799ae-64d9-4f4a-b1bc-0e20c7affa09" />
<img width="581" height="255" alt="image" src="https://github.com/user-attachments/assets/e2c7f18d-4a77-4f04-95de-14063f48c970" />


# 2. Create alarm
<img width="523" height="273" alt="image" src="https://github.com/user-attachments/assets/f9953c87-803b-4ad4-a7a7-66ecf81f5a45" />

<img width="479" height="275" alt="image" src="https://github.com/user-attachments/assets/048458ec-e983-4b18-aec6-fc883bf6c7a8" />

<img width="439" height="145" alt="image" src="https://github.com/user-attachments/assets/c64600e3-06ea-42fc-96f5-aa851f74d760" />

<img width="563" height="258" alt="image" src="https://github.com/user-attachments/assets/fa4f4aaf-cb41-4dcc-a6c5-6207869c587d" />

<img width="441" height="278" alt="image" src="https://github.com/user-attachments/assets/3c0a35d1-1288-4e5b-b886-1a22c808980a" />

<img width="701" height="376" alt="image" src="https://github.com/user-attachments/assets/d21dc435-de22-43dc-a2e8-1cef22e7cb9d" />

<img width="598" height="453" alt="image" src="https://github.com/user-attachments/assets/893c7798-675e-4cf9-b1ad-f49280e43868" />

<img width="535" height="278" alt="image" src="https://github.com/user-attachments/assets/a2b4d070-e200-4dcd-b64f-c31b6d5beb91" />

# 3. Find CPU utilization
<img width="428" height="260" alt="image" src="https://github.com/user-attachments/assets/df2271fe-5c42-4e49-92cf-25fac84d1f1f" />


# 4. Setting metrics parameters
<img width="578" height="354" alt="image" src="https://github.com/user-attachments/assets/fda08bf4-4447-4b88-9f89-e76193f84203" />

<img width="432" height="323" alt="image" src="https://github.com/user-attachments/assets/26e623c9-bd07-42fd-806f-fa1aef044a36" />

<img width="482" height="397" alt="image" src="https://github.com/user-attachments/assets/a48e7851-2d2c-4b3d-8f75-e2ca6c58afc6" />

# EC2 Action

<img width="406" height="259" alt="image" src="https://github.com/user-attachments/assets/1f8771b5-b9d8-4ae9-8fa4-0a1c5d9d8c5e" />

<img width="487" height="290" alt="image" src="https://github.com/user-attachments/assets/98817e0e-ec9e-4722-a166-6c63b00d12da" />


<img width="524" height="295" alt="image" src="https://github.com/user-attachments/assets/69d192cf-7a9f-4f45-90a5-3094e28bb4e6" />

<img width="532" height="355" alt="image" src="https://github.com/user-attachments/assets/c6a7ab96-4c5d-43ae-a509-8d5a64c4febd" />


# Set Alarm State

<img width="488" height="326" alt="image" src="https://github.com/user-attachments/assets/35222d8f-9f15-4fdb-8cf5-fb5eb8cbd006" />
<img width="473" height="192" alt="image" src="https://github.com/user-attachments/assets/a7d3f894-6df0-4159-b20d-f77c6cef8409" />


# Verfication in alarm state

<img width="491" height="253" alt="image" src="https://github.com/user-attachments/assets/8046c2a7-543d-4df4-a458-05938993e92d" />


<img width="547" height="382" alt="image" src="https://github.com/user-attachments/assets/6a3c05ca-1c3d-46ad-9e4b-f4dac2262fd8" />


# **AWS CloudWatch Alarms – Hands-on: Create an EC2 CPU Alarm (DOP-C02)**

This practical demonstrates how to create a CloudWatch Alarm that automatically terminates an EC2 instance when CPU utilization remains above a specified threshold.

## **1. Objective**

Create an EC2 instance and configure a CloudWatch Alarm with the following condition:

| Configuration       | Value                           |
| ------------------- | ------------------------------- |
| EC2 instance type   | `t2.micro`                      |
| Metric              | `CPUUtilization`                |
| Threshold           | Greater than 95%                |
| Statistic           | Average                         |
| Period              | 5 minutes                       |
| Evaluation periods  | 3                               |
| Datapoints to alarm | 3                               |
| Alarm condition     | 3 out of 3 datapoints breaching |
| Alarm action        | Terminate EC2 instance          |

**Expected behaviour:** If CPU utilization remains above 95% for three consecutive 5-minute evaluation periods, the alarm enters ALARM state and terminates the EC2 instance.

## **2. Step 1 – Launch an EC2 Instance**

1. Open the AWS Management Console.
2. Navigate to **EC2 → Instances**.
3. Click **Launch Instance**.
4. Select an Amazon Machine Image (AMI).
5. Choose instance type `t2.micro`.
6. Configure the required settings.
7. Click **Launch Instance**.

The instance is now available for CloudWatch monitoring.

## **3. Step 2 – Select the CloudWatch Metric**

Navigate to:

**CloudWatch → Alarms → Create Alarm → Select Metric**

Find the EC2 instance using its Instance ID.

Select:

```
EC2 → Per-Instance Metrics → CPUUtilization
```

### **Important: Metric availability**

The instructor observes that it takes approximately five minutes for the instance metrics to appear.

This is because EC2 basic monitoring publishes metrics at 5-minute intervals.

| Monitoring Type     | Metric Publishing Interval |
| ------------------- | -------------------------- |
| Basic monitoring    | 5 minutes                  |
| Detailed monitoring | 1 minute                   |

> **Remember:** Basic monitoring is enabled by default for EC2. Detailed monitoring is an additional option.

## **4. Step 3 – Configure the Alarm Condition**

After selecting `CPUUtilization`, configure the metric evaluation.

| Setting             | Selected Value   |
| ------------------- | ---------------- |
| Metric              | `CPUUtilization` |
| Statistic           | Average          |
| Period              | 5 minutes        |
| Threshold type      | Static           |
| Condition           | Greater than     |
| Threshold value     | 95%              |
| Evaluation periods  | 3                |
| Datapoints to alarm | 3                |

### **Understanding 3 out of 3**

The configuration means that all three evaluated datapoints must breach the threshold.

Each datapoint represents a 5-minute period.

Therefore:

\\[ 3 \times 5 = 15 \text{ minutes} \\]

CPU utilization must remain above 95% across all three evaluation periods for the alarm to enter ALARM state.

### **Alarm Evaluation Diagram**

\#chatgpt-mermaid-\_r_3hq\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_3hq\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3hq\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3hq\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_3hq\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_3hq\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_3hq\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_3hq\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_3hq\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_3hq\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3hq\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3hq\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_3hq\_ p{margin:0;}#chatgpt-mermaid-\_r_3hq\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_3hq\_ .label text,#chatgpt-mermaid-\_r_3hq\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .node rect,#chatgpt-mermaid-\_r_3hq\_ .node circle,#chatgpt-mermaid-\_r_3hq\_ .node ellipse,#chatgpt-mermaid-\_r_3hq\_ .node polygon,#chatgpt-mermaid-\_r_3hq\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .rough-node .label text,#chatgpt-mermaid-\_r_3hq\_ .node .label text,#chatgpt-mermaid-\_r_3hq\_ .image-shape .label,#chatgpt-mermaid-\_r_3hq\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_3hq\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .rough-node .label,#chatgpt-mermaid-\_r_3hq\_ .node .label,#chatgpt-mermaid-\_r_3hq\_ .image-shape .label,#chatgpt-mermaid-\_r_3hq\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_3hq\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_3hq\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3hq\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3hq\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_3hq\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3hq\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3hq\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3hq\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_3hq\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_3hq\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3hq\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_3hq\_ .icon-shape,#chatgpt-mermaid-\_r_3hq\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3hq\_ .icon-shape p,#chatgpt-mermaid-\_r_3hq\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_3hq\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_3hq\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3hq\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_3hq\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_3hq\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_3hq\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_3hq\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_3hq\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_3hq\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3hq\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_3hq\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3hq\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3hq\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3hq\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_3hq\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_3hq\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .node rect,#chatgpt-mermaid-\_r_3hq\_ .node circle,#chatgpt-mermaid-\_r_3hq\_ .node ellipse,#chatgpt-mermaid-\_r_3hq\_ .node polygon,#chatgpt-mermaid-\_r_3hq\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_3hq\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_3hq\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_3hq\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_3hq\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3hq\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}CloudWatch evaluatesCPUUtilizationDatapoint 1: 5 minutesDatapoint 2: 5 minutesDatapoint 3: 5 minutesAll 3 datapoints 95%?ALARM StateDoes not meet 3 out of 3conditionExecute EC2 TerminationActionYesNo

## **5. Step 4 – Configure the Alarm Action**

CloudWatch provides several possible alarm actions:

- SNS notification
- Auto Scaling action
- EC2 action
- Systems Manager-related action, where supported

In this demonstration, select:

```
EC2 Action → Terminate this instance
```

The intended behaviour is:

**When the alarm enters ALARM state → Terminate the EC2 instance.**

### **Complete Architecture**

\#chatgpt-mermaid-\_r_3i5\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_3i5\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3i5\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3i5\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_3i5\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_3i5\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_3i5\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_3i5\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_3i5\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_3i5\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3i5\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3i5\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_3i5\_ p{margin:0;}#chatgpt-mermaid-\_r_3i5\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_3i5\_ .label text,#chatgpt-mermaid-\_r_3i5\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .node rect,#chatgpt-mermaid-\_r_3i5\_ .node circle,#chatgpt-mermaid-\_r_3i5\_ .node ellipse,#chatgpt-mermaid-\_r_3i5\_ .node polygon,#chatgpt-mermaid-\_r_3i5\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .rough-node .label text,#chatgpt-mermaid-\_r_3i5\_ .node .label text,#chatgpt-mermaid-\_r_3i5\_ .image-shape .label,#chatgpt-mermaid-\_r_3i5\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_3i5\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .rough-node .label,#chatgpt-mermaid-\_r_3i5\_ .node .label,#chatgpt-mermaid-\_r_3i5\_ .image-shape .label,#chatgpt-mermaid-\_r_3i5\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_3i5\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_3i5\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3i5\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3i5\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_3i5\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3i5\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3i5\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3i5\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_3i5\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_3i5\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3i5\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_3i5\_ .icon-shape,#chatgpt-mermaid-\_r_3i5\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3i5\_ .icon-shape p,#chatgpt-mermaid-\_r_3i5\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_3i5\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_3i5\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3i5\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_3i5\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_3i5\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_3i5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_3i5\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_3i5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_3i5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3i5\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_3i5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3i5\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3i5\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3i5\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_3i5\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_3i5\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .node rect,#chatgpt-mermaid-\_r_3i5\_ .node circle,#chatgpt-mermaid-\_r_3i5\_ .node ellipse,#chatgpt-mermaid-\_r_3i5\_ .node polygon,#chatgpt-mermaid-\_r_3i5\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_3i5\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_3i5\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_3i5\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_3i5\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3i5\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}EC2 Instance: t2.microCPUUtilization MetricCloudWatch AlarmCPU 95%?ALARM StateEC2 Termination ActionInstance Terminated3 out of 3 datapoints

## **6. Step 5 – Create the Alarm**

Provide the alarm details:

| Field       | Example                                   |
| ----------- | ----------------------------------------- |
| Alarm name  | `Terminate-EC2-On-High-CPU`               |
| Description | Terminate EC2 when CPU remains above 95%. |

Review the configuration and create the alarm.

Initially, the alarm may show:

```
INSUFFICIENT_DATA
```

This is expected because CloudWatch needs sufficient metric datapoints to evaluate the configured condition.

## **7. Step 6 – Test the Alarm Using AWS CLI**

Instead of generating 15 minutes of high CPU utilization, the instructor manually changes the alarm state using the AWS CLI.

### **Command**

```
aws cloudwatch set-alarm-state \
  --alarm-name "Terminate-EC2-On-High-CPU" \
  --state-value ALARM \
  --state-reason "Testing EC2 termination action"
```

### **Parameters explained**

| Parameter        | Purpose                                              |
| ---------------- | ---------------------------------------------------- |
| `--alarm-name`   | Name of the CloudWatch Alarm.                        |
| `--state-value`  | State to which the alarm should be manually changed. |
| `--state-reason` | Explanation for the state change.                    |

### **What happens after execution?**

1. CloudWatch Alarm is manually changed to ALARM.
2. The configured alarm action is executed.
3. EC2 receives the termination action.
4. The EC2 instance begins shutting down and eventually reaches the terminated state.

### **Testing Workflow**

EC2 InstanceCloudWatch AlarmAWS CLIUserEC2 InstanceCloudWatch AlarmAWS CLIUser#chatgpt-mermaid-\_r_3ir\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_3ir\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3ir\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3ir\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_3ir\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3ir\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_3ir\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_3ir\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_3ir\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_3ir\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_3ir\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_3ir\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3ir\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3ir\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_3ir\_ p{margin:0;}#chatgpt-mermaid-\_r_3ir\_ .actor{stroke:rgb(31, 78, 148);fill:rgb(9, 23, 44);stroke-width:1;}#chatgpt-mermaid-\_r_3ir\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ rect.note[data-look="neo"]{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ text.actor>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_3ir\_ .actor-line{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3ir\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_3ir\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_3ir\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_3ir\_ [id$="-arrowhead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_3ir\_ .sequenceNumber{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3ir\_ [id$="-sequencenumber"]{fill:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_3ir\_ [id$="-crosshead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_3ir\_ .messageText{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_3ir\_ .labelBox{stroke:rgba(255, 255, 255, 0.15);fill:rgb(0, 0, 0);filter:none;}#chatgpt-mermaid-\_r_3ir\_ .labelText,#chatgpt-mermaid-\_r_3ir\_ .labelText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_3ir\_ .loopText,#chatgpt-mermaid-\_r_3ir\_ .loopText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_3ir\_ .sectionTitle,#chatgpt-mermaid-\_r_3ir\_ .sectionTitle>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_3ir\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(255, 255, 255, 0.15);fill:rgba(255, 255, 255, 0.15);}#chatgpt-mermaid-\_r_3ir\_ .note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_3ir\_ .noteText,#chatgpt-mermaid-\_r_3ir\_ .noteText>tspan{fill:rgb(237, 237, 237);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_3ir\_ .activation0{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_3ir\_ .activation1{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_3ir\_ .activation2{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_3ir\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_3ir\_ .actorPopupMenuPanel{position:absolute;fill:rgb(9, 23, 44);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_3ir\_ .actor-man circle,#chatgpt-mermaid-\_r_3ir\_ line{fill:rgb(9, 23, 44);stroke-width:2px;}#chatgpt-mermaid-\_r_3ir\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_3ir\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_3ir\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_3ir\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_3ir\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_3ir\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_3ir\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3ir\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}set-alarm-stateSet state to ALARMExecute configured actionTerminate instanceInstance termination begins

## **8. Step 7 – Verify Alarm History**

Navigate to:

**CloudWatch → Alarms → Select Alarm → History**

The instructor observes two important events:

1. Alarm state changed from `OK` to `ALARM`.
2. The configured termination action was successfully executed.

Next, navigate to:

**EC2 → Instances**

Refresh the instance list and observe its state transition:

```
Running → Shutting-down → Terminated
```

This confirms that the alarm action was successfully executed.

## **9. Important Exam Concepts and Practical Learnings**

| Concept             | Key Takeaway                                                                |
| ------------------- | --------------------------------------------------------------------------- |
| Basic monitoring    | EC2 metrics published every 5 minutes.                                      |
| Detailed monitoring | EC2 metrics published every 1 minute.                                       |
| CPUUtilization      | EC2 metric used to monitor CPU usage.                                       |
| Average             | Aggregates metric values over the configured period.                        |
| Static threshold    | Uses a predefined threshold such as 95%.                                    |
| Anomaly detection   | Uses an expected metric behaviour model rather than only a fixed threshold. |
| 3 out of 3          | All three evaluated datapoints must breach the threshold.                   |
| Period              | Duration of each metric datapoint evaluation period.                        |
| `set-alarm-state`   | Manually changes alarm state for testing.                                   |
| Alarm History       | Shows state transitions and alarm action execution.                         |

### **Important distinction: Manual state change vs actual metric breach**

The `set-alarm-state` command does not:

- Increase CPU utilization.
- Modify metric datapoints.
- Simulate an actual CPU threshold breach.

It manually changes the alarm state to test configured alarm actions.

The next normal evaluation can change the alarm state again.

**Practical warning:** In this demonstration, the action terminates the EC2 instance. Do not test this against a production or important instance. Use a disposable test instance and verify that the termination action is configured correctly.

## **10. Final Revision**

The entire practical can be remembered as:

```
Launch EC2 Instance
        ↓
Select CPUUtilization Metric
        ↓
Configure CloudWatch Alarm
        ↓
Set Threshold > 95%
        ↓
Configure 3 out of 3 datapoints
        ↓
Choose EC2 Termination Action
        ↓
Create Alarm
        ↓
Test using set-alarm-state
        ↓
Verify Alarm History
        ↓
EC2 Instance Terminated
```

**DOP-C02 takeaway:** Understand how CloudWatch metric selection, threshold configuration, evaluation periods, alarm actions, CLI testing, and alarm history work together. This is a useful practical scenario for automated infrastructure remediation.

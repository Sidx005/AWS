# **Day 498 – AWS Systems Manager: Patch Manager (Hands-on)**

## **1. What is Patch Manager?**

- A feature of AWS Systems Manager (SSM).
- Used to scan and install OS patches on EC2 instances and on-premises servers.
- Provides centralized patch management.
- Reduces manual effort when managing multiple servers.

## **2. Prerequisites**

Before using Patch Manager:

- EC2 instances or on-premises servers must be registered as **SSM Managed Nodes**.
- SSM Agent must be installed and running.
- Required IAM permissions must be configured.
- Instances must be accessible to Systems Manager.

**Important:** If an EC2 instance is not listed under Managed Nodes, you cannot use Patch Manager to manage it.

## **3. Patch Manager – Two Main Operations**

| Operation        | What it does                                                               |
| ---------------- | -------------------------------------------------------------------------- |
| Scan             | Scans instances for missing or required patches. Does not install patches. |
| Scan and Install | Scans instances and installs approved missing patches.                     |

## **4. Patch Now – Hands-on Workflow**

1. Open AWS Systems Manager.
2. Navigate to Patch Manager.
3. Select the correct AWS Region.
4. Click **Start with an overview**.
5. Click **Patch Now**.
6. Select the operation:
   - Scan
   - Scan and Install
7. Select target instances.

## **5. Instance Selection**

| Option             | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| All Instances      | Scans or patches all eligible managed instances  |
| Specific Instances | Manually select which instances to scan or patch |

Example:

- Region: Mumbai (`ap-south-1`)
- EC2 instances: 2
- Selection: All Instances
- Result: Both managed instances are scanned.

## **6. Patch Execution Reports**

Patch execution information can be accessed through:

- Patch Manager: View execution status and patch compliance details.
- Amazon S3: Store reports by configuring an S3 bucket.
- CloudTrail: Track relevant AWS API activity associated with the operation.

## **7. Patch Now Execution Flow**

**SSM Managed Nodes**

**Open Patch Manager → Patch Now**

**Select Scan or Scan and Install**

**Select All Instances or Specific Instances**

**Execute Patch Operation**

**View Execution Status and Reports**

## **8. Important for DOP-C02**

| Concept          | Remember                                   |
| ---------------- | ------------------------------------------ |
| Patch Manager    | Centralized OS patch management            |
| SSM Agent        | Enables communication with Systems Manager |
| Managed Nodes    | Required targets for patch operations      |
| Scan             | Identifies missing patches                 |
| Scan and Install | Installs approved missing patches          |
| Patch Now        | Manual patch operation                     |
| Patch Policy     | Automates patch operations                 |
| S3               | Optional report storage                    |

**Exam tip:** Understand the difference between Patch Now and Patch Policy:

- **Patch Now:** Manually initiate a patch operation immediately.
- **Patch Policy:** Define an automated patching schedule and configuration.
  
<img width="141" height="65" alt="image" src="https://github.com/user-attachments/assets/cbfea22e-95f6-4e15-8b80-4115ea76dba2" />

<img width="624" height="276" alt="image" src="https://github.com/user-attachments/assets/1f2fa94a-14db-49f7-9b8b-c40a229f9878" />

<img width="588" height="196" alt="image" src="https://github.com/user-attachments/assets/d29868de-819d-44be-91e8-7c14abbf8844" />

<img width="628" height="163" alt="image" src="https://github.com/user-attachments/assets/06be3dd6-8e64-40d9-89a1-6d5c3476eb98" />

## Select Region compatible with Patch Instances (eg: Mumbai)

<img width="637" height="191" alt="image" src="https://github.com/user-attachments/assets/2a7cb037-dca2-4b98-94c0-7cf9941f8fce" />

<img width="615" height="162" alt="image" src="https://github.com/user-attachments/assets/0a413358-1369-416e-9197-42e9b4730d3a" />

## Click on Patch Now

<img width="472" height="238" alt="image" src="https://github.com/user-attachments/assets/be83a331-42a3-4139-b358-32ba6450100a" />

<img width="377" height="266" alt="image" src="https://github.com/user-attachments/assets/e5a52cf6-d715-4f70-a990-c7781472e67e" />

**Note:** EC2 Instnce smust be  a part of managed nodes then only you can use Patch Manager

<img width="377" height="266" alt="image" src="https://github.com/user-attachments/assets/62dab1b7-347f-418c-8545-6214697f99e5" />

<img width="430" height="248" alt="image" src="https://github.com/user-attachments/assets/5eb97e0e-505e-484b-9f17-6b8f0bdb1ebf" />

<img width="426" height="254" alt="image" src="https://github.com/user-attachments/assets/3c7a600a-16ac-4408-ad29-4eb6e4f6d234" />

## Instances to patch & Scan

<img width="377" height="278" alt="image" src="https://github.com/user-attachments/assets/b0fd0aa5-8eb1-4399-bef8-a916409097df" />

## Patch Manager Scanning
<img width="404" height="281" alt="image" src="https://github.com/user-attachments/assets/8c6d0040-b306-4da3-85b1-fc9945e632cb" />

## Successful Patch

<img width="460" height="355" alt="image" src="https://github.com/user-attachments/assets/7f871a49-7c73-417f-8775-0c15af37cd01" />



# **AWS Systems Manager – Patch Policies**

## **1. What is a Patch Policy?**

A Patch Policy automates the scanning and installation of OS patches across EC2 instances and managed nodes.

**Why do we need it?**

- Patch Now is a manual process.
- Patch Policies automate scanning and patch installation.
- Useful when managing multiple EC2 instances or servers.

A Patch Policy defines:

1. Which servers should be patched?
2. When should scanning happen?
3. When should patches be installed?
4. Which Patch Baseline should be used?
5. Should servers reboot after patching?

**Remember:**

- Patch Policy = When and how to patch.
- Patch Baseline = Which patches to install.

## **2. Scan and Install Schedule**

When creating a Patch Policy, you can choose:

| Option           | Purpose                                              |
| ---------------- | ---------------------------------------------------- |
| Scan             | Automatically scan managed nodes for missing patches |
| Scan and Install | Scan and automatically install approved patches      |

**Scheduling options:**

- Recommended default schedule.
- Custom schedule using daily frequency or Cron expression.

According to the lecture:

| Operation        | Default Schedule                  |
| ---------------- | --------------------------------- |
| Scan             | 1 AM UTC                          |
| Scan and Install | Scan at 1 AM, Install at 2 AM UTC |

## **3. Patch Baseline**

A Patch Baseline defines which patches are approved or rejected for installation.

Example:

| Patch Category             | Decision |
| -------------------------- | -------- |
| Critical Security Updates  | Approved |
| Important Security Updates | Approved |
| Bug Fixes                  | Rejected |
| Feature Updates            | Rejected |

You have two options:

- **AWS Recommended Baseline:** Uses AWS-recommended patch approval rules for supported operating systems.
- **Custom Patch Baseline:** Create your own rules to control which patches get installed.

You can create custom baselines for specific operating systems, such as Amazon Linux 2023.

**Remember:** Patch Baseline = Rules that decide which updates should be installed.

## **4. Patch Logging – Amazon S3**

You can optionally store patch execution logs in an S3 bucket.

Logs help identify:

- Which patches were installed.
- Whether patching was successful or failed.
- Error details.
- Troubleshooting information.

S3 logging is optional. You can still access patch execution information through Patch Manager.

## **5. Target Selection**

Defines which managed nodes should be included in the Patch Policy.

| Target Selection  | Purpose                                |
| ----------------- | -------------------------------------- |
| All Managed Nodes | Targets all eligible managed nodes     |
| Manual Selection  | Select specific EC2 instances          |
| Resource Groups   | Target instances using resource groups |
| Tags              | Select instances based on tags         |

You can also specify the AWS Region in which the target instances exist.

Example: If you have two managed EC2 instances in `ap-south-1` and select All Managed Nodes, both can be targeted.

## **6. Rate Control**

Rate Control determines how many managed nodes are processed simultaneously and when the operation should stop because of failures.

It has two important settings:

**A. Concurrency**

Controls how many instances can be processed at the same time.

Example:

- Total instances: 100
- Concurrency: 10%
- Up to 10 instances are processed simultaneously.

You can specify concurrency using:

- Percentage
- Number of nodes

**B. Error Threshold**

Defines how many failures are allowed before Patch Manager stops the operation.

Example:

- Total instances: 100
- Error threshold: 2%
- If failures exceed the configured threshold, the operation stops.

## **7. Instance Profile**

An Instance Profile is a container for an IAM role attached to an EC2 instance.

Why is it required?

- EC2 instances need permissions to communicate with Systems Manager.
- The IAM role provides the required permissions.
- Without the required permissions, Systems Manager operations might not work.

**Quick Setup integration:**

When configuring the Patch Policy, you can enable automatic instance profile configuration.

According to the lecture:

- If an instance doesn't have the required IAM role, Quick Setup can create and attach the required instance profile.
- If a role already exists, Quick Setup can add the required permissions.

## **8. Complete Patch Policy Workflow**

**Create Patch Policy**

**Choose Scan or Scan and Install Schedule**

**Select Patch Baseline**

**Configure S3 Logging (Optional)**

**Select Target Managed Nodes**

**Configure Rate Control**

**Configure Instance Profile and Deploy**

## **9. Important for AWS DOP-C02**

| Concept          | Remember                             |
| ---------------- | ------------------------------------ |
| Patch Policy     | Automates patching                   |
| Patch Baseline   | Defines approved/rejected patches    |
| Scan             | Identifies missing patches           |
| Scan and Install | Scans and installs approved patches  |
| S3               | Optional patch execution log storage |
| Targets          | Selects managed nodes                |
| Concurrency      | Controls simultaneous processing     |
| Error Threshold  | Controls failure tolerance           |
| Instance Profile | Provides IAM permissions to EC2      |
| Cron Expression  | Custom scheduling                    |

Most important exam distinction

- **Patch Policy:** When and where patching happens.
- **Patch Baseline:** What gets patched.
- **Rate Control:** How many instances are patched simultaneously and how many failures are tolerated.

These three concepts are particularly important to understand for scenario-based DOP-C02 questions.

<img width="522" height="294" alt="image" src="https://github.com/user-attachments/assets/d8fe46d2-e830-4bc8-ae30-2e34dcfa58bb" />

<img width="619" height="349" alt="image" src="https://github.com/user-attachments/assets/c802c9e4-ae3b-4b78-8e11-bf8e9c0480a7" />

<img width="564" height="367" alt="image" src="https://github.com/user-attachments/assets/5e7f9e43-e22b-4045-bc3e-0c6982766248" />

<img width="424" height="300" alt="image" src="https://github.com/user-attachments/assets/bd6051b0-8862-4927-8697-af664fc15de5" />

<img width="411" height="281" alt="image" src="https://github.com/user-attachments/assets/943b97ab-9cd5-4d6e-8f8a-49c964cfb7d5" />

<img width="384" height="236" alt="image" src="https://github.com/user-attachments/assets/a4374894-8181-4156-84a5-722c57cc6ff6" />

## Patch Scan (Default)
<img width="417" height="194" alt="image" src="https://github.com/user-attachments/assets/122ea5c6-6e66-4d3c-8c34-f1c5ab086a06" />

## Scan and Install

<img width="481" height="213" alt="image" src="https://github.com/user-attachments/assets/b37307f4-9c1c-449e-92b4-3fbb1d7ecd2b" />

<img width="682" height="224" alt="image" src="https://github.com/user-attachments/assets/48537dd8-5eae-4a7d-81a1-44d8339732ae" />

## Patch Baseline

<img width="384" height="205" alt="image" src="https://github.com/user-attachments/assets/d8973821-72ea-4eab-b211-992686502e49" />

<img width="506" height="301" alt="image" src="https://github.com/user-attachments/assets/e21457a8-3399-486c-87a4-f9f102cc737f" />


<img width="464" height="298" alt="image" src="https://github.com/user-attachments/assets/c623f3a9-f234-48c5-a302-fd9853c7966f" />

### Create Patch BAseline

<img width="602" height="331" alt="image" src="https://github.com/user-attachments/assets/7782b416-a9ac-439f-8873-7ed613ab1a08" />

<img width="596" height="429" alt="image" src="https://github.com/user-attachments/assets/b9f25115-d8e7-4ed8-b0d6-2644fdf2bae4" />
<img width="402" height="280" alt="image" src="https://github.com/user-attachments/assets/799ab602-2a6a-46d2-9c45-d021fd8a56be" />


## Patching Log Storage

<img width="467" height="277" alt="image" src="https://github.com/user-attachments/assets/595e03f2-5b67-4a77-8875-a53f2d5a7a9f" />


<img width="546" height="307" alt="image" src="https://github.com/user-attachments/assets/eb3a16d9-f9c9-485d-a638-19ad567ba43a" />


## Target (Patches the avialble nodes by default)

<img width="445" height="271" alt="image" src="https://github.com/user-attachments/assets/e605a6bd-2b76-4822-94a8-cf10d18a96d0" />

Go for Manual if want to select only  a few nodes

<img width="456" height="261" alt="image" src="https://github.com/user-attachments/assets/1c828537-a459-4d02-9c50-8415ba7b7091" />

<img width="621" height="156" alt="image" src="https://github.com/user-attachments/assets/373f5424-3e28-45de-b748-f10a0f845719" />

## Rate control (Concurrency & Error Threshold)

<img width="362" height="224" alt="image" src="https://github.com/user-attachments/assets/31fa9fd6-2545-4bdb-a4b9-58b7f420958f" />

<img width="539" height="162" alt="image" src="https://github.com/user-attachments/assets/4fbfbd15-5afd-4a3b-8dcc-3a4747d51475" />

## Instance Profile Options

<img width="647" height="109" alt="image" src="https://github.com/user-attachments/assets/a6f0a173-5ab3-4770-a54f-349e86440069" />

<img width="385" height="202" alt="image" src="https://github.com/user-attachments/assets/f9025945-c93c-4583-89f3-91b3f032abd2" />


<img width="412" height="69" alt="image" src="https://github.com/user-attachments/assets/5f3129a0-c673-4d67-b5c7-d4ec28713ee5" />

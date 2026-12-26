# **Day 500 – AWS Systems Manager (SSM) Automation**

## **1. What is SSM Automation?**

**SSM Automation** simplifies maintenance, operational, and deployment tasks across EC2 instances and other AWS resources.

It allows you to perform higher-level actions without manually connecting to instances or writing scripts.

Examples:

- Restart EC2 instances.
- Create AMIs.
- Create EBS snapshots.
- Create RDS snapshots.
- Attach or detach EBS volumes.
- Attach IAM roles to EC2 instances.
- Manage Auto Scaling Group instances.

**Key distinction:**

| SSM Feature | Where it operates     | Purpose                                                                |
| ----------- | --------------------- | ---------------------------------------------------------------------- |
| Run Command | Inside EC2 instances  | Execute commands on the instance, such as shell commands or scripts.   |
| Automation  | Outside EC2 instances | Perform higher-level actions on EC2 instances and other AWS resources. |

## **2. Automation Runbooks**

An **Automation Runbook** is an SSM document whose document type is `Automation`.

It defines a sequence of actions that AWS Systems Manager executes on your behalf.

You can:

- Create your own automation runbooks.
- Use predefined runbooks provided by AWS.

Examples of AWS-provided runbooks include:

- `AWS-RestartEC2Instance`
- Runbooks for creating AMIs and EBS snapshots.
- Runbooks for instance management and remediation.

## **3. How can SSM Automation be triggered?**

SSM Automation can be triggered through several methods:

| Trigger                | Purpose                                                                 |
| ---------------------- | ----------------------------------------------------------------------- |
| AWS Console            | Manually execute an automation.                                         |
| AWS CLI                | Start an automation using commands.                                     |
| AWS SDK                | Trigger automation programmatically through application code.           |
| EventBridge            | Trigger automation when a matching event occurs.                        |
| Maintenance Windows    | Execute automation on a scheduled basis.                                |
| AWS Config Remediation | Trigger automation when AWS Config identifies a non-compliant resource. |

**Important:** EventBridge rules can target SSM Automation, allowing event-driven automation.

## **4. Automation Document Categories**

The SSM Automation console provides predefined documents grouped into categories.

| Category                      | Purpose                                     |
| ----------------------------- | ------------------------------------------- |
| User-guided Tutorials         | Guided operational workflows.               |
| Remediation                   | Fix configuration or compliance issues.     |
| Patching                      | Automate patch-related operations.          |
| Security                      | Perform security-related operations.        |
| Instance Management           | Manage EC2 instances and related resources. |
| Data Backups                  | Perform backup-related operations.          |
| AMI Management                | Manage Amazon Machine Images.               |
| Self-service Support Workflow | Automate support-related tasks.             |
| Cost Management               | Perform cost-related management operations. |

Examples under **Instance Management**:

- Attach an EBS volume.
- Detach an EBS volume.
- Attach an IAM role to an EC2 instance.
- Put an Auto Scaling Group instance into Standby.
- Exit Standby mode.

## **5. Automation Execution Modes**

When executing an automation, you can choose how the runbook should be applied.

| Execution mode                 | Description                                                   |
| ------------------------------ | ------------------------------------------------------------- |
| Simple Execution               | Executes the automation across all selected targets.          |
| Rate Control                   | Controls how many targets are processed at a time.            |
| Multi-account and Multi-region | Executes automation across multiple AWS accounts and Regions. |
| Manual Execution               | Allows step-by-step execution of the runbook.                 |

**Rate Control is particularly useful when managing multiple EC2 instances**, because you can control how many instances are processed simultaneously.

## **6. Hands-on: Restart EC2 Instances Using Automation**

### **Objective**

Restart multiple EC2 instances using the predefined AWS automation document:

`AWS-RestartEC2Instance`

This demonstrates how to restart instances without:

- Enabling SSH access.
- Connecting manually to each instance.
- Writing and maintaining custom scripts.

### **Step 1: Select the Automation Document**

1. Open AWS Systems Manager.
2. Navigate to **Change Management → Automation**.
3. Select **Execute automation**.
4. Search for `AWS-RestartEC2Instance`.
5. Select the document.
6. Choose the latest document version.
7. Proceed to the next step.

### **Step 2: Configure Execution**

Choose **Rate Control** as the execution mode.

Select the target type:

- Instance IDs
- Resource Groups
- Tags
- Parameter values
- All Instances

In the demonstration, a Resource Group named `DevGroup` is selected.

This targets the EC2 instances belonging to the Dev resource group.

### **Step 3: Configure IAM Role**

You can optionally provide an IAM role ARN.

This is the role that the automation assumes to perform the actions on your behalf.

If you do not specify a separate IAM role, the automation uses the permissions available through the execution context described in the lecture.

### **Step 4: Configure Rate Control**

The demonstration uses:

| Setting             | Value                  |
| ------------------- | ---------------------- |
| Execution mode      | Rate Control           |
| Target              | DevGroup               |
| Maximum concurrency | 1 target at a time     |
| Error threshold     | Stop if 1 error occurs |

This means:

- Only one EC2 instance is processed at a time.
- If an execution error occurs, the automation stops according to the configured error threshold.

### **Step 5: Execute and Monitor**

After clicking **Execute**, Systems Manager starts the automation.

You can inspect:

- Automation execution ID.
- Execution status.
- Individual steps.
- Step-level results.

The demonstrated runbook performs two main operations:

1. **Stop EC2 Instance**

   The automation stops the selected EC2 instance.
2. **Start EC2 Instance**

   After the stop operation succeeds, the automation starts the instance again.
3. **Verify Execution**

   Check the execution status and confirm that the instance has successfully restarted.

The console shows the progress of each step, including whether it is in progress, successful, or failed.

With Rate Control set to one target at a time, the automation processes the selected instances sequentially.

## **7. Why use SSM Automation instead of custom scripts?**

Consider restarting an entire fleet of EC2 instances.

Without Automation, you might need to:

- Write scripts to stop and start instances.
- Handle execution order.
- Implement concurrency controls.
- Handle errors and failures.
- Maintain logging and monitoring.

With SSM Automation, AWS provides predefined runbooks that handle these operations through a managed workflow.

You can reuse existing runbooks rather than building every operational workflow yourself.

## **8. Important Exam Takeaways**

| Concept                | Remember                                                                   |
| ---------------------- | -------------------------------------------------------------------------- |
| SSM Automation         | Performs higher-level operational tasks on AWS resources.                  |
| Automation Runbook     | SSM document of type `Automation`.                                         |
| Run Command            | Executes commands inside EC2 instances.                                    |
| Automation             | Performs actions on EC2 and other AWS resources from outside the instance. |
| AWS-provided Runbooks  | Predefined automation workflows.                                           |
| EventBridge            | Can trigger automation based on events.                                    |
| Maintenance Windows    | Can schedule automation.                                                   |
| AWS Config Remediation | Can trigger automation when resources are non-compliant.                   |
| Rate Control           | Controls the number of targets processed simultaneously.                   |
| Manual Execution       | Allows step-by-step runbook execution.                                     |

### **Quick Revision**

- **Run Command = Commands inside an instance.**
- **Automation = Operational workflows on AWS resources.**
- **Runbook = Automation document.**
- **Rate Control = Control execution across multiple targets.**
- **EventBridge = Event-driven automation.**
- **Maintenance Windows = Scheduled automation.**
- **AWS Config = Compliance-based remediation.**

**Exam scenario to remember:** If you need to restart hundreds of EC2 instances without connecting to each instance or writing custom scripts, use an SSM Automation runbook such as `AWS-RestartEC2Instance`.





<img width="401" height="196" alt="image" src="https://github.com/user-attachments/assets/ebd3b381-5467-4ae6-af56-b628e51947c8" />

# Execute Workbook

<img width="610" height="302" alt="image" src="https://github.com/user-attachments/assets/f55a942f-068d-4ffb-8fc3-d7ed20cd1a04" />


<img width="648" height="307" alt="image" src="https://github.com/user-attachments/assets/21ee70b3-abd7-4c6f-9ddf-25c55a3102e8" />


<img width="533" height="286" alt="image" src="https://github.com/user-attachments/assets/692b38cf-f7ff-4266-89d3-4212e4444de1" />



## Working

<img width="339" height="188" alt="image" src="https://github.com/user-attachments/assets/70bca892-b3af-42c3-91f9-e43e1dabe6e2" />


## Create an EC2 Instance (eg: t2.micro)

<img width="509" height="309" alt="image" src="https://github.com/user-attachments/assets/cce7040f-6462-4f6a-a899-54df2bb2efce" />



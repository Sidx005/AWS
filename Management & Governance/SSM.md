# AWS Systems Manager (SSM)

Lesson	Topic	What you'll learn
83	Systems Manager overview	What SSM is and how it works
84	Start EC2 instances with SSM Agent	Agent installation and managed instances
85	AWS Tags and Resource Groups	Organizing and grouping resources
86	SSM Documents and Run Command	Running commands remotely
87	SSM Automations	Automating operational tasks
88–89	Parameter Store + hands-on	Configuration and secret storage
90–91	Patch Manager + hands-on	Automated OS patching
92–93	Session Manager + hands-on	Secure shell access without SSH
94	SSM Cleanup	Cleaning up lab resources
95–96	Default Host Management Configuration	Managing EC2 instances without manually configuring instance profiles
97–98	Hybrid Environments + hands-on	Managing on-premises and non-AWS servers
99	SSM with IoT Greengrass	Managing edge devices
100	Automation use cases	Real-world operational workflows
101	SSM Compliance	Tracking patch and configuration compliance


## SSM Overview

**What does problemn does SSM have?**
Imagine your company has 200 EC2 instances:
- 50 Linux Servers
- 100 Windows Servers
- 50 application servers


You need to install software, apply security patches, troubleshoot errors, and check configurations.

Without Systems Manager, you might need to:
- Connect to each server using SSH or RDP.
- Manage SSH keys and passwords.
- Open inbound ports.
- Run commands manually.
- Maintain bastion hosts.
- Repeat the same operation across many servers.
This becomes difficult to manage at scale.

AWS Systems Manager (SSM) provides a centralized way to manage and operate your servers, whether they run on AWS, on-premises, or in supported multicloud environments

What can SSM do?

|Requirement |	SSM  feature |
|------------|---------------|
|Connect to an EC2 instance securely |	Session Manager |
|Execute commands on 100 EC2 instances |	Run Command |
|Automate a sequence of AWS operations |	Automation |
|Store application configuration |	Parameter Store |
|Apply OS security updates |	Patch Manager |
|Maintain a desired configuration |	State Manager |
|Collect installed software information |	Inventory |
|Track patch/configuration compliance |	Compliance |
|Manage on-premises servers |	Hybrid Activations |



## How does SSM work?
The important concept is the **SSM Agent.**

SSM Agent is software that runs on EC2 instance or other supported managed machine. It communicates with System Manager and receives tasks such as
commands, sessions, and configuration operations.

<img width="491" height="349" alt="image" src="https://github.com/user-attachments/assets/550c6b9c-a11e-4ef6-a45a-dac4a4eee774" />

For an EC2 instance to become a managed node, the agent must be installed and able to communicate with Systems Manager. The instance also needs suitable IAM permissions and network connectivity.

## Start EC2 instances with SSM Agent

**What is SSM Agent?**

SSM Agent is the software that enables  Software Systems Manager to manage a machine.
Acts as a communication bridge between the EC2 Instance and AWS Systems Manager.

It can:
- Receive commands from Systems Manager.
- Execute commands on the operating system.
- Establish Session Manager sessions.
- Support patching and inventory collection.
- Report information about the managed machine.


**Does every EC2 instance have SSM Agent?**

No. Many AWS-provided AMIs already include SSM Agent, but you should verify this rather than assume it.

For example:
- Amazon Linux AMIs commonly include it.
- Some Ubuntu AMIs include it.
- Windows Server AMIs commonly include it.
- Custom AMIs may require manual installation.
How does an EC2 instance register with SSM?
Consider this scenario:

You launch an EC2 instance with Amazon Linux.
1. SSM Agent is installed on the instance.
2. The instance receives an IAM role that allows Systems Manager communication.
3. The agent connects to the Systems Manager service endpoints.
4. AWS Systems Manager recognizes the instance as a managed node.
5. You can use Run Command, Session Manager, Patch Manager, and other features.


## Important IAM Policy

A commonly used AWS-managed policy is:

AmazonSSManagedInstanceCore

It provides the permissions commonly required for an. EC2 instance to communicate with Systems Manager.

Attach it to an IAM role and assosciate that role with the EC2 instance through an instance profile.

**Important distinction:**
- IAM user/role permissions determine whether you can perform Systems Manager operations.
- EC2 instance role permissions determine what the instance and its agent can do with AWS services.



## AWS Tags and Resource Groups

**What are AWS Tags?**

Tags are key-value pairs assigned to AWS resources.

For example, imagine your company EC2 instances belonging to different environments.

| EC2 Instance | Environment | Project | Owner |
|--------------|-------------|---------|-------|
|EC2-A         | Dev         | Payment | Team A|
|EC2-B         | Production  | Payment | Team B|
|EC2-C.        | Testing     | Inventory| Team B|


**Tags help you:**
- Identify resources.
- Organize infrastructure.
- Filter resources.
- Allocate costs.
- Apply automation to specific groups of resources.

**What are Resource Groups?**

A Resource Group is a collection of AWS resources that match certain criteria.

For example, you can create a resource group containing all EC2 instances with:

```text
Environment = Production
```
Instead of manually selecting production servers every time, you can use the group to identify the relevant resources.

**How does this help with Systems Manager?**

Suppose you have 100 EC2 instances:
- 40 development instances.
- 30 testing instances.
- 30 production instances.


<img width="492" height="312" alt="image" src="https://github.com/user-attachments/assets/99e0f248-4089-46db-955c-b7b4c623066f" />


## SSM Documents and Run Command

**SSM Document**
An SSM Document defines the actions that System Manager should perform.

For eg, suppose you want to install NGINX on an EC2 instance.

The document can define:

1. Which operating system command to execute.
2. Which package to install
3. Which parameters the users cn supply.
4. Which steps should run and in what order.

SSM Documents are written in JSON or YAML. AWS provides prebuilt documents, and you can create your own. 
AWS Systems Manager


A commonly used AWS document is:

AWS-RunShellScript

It runs shell commands on Linux managed nodes.

For Windows, a commonly used document is:

AWS-RunPowerShellScript


------

## SSM Run command

Run Command lets you execute commands remotely on one or multiple managed nodes.

For example, suppose you want to check disk usage on 50 instances.

Instead of connecting to all 50 servers, you cn execute a command through Systems manager.
eg:

```code
df -h
```

The actual package manager and command depend on the operating system.
How do they work together?
- SSM Document: Defines what should happen.
- Run Command: Executes the selected document on the target managed nodes.

<img width="501" height="353" alt="image" src="https://github.com/user-attachments/assets/9ec8c292-1da9-45da-b3bf-d9c1d1b01738" />

Example: Restart an application on 20 servers
You could:
1. Tag all 20 instances with Application = Payments.
2. Open Systems Manager → Run Command.
3. Select AWS-RunShellScript.
4. Target instances with that tag.
5. Execute:
```
sudo systemctl restart nginx
```
6. Check which instances succeeded or failed.

Important Run Command concepts

|Concept |	Meaning |
|--------|----------|
|Target |	Managed node on which the command runs |
|Document	| Instructions to execute |
|Parameters	| Values passed to the document |
|Rate control |	Limits how many targets execute concurrently|
|Error threshold	| Controls how many failures are allowed before stopping further execution|
|Command ID |	Unique identifier for a command invocation|


**Run Command vs Session Manager**

|Run Command	| Session Manager |
|-------------|-----------------|
|Executes a defined command/document |	Opens an interactive shell |
|Can target many instances |	Can establish interactive sessions with managed nodes |
|Useful for automation and bulk operations |	Useful for troubleshooting|
|Does not require you to maintain an interactive connection |	Provides an interactive connection|

Exam scenario: You need to run a PowerShell script across 200 Windows instances without logging into each machine. Use Run Command.

## Demo
1. 4 EC2 Instances
<img width="689" height="333" alt="image" src="https://github.com/user-attachments/assets/6da537ea-7ab4-403a-a623-33a7d9589b81" />

2. Want to check free spaces in all the 4 ec2 nstances
<img width="668" height="172" alt="image" src="https://github.com/user-attachments/assets/94d3eb0f-3346-4f97-acd1-19cfabc10fb9" />

3. LIST OF RUN COMMANDS
<img width="603" height="307" alt="image" src="https://github.com/user-attachments/assets/6bfcfc3e-0283-4c79-9d67-1d3bb8fed88c" />

4. Shell Command Document
<img width="568" height="244" alt="image" src="https://github.com/user-attachments/assets/5d39a9fb-55b3-4a8f-9746-40d52a14a189" />

5. Select the type of Document for the instance on which you want to run command for (eg: EC2 has linux instances , ue Linux Run Document)

<img width="625" height="195" alt="image" src="https://github.com/user-attachments/assets/cfebc433-6de7-483e-89a4-9ece096f08a5" />

6. Sample Run Commands
<img width="1184" height="585" alt="image" src="https://github.com/user-attachments/assets/132ec1c9-f52b-4d56-a37b-22c171fb9c9c" />

<img width="549" height="278" alt="image" src="https://github.com/user-attachments/assets/5357928a-6efb-4675-810f-13ea93fe61f0" />


7. Choose the instances you want out of the instances you created
<img width="676" height="285" alt="image" src="https://github.com/user-attachments/assets/0de5eb9c-d8f0-4ecb-bb93-67c5165f5578" />

<img width="492" height="321" alt="image" src="https://github.com/user-attachments/assets/a5f46698-7b8b-45f6-a058-28cfe1899794" />

<img width="474" height="207" alt="image" src="https://github.com/user-attachments/assets/f4310d29-a154-47f2-ad23-56f11eadfafc" />


8. 


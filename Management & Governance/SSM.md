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

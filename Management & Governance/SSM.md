# AWS Systems Manager (SSM)

| Lesson | Topic | What you'll learn |
|---|---|---|
| 83 | Systems Manager overview | What SSM is and how it works |
| 84 | Start EC2 instances with SSM Agent | Agent installation and managed instances |
| 85 | AWS Tags and Resource Groups | Organizing and grouping resources |
| 86 | SSM Documents and Run Command | Running commands remotely |
| 87 | SSM Automations | Automating operational tasks |
| 88–89 | Parameter Store + hands-on | Configuration and secret storage |
| 90–91 | Patch Manager + hands-on | Automated OS patching |
| 92–93 | Session Manager + hands-on | Secure shell access without SSH |
| 94 | SSM Cleanup | Cleaning up lab resources |
| 95–96 | Default Host Management Configuration | Managing EC2 instances without manually configuring instance profiles |
| 97–98 | Hybrid Environments + hands-on | Managing on-premises and non-AWS servers |
| 99 | SSM with IoT Greengrass | Managing edge devices |
| 100 | Automation use cases | Real-world operational workflows |
| 101 | SSM Compliance | Tracking patch and configuration compliance |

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


# **AWS Systems Manager (SSM) Parameter Store**

## **1. What is Parameter Store?**

- Secure, serverless storage for configuration data and secrets.
- Can store plain-text or encrypted parameters.
- Uses **AWS KMS** to encrypt sensitive parameters.
- Scalable, durable and easy to access using AWS SDK.
- Supports parameter version tracking.
- Security managed through IAM.
- Integrates with EventBridge and CloudFormation.

## **2. Encryption and Security**

- **String:** Stores plain-text configuration.
- **SecureString:** Stores encrypted configuration/secrets using KMS.
- Applications need IAM permissions to access parameters.
- For SecureString, applications also need permission to use the underlying KMS key for decryption.

## **3. Parameter Hierarchy**

Parameters can be organized using paths:

```plaintext
/my-department/my-app/dev/DB-URL
/my-department/my-app/dev/DB-password

/my-department/my-app/prod/DB-URL
/my-department/my-app/prod/DB-password
```

**Benefits:**

- Organizes parameters by department, application and environment.
- Simplifies IAM policies using path-based access.
- Allows applications to access only their required parameters.

## **4. Integration with Other AWS Services**

| AWS Service     | Integration                                      |
| --------------- | ------------------------------------------------ |
| IAM             | Controls access to parameters                    |
| KMS             | Encrypts and decrypts SecureString parameters    |
| EventBridge     | Sends notifications for parameter policies       |
| CloudFormation  | Uses Parameter Store values as stack inputs      |
| Secrets Manager | Allows referencing Secrets Manager secrets       |
| Lambda / EC2    | Applications retrieve parameters using IAM roles |

## **5. AWS Public Parameters**

- AWS provides public parameters through Parameter Store.
- Example: Retrieve the latest Amazon Linux 2 AMI ID for a specific region.

## **6. Parameter Tiers**

| Feature            | Standard      | Advanced                                         |
| ------------------ | ------------- | ------------------------------------------------ |
| Maximum size       | 4 KB          | 8 KB                                             |
| Parameter policies | Not supported | Supported                                        |
| Cost               | Free          | $0.05 per parameter/month (as stated in lecture) |

## **7. Parameter Policies (Advanced Only)**

Parameter policies help manage parameter expiration and updates.

| Policy                 | Purpose                                                            |
| ---------------------- | ------------------------------------------------------------------ |
| Expiration             | Automatically expires a parameter at a specified time              |
| ExpirationNotification | Notifies before a parameter expires                                |
| NoChangeNotification   | Notifies if a parameter hasn't been updated for a specified period |

- Notifications are integrated with Amazon EventBridge.
- Multiple policies can be assigned to a parameter.

**Examples:**

- Expiration: Delete a parameter after a specified date.
- ExpirationNotification: Notify 15 days before expiration.
- NoChangeNotification: Notify if a password hasn't been updated for 20 days.

## **Important for DOP-C02**

Remember these key points:

1. Parameter Store is part of AWS Systems Manager.
2. `String` = Plain text; `SecureString` = KMS encrypted.
3. IAM controls access; KMS controls encryption/decryption.
4. Supports hierarchical parameter paths.
5. Standard = 4 KB; Advanced = 8 KB.
6. Parameter policies are available only in Advanced tier.
7. EventBridge handles parameter policy notifications.
8. CloudFormation can retrieve Parameter Store values.
9. AWS public parameters can provide the latest AMI IDs.

**Exam tip:** Understand the difference between SSM Parameter Store and AWS Secrets Manager, particularly secret rotation, encryption, pricing and parameter policies.



## Parameter Store

<img width="517" height="288" alt="image" src="https://github.com/user-attachments/assets/af295d06-f8b8-44a5-b3dc-22771c8f5a04" />


<img width="478" height="257" alt="image" src="https://github.com/user-attachments/assets/0f90702b-c1bb-4774-ae61-626419e81f85" />


## Hands On

<img width="522" height="287" alt="image" src="https://github.com/user-attachments/assets/abaa2a68-ef40-4b01-a4d6-bbf2200f9d30" />


<img width="662" height="387" alt="image" src="https://github.com/user-attachments/assets/ea4e8465-304f-4fdf-b13d-d8ba074409f3" />

<img width="690" height="345" alt="image" src="https://github.com/user-attachments/assets/afa60663-5f09-4cc2-97a3-297f3062eea0" />

<img width="701" height="344" alt="image" src="https://github.com/user-attachments/assets/0e48628e-e472-45d9-a4ac-3938696db923" />

<img width="698" height="345" alt="image" src="https://github.com/user-attachments/assets/d25f23c3-bdb5-45b0-9681-636a6ac3cbe6" />

<img width="468" height="280" alt="image" src="https://github.com/user-attachments/assets/e6c43f0e-9aa2-4015-9306-3215c61f2a05" />

<img width="658" height="361" alt="image" src="https://github.com/user-attachments/assets/35c8d704-ac07-48f8-bb55-3df0684acbdc" />

<img width="723" height="359" alt="image" src="https://github.com/user-attachments/assets/d9ff618b-999f-4390-9969-a7b5eaa601f5" />

<img width="660" height="359" alt="image" src="https://github.com/user-attachments/assets/b8f7270d-65c9-4626-8793-746cbd65f11c" />

<img width="481" height="350" alt="image" src="https://github.com/user-attachments/assets/f47e9a13-4a97-4a8a-a9b6-9d3cfd4e285b" />

<img width="683" height="341" alt="image" src="https://github.com/user-attachments/assets/e3c05334-c831-4773-8c5f-7ffa5484ecc2" />

<img width="712" height="358" alt="image" src="https://github.com/user-attachments/assets/fc7c4105-e11f-45b5-b987-7296a52f9083" />

<img width="720" height="374" alt="image" src="https://github.com/user-attachments/assets/734c1174-22be-4ed3-9770-e723cb1ec3d7" />

<img width="596" height="357" alt="image" src="https://github.com/user-attachments/assets/5e33117b-088e-40b5-97cb-41412f6ba160" />

<img width="684" height="292" alt="image" src="https://github.com/user-attachments/assets/c577be2b-5306-45dd-9638-6a94682ad3e9" />

<img width="600" height="222" alt="image" src="https://github.com/user-attachments/assets/e5d51f05-08b0-4d53-b318-08e933f5ae81" />

<img width="784" height="348" alt="image" src="https://github.com/user-attachments/assets/aac6b389-502e-4b6d-9f7b-acdc151a29b6" />

<img width="525" height="359" alt="image" src="https://github.com/user-attachments/assets/6a6e801c-546b-493d-a48a-69557122399b" />

<img width="496" height="318" alt="image" src="https://github.com/user-attachments/assets/5b8f9983-1878-4378-b31a-b6e69534752e" />


<!-- To view decryprted values of encrypted values -->

<img width="574" height="204" alt="image" src="https://github.com/user-
attachments/assets/df4b6318-484c-44b7-aa0f-574540890232" />

<img width="567" height="289" alt="image" src="https://github.com/user-attachments/assets/8deb7a5a-ae24-4d3f-93bf-13a2c81f79eb" />

<img width="539" height="280" alt="image" src="https://github.com/user-attachments/assets/fab46e13-81ea-40d5-819b-e6d9dfee3516" />

<img width="481" height="277" alt="image" src="https://github.com/user-attachments/assets/8f357dea-973e-4866-9f04-ae6a25bb2a15" />

# **SSM Parameter Store – Hands-on Practice**

## **1. Creating Parameters**

Navigate to **AWS Systems Manager → Parameter Store → Create parameter**.

Parameters are organized using hierarchical paths.

Example:

```plaintext
/my-app/dev/db-url
/my-app/dev/db-password
/my-app/prod/db-url
/my-app/prod/db-password
```

- `/my-app` → Application
- `/dev` → Development environment
- `/prod` → Production environment
- `db-url` / `db-password` → Parameter names

## **2. Parameter Tiers**

| Feature               | Standard | Advanced |
| --------------------- | -------- | -------- |
| Maximum parameters    | 10,000   | 100,000  |
| Maximum value size    | 4 KB     | 8 KB     |
| Cross-account sharing | No       | Yes      |
| Parameter policies    | No       | Yes      |

## **3. Parameter Types**

| Type         | Purpose                 | Example           |
| ------------ | ----------------------- | ----------------- |
| String       | Plain-text value        | Database URL      |
| StringList   | Comma-separated strings | `dev,prod,test`   |
| SecureString | KMS-encrypted value     | Database password |

**Encryption:**

- SecureString uses AWS KMS.
- Default key: `alias/aws/ssm`.
- You can also use a customer-managed KMS key.
- IAM and KMS permissions are required to retrieve and decrypt SecureString values.

## **4. Version History**

- Every parameter starts with Version 1.
- Updating a parameter creates a new version.
- Previous versions can be viewed through Parameter Store.
- Useful for tracking configuration changes.

## **5. AWS CLI Commands**

Open **AWS CloudShell** (AWS CLI is pre-installed).

### **A. Get Parameters**

Retrieve multiple parameters by name.

```bash
aws ssm get-parameters \
  --names "/my-app/dev/db-url" "/my-app/dev/db-password"
```

- String values are returned as plain text.
- SecureString values remain encrypted by default.

### **B. Get Parameters with Decryption**

```bash
aws ssm get-parameters \
  --names "/my-app/dev/db-url" "/my-app/dev/db-password" \
  --with-decryption
```

- `--with-decryption` decrypts SecureString parameters.
- Requires permission to decrypt using the associated KMS key.

### **C. Get Parameters by Path**

Retrieve all parameters under a specific path.

```bash
aws ssm get-parameters-by-path \
  --path "/my-app/dev"
```

Returns parameters under the specified development path.

### **D. Recursive Parameter Retrieval**

Retrieve parameters across nested paths.

```bash
aws ssm get-parameters-by-path \
  --path "/my-app" \
  --recursive
```

Returns parameters under both `/dev` and `/prod`.

### **E. Recursive Retrieval with Decryption**

```bash
aws ssm get-parameters-by-path \
  --path "/my-app" \
  --recursive \
  --with-decryption
```

Retrieves all nested parameters and decrypts SecureString values.

## **6. Important CLI Commands – Quick Revision**

| CLI Command / Flag       | Purpose                               |
| ------------------------ | ------------------------------------- |
| `get-parameters`         | Retrieve multiple parameters by name  |
| `get-parameters-by-path` | Retrieve parameters using a hierarchy |
| `--with-decryption`      | Decrypt SecureString parameters       |
| `--recursive`            | Retrieve parameters from nested paths |
| `--names`                | Specify parameter names               |
| `--path`                 | Specify parameter hierarchy           |

## **7. DOP-C02 Exam Takeaways**

1. Parameter Store supports hierarchical parameter organization.
2. Standard supports 10,000 parameters (4 KB each).
3. Advanced supports 100,000 parameters (8 KB each).
4. SecureString uses KMS encryption.
5. `--with-decryption` is required to retrieve decrypted SecureString values through these CLI commands.
6. `get-parameters-by-path` retrieves parameters using their hierarchy.
7. `--recursive` retrieves parameters from nested paths.
8. IAM permissions control access, while KMS permissions control decryption.

Remember for exam

**Difference between the commands:**

- `get-parameters` → Retrieve specific parameters by name.
- `get-parameters-by-path` → Retrieve parameters by hierarchy.
- `--recursive` → Include nested paths.
- `--with-decryption` → Decrypt SecureString values.

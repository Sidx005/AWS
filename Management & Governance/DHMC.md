**Lecture:**
https://www.youtube.com/watch?v=7pR91eLMvNM

# **Day 499 – AWS Systems Manager: Default Host Management Configuration (DHMC)**

DOP-C02 – Important

## **1. What is DHMC?**

**DHMC (Default Host Management Configuration)** allows AWS Systems Manager to automatically manage supported EC2 instances in a particular AWS Region without manually attaching an IAM instance role to every EC2 instance.

- Enabled at the **regional level**.
- Automatically provides the required IAM permissions through a default Systems Manager IAM role.
- EC2 instances with SSM Agent can register as Managed Nodes.
- No additional charge for enabling DHMC.

## **2. Traditional Approach vs DHMC**

| Traditional Approach                        | DHMC                                              |
| ------------------------------------------- | ------------------------------------------------- |
| Attach IAM role to each EC2 instance.       | Enable DHMC once per Region.                      |
| Requires individual instance configuration. | Centralized management.                           |
| Difficult to manage hundreds of instances.  | Easier to scale.                                  |
| IAM instance profile attached to EC2.       | Uses the default Systems Manager management role. |

**Traditional approach:**

```plaintext
EC2 Instance 1 → IAM Role
EC2 Instance 2 → IAM Role
EC2 Instance 3 → IAM Role
```

**DHMC approach:**

```plaintext
Enable DHMC (Regional Setting)
          |
          v
Systems Manager Default IAM Role
          |
          v
EC2 Instances with SSM Agent
          |
          v
Registered Managed Nodes
```

## **3. How DHMC Works**

1. Enable Default Host Management Configuration in Systems Manager.
2. Systems Manager uses the default IAM role.
3. EC2 instances running SSM Agent communicate with Systems Manager.
4. Supported instances automatically register as Managed Nodes.
5. You can use Systems Manager features to manage those instances.

## **4. Features Available After Registration**

Once EC2 instances become Managed Nodes, you can use:

| SSM Feature     | Purpose                     |
| --------------- | --------------------------- |
| Session Manager | Connect to EC2 without SSH  |
| Run Command     | Execute commands remotely   |
| Inventory       | Collect system information  |
| Patch Manager   | Scan and install OS patches |

## **5. Important Requirements**

- SSM Agent must be installed and running on EC2.
- The instance must meet DHMC eligibility requirements.
- The instance must have network connectivity to Systems Manager endpoints.
- Systems Manager must have the required IAM permissions.

**Important:** Amazon Linux 2023 comes with SSM Agent pre-installed. Other AMIs may require manual installation.

## **6. Registration Time**

According to the lecture:

| Instance Type               | Registration Time          |
| --------------------------- | -------------------------- |
| Existing EC2 instances      | Approximately 5–30 minutes |
| Newly created EC2 instances | Approximately 1–5 minutes  |

These are approximate timings, not guaranteed registration SLAs.

## **7. Hands-on: Enabling DHMC**

**Step 1: Create an EC2 instance**

- AMI: Amazon Linux 2023
- Instance type: t3.micro
- No SSH key required for Session Manager access.
- No IAM instance role manually attached.
- Launch the instance.

**Step 2: Verify registration before enabling DHMC**

- Open Systems Manager.
- Navigate to Session Manager.
- Check available managed instances.
- The newly created instance will not register through DHMC yet.

**Step 3: Enable DHMC**

Navigate to:

```plaintext
AWS Systems Manager
       → Settings
       → Configure Default Host Management Configuration
       → Enable
```

Systems Manager uses the default IAM role:

`AWSSystemsManagerDefaultEC2InstanceManagementRole`

**Step 4: Wait for registration**

Wait for the instance to register as a Managed Node.

**Step 5: Verify Session Manager**

- Open Session Manager.
- Select the registered EC2 instance.
- Start a session.
- Execute Linux commands.

**Step 6: Verify EC2 configuration**

The demonstration confirms:

- No manually attached IAM instance role.
- No inbound SSH security group rules.
- Session Manager connection works.

## **8. Important DOP-C02 Revision Table**

| Question                                  | Answer                                            |
| ----------------------------------------- | ------------------------------------------------- |
| What is DHMC?                             | Default Host Management Configuration             |
| Where is it enabled?                      | Regional level                                    |
| Does it require an IAM role on every EC2? | No, not when using DHMC                           |
| Which agent is required?                  | SSM Agent                                         |
| What IAM role does it use?                | AWSSystemsManagerDefaultEC2InstanceManagementRole |
| Does DHMC have additional charges?        | No                                                |
| Can it enable Session Manager?            | Yes                                               |
| Can it enable Run Command?                | Yes                                               |
| Can it enable Patch Manager?              | Yes                                               |
| Does it work without SSM Agent?           | No                                                |

## **9. Most Important Exam Scenario**

**Scenario:** An organization manages hundreds of EC2 instances across an AWS Region. Administrators don't want to manually attach IAM instance profiles to every EC2 instance to use Systems Manager.

**Solution:** Enable Default Host Management Configuration (DHMC) for that Region.

Remember:

- Traditional method → IAM instance profile attached to individual EC2 instances.
- DHMC → Centralized regional configuration using the default Systems Manager IAM role.
- Both approaches still require SSM Agent and appropriate connectivity.

**One-line revision:** DHMC simplifies EC2 fleet management by removing the need to manually configure an IAM instance profile on every eligible EC2 instance.


<img width="562" height="317" alt="image" src="https://github.com/user-attachments/assets/00f2d53d-f1a1-4470-a16a-c8f6aa438bfb" />


# 1. Create an EC2
<img width="583" height="288" alt="image" src="https://github.com/user-attachments/assets/bbc5f591-4db4-46bf-be65-76e9dd5e3247" />
<img width="463" height="252" alt="image" src="https://github.com/user-attachments/assets/c71fab00-dd2c-46df-974a-c3887855df53" />

<img width="482" height="215" alt="image" src="https://github.com/user-attachments/assets/83e7e484-a495-480b-9e35-0d5b9e39df2f" />

## disable SSH since we're using SSM

<img width="347" height="37" alt="image" src="https://github.com/user-attachments/assets/52a0ad50-595b-4d7a-9b0d-71bf0e708d4f" />

### Launch Instance



### Runing Instance

<img width="640" height="239" alt="image" src="https://github.com/user-attachments/assets/ecbfe055-7735-42e9-baf5-6197eb884cca" />


## Go to SSM

<img width="722" height="249" alt="image" src="https://github.com/user-attachments/assets/24ec1545-28e9-4720-b400-0bc6cc6988d2" />
(No target System would be seen intially, as any existing instance takes 5 to 30 minutes for any EC2 to be registred in SSM)


## Enable DHMC at regional level

<img width="709" height="237" alt="image" src="https://github.com/user-attachments/assets/47df5901-4acb-4fb3-a145-5f0988254f60" />

<img width="677" height="133" alt="image" src="https://github.com/user-attachments/assets/96d29c40-a76e-4dfa-9df7-a37ca3ec7f81" />


<img width="592" height="264" alt="image" src="https://github.com/user-attachments/assets/2b7cb916-8bd1-4902-9095-e0e63114788e" />


## Availabel Target Instances

<img width="502" height="145" alt="image" src="https://github.com/user-attachments/assets/4ac995db-abe9-4001-a20b-92e2849d1fe3" />


## Getting inside the EC2

<img width="512" height="263" alt="image" src="https://github.com/user-attachments/assets/b99e93c5-55d6-418d-a2e7-d3ba18552b5d" />



# **AWS EC2 – Amazon Machine Images (AMI)**

Module: Compute → EC2 → Images & Provisioning

## **Chapter 1: What is an AWS AMI?**

**AMI (Amazon Machine Image)** is a pre-configured template that provides the necessary information to launch an EC2 instance.

Think of an AMI as a **blueprint or snapshot of a configured server environment**.

An AMI is more than just an operating system. It can contain:

- Base operating system (Linux, Windows, etc.).
- Installed applications and software packages.
- Application and system configurations.
- Required libraries and dependencies.
- Boot and launch configuration information.

### **Why do we use AMIs?**

Suppose you create an EC2 instance and manually configure it:

1. Install Ubuntu.
2. Install Apache HTTP Server.
3. Configure the web server.
4. Deploy your custom static website.
5. Configure the required dependencies.

Now, you want to deploy the same application in production.

You could repeat all these steps manually, but this introduces:

- Repeated configuration work.
- Possibility of human errors.
- Differences between testing and production environments.
- More deployment time.

**Solution: Create an AMI from the configured EC2 instance.**

You can then launch new EC2 instances using that AMI. They start with the same captured software and configuration, helping maintain consistency between environments.

## **Chapter 2: Creating an AMI from an EC2 instance**

You can create an AMI directly from an existing EC2 instance.

### **Steps**

1. Open the AWS Management Console.
2. Navigate to **EC2 → Instances**.
3. Select the EC2 instance you want to use.
4. Select **Actions → Image and templates → Create image**.
5. Enter an AMI name.
6. Configure the image settings.
7. Click **Create image**.

### **Important configuration options**

| Option             | Explanation                                                                        |
| ------------------ | ---------------------------------------------------------------------------------- |
| Image name         | Name of the AMI, e.g. `web-server-v1`                                              |
| Image description  | Optional information about the image                                               |
| Reboot instance    | Whether AWS should reboot the instance to help ensure data consistency             |
| Instance volumes   | Select which attached EBS volumes to include and configure their snapshot settings |
| Additional volumes | Add other EBS volume mappings if required                                          |
| Tags               | Add metadata to identify and organize AMIs                                         |

**Important:** AWS recommends rebooting the instance during AMI creation to help ensure a consistent image. If you disable rebooting, AWS does not guarantee file-system integrity.

### **AMI creation lifecycle**

After clicking Create Image:

- AWS starts creating snapshots of the associated EBS volumes.
- AWS registers the AMI.
- The AMI initially appears in a `pending` state.
- Once creation completes, its state changes to `available`.

You should wait until the AMI becomes `available` before launching instances from it.

## **Chapter 3: Creating an EC2 instance using an AMI**

Once your AMI is available, you can launch new EC2 instances from it.

### **Steps**

1. Navigate to **EC2 → AMIs**.
2. Select your custom AMI.
3. Click **Launch instance from AMI**.
4. Enter the new instance name.
5. Select an instance type.
6. Configure the key pair.
7. Configure networking and security groups.
8. Configure storage.
9. Click **Launch instance**.

### **Example: Testing to production deployment**

**1. Testing EC2 instance**

- Ubuntu installed
- Apache installed
- Website deployed
- Web server configured

Create AMI

**2. Custom AMI – web-server-v1**

Captures the configured server environment.

Launch instance from AMI

**3. Production EC2 instance**

- Same captured operating system
- Same installed Apache server
- Same deployed website
- Same captured configurations

The new instance can use a different instance type, security group, key pair and network configuration.

**Important:** An AMI does not clone absolutely everything about an EC2 instance. For example, the original instance's public IP, instance ID and running state are not copied.

## **Chapter 4: Types of AWS AMIs**

AMIs can be classified into three categories based on ownership and availability.

### **1. Public AMIs**

- Available for other AWS users to discover and use.
- Can be provided by AWS or third-party publishers.
- Often include basic operating systems and preconfigured software.
- Not necessarily free; some have additional software or licensing charges.

Example: Ubuntu or Amazon Linux AMIs.

### **2. Private AMIs**

- Owned by an AWS account.
- Not publicly accessible by default.
- Can be shared with specific AWS accounts.
- Useful for internal applications and organization-specific server configurations.

Example: Your custom `web-server-v1` AMI.

### **3. Paid AMIs / AWS Marketplace AMIs**

- Provided by third-party vendors through AWS Marketplace.
- May include preinstalled software, application stacks and production configurations.
- Require a subscription or may have usage-based software charges.
- EC2 infrastructure charges are generally separate.

**Example: LAMP Stack AMI**

LAMP stands for:

- Linux
- Apache
- MySQL
- PHP

Instead of manually installing and configuring every component, you can use a suitable preconfigured Marketplace AMI.

Always check the publisher, pricing, licensing and support terms before using one.

## **Chapter 5: AMI vs EC2 Launch Template**

These two concepts are related but serve different purposes.

### **AMI**

An AMI is a blueprint of the machine environment.

It captures things such as:

- Operating system.
- Installed applications.
- Software packages.
- Captured system and application configurations.
- Associated storage snapshots and block device mappings.

### **Launch Template**

A Launch Template stores the configuration required to launch EC2 instances.

It can specify:

- AMI ID.
- Instance type.
- Key pair.
- Security groups.
- Network configuration.
- EBS volume configuration.
- IAM instance profile.
- User data.
- Other launch parameters.

### **Difference between AMI and Launch Template**

| AMI                                               | Launch Template                             |
| ------------------------------------------------- | ------------------------------------------- |
| Contains the machine image                        | Contains launch configuration               |
| Defines the software environment                  | Defines how an instance should be launched  |
| Can be reused to launch instances                 | Can be reused to launch instances           |
| Does not define the complete launch configuration | References an AMI and other launch settings |

### **Example**

Suppose you need to launch 50 identical web server instances.

1. Create a custom AMI containing your configured web server.
2. Create a Launch Template referencing that AMI.
3. Configure instance type, security groups, IAM role and storage.
4. Use the Launch Template with an Auto Scaling Group.
5. AWS can launch multiple instances using the same configuration.

**How they work together**

**AMI**

What software and environment to launch

**Launch Template**

How to configure and launch the instance

**EC2 Instances**

Multiple instances with consistent configurations

## **Chapter 6: What does an AMI contain?**

An AMI consists primarily of:

1. **One or more EBS snapshots:** These contain the data from the associated EBS volumes included in the image.
2. **Block device mappings:** These specify which storage devices should be attached when an instance launches.
3. **Launch permissions:** Define which AWS accounts can use the AMI.
4. **Storage and virtualization information:** Information required to launch the instance using the image.

An AMI captures the machine's configured environment through its underlying image and snapshots, but it is not a complete backup of every aspect of the original EC2 instance.

### **Important distinction: AMI vs EBS Snapshot**

| AMI                                       | EBS Snapshot                                                       |
| ----------------------------------------- | ------------------------------------------------------------------ |
| Used to launch EC2 instances              | Used to back up EBS volume data                                    |
| Can contain mappings for multiple volumes | Represents a point-in-time backup of a volume                      |
| Includes machine image information        | Contains volume data                                               |
| Can reference multiple snapshots          | Does not independently provide a complete EC2 launch configuration |

## **Chapter 7: EC2 Image Builder**

**EC2 Image Builder** is an AWS service that automates the creation, testing, and distribution of custom AMIs.

Normally, you might manually:

1. Launch an EC2 instance.
2. Install required software.
3. Configure the operating system.
4. Create an AMI.
5. Test the AMI.
6. Distribute it to different AWS Regions.

Image Builder automates this workflow through a pipeline.

### **How EC2 Image Builder works**

**1. Base Image**

Start with an existing AMI.

**2. Build and Customize**

Install software, dependencies, updates and configurations.

**3. Test and Validate**

Run tests to verify that the image meets your requirements.

**4. Distribute**

Make the resulting image available in selected AWS Regions and accounts.

### **Key components**

| Component                    | Purpose                                                  |
| ---------------------------- | -------------------------------------------------------- |
| Image Recipe                 | Defines the base image and components to install         |
| Components                   | Define build and test steps                              |
| Infrastructure Configuration | Defines the infrastructure used to build and test        |
| Distribution Configuration   | Defines where and how the resulting image is distributed |
| Image Pipeline               | Automates the complete image-building process            |

### **Benefits**

- Automates AMI creation.
- Standardizes server configurations.
- Helps maintain security patches and updates.
- Allows image testing before production use.
- Supports distribution across multiple AWS Regions.
- Supports scheduled image builds.

**Pricing:** EC2 Image Builder itself has no additional service charge for the standard image-building pipeline, but the underlying resources it uses, such as EC2 instances and EBS volumes, can incur charges.

# **Quick revision sheet**

| Concept         | Remember                                               |
| --------------- | ------------------------------------------------------ |
| AMI             | Preconfigured machine image used to launch EC2         |
| Custom AMI      | AMI created from your own configured environment       |
| Public AMI      | Available for other AWS users                          |
| Private AMI     | Restricted to its owner and explicitly shared accounts |
| Marketplace AMI | Third-party image, potentially paid                    |
| EBS Snapshot    | Point-in-time backup of an EBS volume                  |
| Launch Template | Reusable EC2 launch configuration                      |
| Image Builder   | Automates AMI creation, testing and distribution       |
| AMI state       | Pending → Available                                    |
| AMI creation    | Can involve snapshots of multiple EBS volumes          |

## **Practice questions**

**AMI knowledge check**

5/5 answered

**1. What is the primary purpose of an AMI?**

To back up only an EBS volume

To provide a template for launching EC2 instances

To configure VPC networking

**Correct**

An AMI provides the machine image and information required to launch an EC2 instance.

**2. You have configured a web server in a testing environment and want to reproduce it in production. What should you create?**

EBS volume only

Security group

Custom AMI

**Correct**

A custom AMI allows you to launch instances with the captured software environment.

**3. Which service automates AMI creation, testing and distribution?**

EC2 Image Builder

CloudTrail

Route 53

**Correct**

EC2 Image Builder provides an automated image pipeline.

**4. What is the primary purpose of an EC2 Launch Template?**

Store application data

Define reusable EC2 launch configurations

Create EBS snapshots

**Correct**

Launch Templates store parameters such as AMI, instance type, networking and storage settings.

**5. Can an AMI be shared with another AWS account?**

Yes, through AMI launch permissions

No, never

Only if it is a Marketplace AMI

**Correct**

Private AMIs can be shared with specified AWS accounts using launch permissions.

**Your score: 5/5**

Try again

**End of AMI notes.** The natural next topic in your EC2 module is **EBS (Elastic Block Store)**, followed by SSM (Systems Manager).

<img width="855" height="447" alt="image" src="https://github.com/user-attachments/assets/513e5d56-e829-4b96-ad39-d8b194f47b70" />
<img width="900" height="401" alt="image" src="https://github.com/user-attachments/assets/78beea54-fd89-46ce-9d18-c2efffac59b9" />

<img width="525" height="368" alt="image" src="https://github.com/user-attachments/assets/1dd3deb1-02a1-4089-b1e3-307c4d6b8783" />

<img width="860" height="505" alt="image" src="https://github.com/user-attachments/assets/378f3013-8b11-4672-b3f9-04d8fcde9654" />

<img width="697" height="250" alt="image" src="https://github.com/user-attachments/assets/c959227a-5baa-4c7c-acf0-208bad597adf" />



<img width="792" height="438" alt="image" src="https://github.com/user-attachments/assets/33b4a210-8f32-44e1-9e44-2d3059698677" />

## Tag image (Optional) and Create Image
<img width="632" height="337" alt="image" src="https://github.com/user-attachments/assets/f9a5c30e-aeaf-4d38-941d-b0db635f660a" />


## Checking created AMIS

<img width="295" height="173" alt="image" src="https://github.com/user-attachments/assets/3b4dea6c-d782-4b61-97c5-ef18a7f1d063" />

<img width="917" height="300" alt="image" src="https://github.com/user-attachments/assets/d3274c29-37a5-4634-bddd-ea067c3ffa68" />


## Launching Instance from AMI

<img width="717" height="521" alt="image" src="https://github.com/user-attachments/assets/5ddd5ea1-614a-4073-b85e-9c7d7670b0c4" />

<img width="782" height="472" alt="image" src="https://github.com/user-attachments/assets/954fde2b-ad35-4e16-a19d-51c519b8c7a7" />


## Allow HTTP Traffic from internet
<img width="607" height="442" alt="image" src="https://github.com/user-attachments/assets/bfda4b10-1bf9-4242-8e81-baa95fa033f2" />



## LAunch Failure

<img width="865" height="487" alt="image" src="https://github.com/user-attachments/assets/616ace12-34d5-4913-ad0d-1024216970c6" />


## Runing Instance (Success)
<img width="905" height="397" alt="image" src="https://github.com/user-attachments/assets/1a5e7ed8-7983-4c03-94d5-e7ea439bd493" />


## Seelct WebServer PROD and copy public IP

<img width="660" height="380" alt="image" src="https://github.com/user-attachments/assets/6a3798ac-521f-447a-a06c-8a0ff0481075" />


## Testing with the copied IP (We see the deployed website)
<img width="860" height="511" alt="image" src="https://github.com/user-attachments/assets/cc9e7c14-f2af-498e-b74a-d78c7aebfc18" />



## Note
<img width="827" height="330" alt="image" src="https://github.com/user-attachments/assets/8ace21ed-c572-47ae-91f9-db6d3d7ded04" />


## Types
<img width="855" height="447" alt="image" src="https://github.com/user-attachments/assets/b4b4e911-4379-4613-9ce4-b5e151452e66" />


## UseCases
<img width="873" height="436" alt="image" src="https://github.com/user-attachments/assets/b8fe5df1-f205-42b6-8988-ac1e2962d1f3" />



## Eg of Public AMI (Bitnami Package for LAMP)

<img width="737" height="401" alt="image" src="https://github.com/user-attachments/assets/4c6c5a15-927c-45c1-b5a7-30454f14410d" />


## Cleanup Script
<img width="752" height="511" alt="image" src="https://github.com/user-attachments/assets/a4105146-60b7-487a-8d14-097ff092338a" />


## AWS Create Image vs Create LAunch Template

<img width="492" height="360" alt="image" src="https://github.com/user-attachments/assets/16c6fdf8-67af-4a62-aa50-94ef33f2b4c1" />

<img width="828" height="456" alt="image" src="https://github.com/user-attachments/assets/8eb7d7fb-a343-4897-a8c6-98f449d1119e" />



<img width="786" height="525" alt="image" src="https://github.com/user-attachments/assets/0c59a7c6-d60f-4acb-b722-0743ee5b2aea" />

<img width="942" height="375" alt="image" src="https://github.com/user-attachments/assets/ce0fa106-d8cf-408d-bcc7-890faa238f8e" />



## EC2 Image Builder

<img width="631" height="435" alt="image" src="https://github.com/user-attachments/assets/cbc35915-ca76-48b8-b0d4-49dfecdaf13f" />


# Summary
<img width="866" height="383" alt="image" src="https://github.com/user-attachments/assets/2b5f2b8e-5d07-4386-a007-4f9c266529dd" />

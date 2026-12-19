# **AWS EC2 – Instance Types and EC2 Instance Notes**

An **EC2 instance** is a virtual server in AWS. You choose an instance type based on the computing resources your application needs, such as CPU, memory, storage, and network performance.

## **1. EC2 instance types**

AWS groups instance types into five major families. Each family is optimized for a different workload.

### **A. General purpose – T, M**

Balanced resources

Provides a balance of CPU, memory, and networking.

- **T family:** Burstable performance; suitable for workloads with variable CPU usage.
- **M family:** Balanced, consistent performance for general workloads.

Examples:

- Web servers
- Development and testing environments
- Small-to-medium databases
- Application servers

### **B. Compute optimized – C**

CPU intensive

Designed for workloads that require high processing power.

Examples:

- Batch processing
- Video encoding and transcoding
- Scientific calculations
- High-performance web servers
- Gaming servers

### **C. Memory optimized – R, X, U**

Memory intensive

Designed for applications that process large datasets in RAM.

Examples:

- In-memory databases
- Real-time analytics
- Large enterprise databases
- Caching workloads

Common families:

- **R:** Memory-intensive general workloads.
- **X:** Very high-memory workloads.
- **U:** High-memory workloads, including very large in-memory databases.

### **D. Storage optimized – I, D, H**

High storage I/O

Designed for workloads requiring high-speed access to large amounts of locally stored data.

Examples:

- High-performance databases
- Data warehousing workloads
- Distributed file systems
- Data processing applications

Common families:

- **I:** High-speed local NVMe SSD storage.
- **D:** Dense HDD storage.
- **H:** High-throughput HDD storage.

### **E. Accelerated computing – P, G, Inf, Trn**

Hardware accelerators

Uses specialized hardware such as GPUs and machine-learning accelerators to perform tasks more efficiently than CPUs alone.

Examples:

- **P:** GPU-intensive computing and machine learning.
- **G:** Graphics processing and GPU-based workloads.
- **Inf:** Machine-learning inference.
- **Trn:** Machine-learning model training.

### **Quick revision table**

| Family         | Main resource      | Example workload   |
| -------------- | ------------------ | ------------------ |
| T, M           | Balanced CPU + RAM | Web application    |
| C              | CPU                | Batch processing   |
| R, X, U        | RAM                | In-memory database |
| I, D, H        | Storage            | High-I/O database  |
| P, G, Inf, Trn | Accelerators       | AI/ML, graphics    |

AWS also has a separate **High Performance Computing (HPC)** category, with families such as Hpc6 and Hpc7, for large-scale simulations and scientific workloads.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon EC2+1



## **2. Understanding EC2 instance names**

An instance type name tells you its family, generation, processor variant, and size.

Example: `m7i.large`

| Part    | Meaning                 |
| ------- | ----------------------- |
| `m`     | General-purpose family  |
| `7`     | Seventh generation      |
| `i`     | Intel processor variant |
| `large` | Instance size           |

Another example: `c7g.xlarge`

- `c` – Compute optimized
- `7` – Seventh generation
- `g` – AWS Graviton processor
- `xlarge` – Instance size

**Important processor variants:**

- `i` – Intel-based variant.
- `a` – AMD-based variant.
- `g` – AWS Graviton-based variant.

Graviton uses ARM architecture, whereas Intel and AMD variants generally use x86-64 architecture. Check application and operating-system compatibility before selecting a processor architecture.

## **3. Instance sizes**

Within an instance family, AWS offers different sizes to provide different amounts of compute resources.

Common sizes include:

`nano → micro → small → medium → large → xlarge → 2xlarge → 4xlarge → 8xlarge`

Larger sizes generally provide more CPU and memory, but the exact specifications depend on the family.

For example, `m7i.large` and `m7i.2xlarge` belong to the same family and generation, but the latter provides more resources.

## **4. Burstable performance – T family**

This is an important AWS concept.

T-family instances provide a baseline level of CPU performance and can temporarily use additional CPU capacity when needed.

**Example:**

Imagine a small web application:

- Most of the time, CPU utilization is low.
- Occasionally, many users access the application.
- CPU usage temporarily increases.
- The instance can burst above its baseline performance.

### **CPU credits**

CPU credits allow a T-family instance to burst above its baseline CPU performance.

- When CPU utilization is below baseline, the instance earns CPU credits.
- When CPU utilization is above baseline, it spends CPU credits.

Two operating modes:

| Mode      | Behaviour                                                                        |
| --------- | -------------------------------------------------------------------------------- |
| Standard  | Uses accumulated credits; CPU performance is limited when credits are exhausted. |
| Unlimited | Can burst beyond accumulated credits, potentially incurring additional charges.  |

**Exam point:** T instances are useful for workloads with variable CPU utilization, not workloads that constantly require maximum CPU performance.

## **5. Other important EC2 instance concepts**

### **A. Instance store vs EBS**

- **EBS:** Persistent block storage. Data generally remains available after an instance is stopped and restarted.
- **Instance store:** Temporary storage physically attached to the host. Data can be lost when the instance is stopped, terminated, or the underlying host fails.

Use EBS when you need persistent storage. Use instance store when you need high-speed temporary storage and can tolerate data loss.

### **B. EBS-optimized instances**

EBS-optimized instances provide dedicated bandwidth for communication between the EC2 instance and EBS volumes, helping reduce contention with other network traffic.

Useful for applications that require consistent EBS storage performance.

### **C. Enhanced networking**

Provides higher network performance, lower latency, and lower jitter using supported networking capabilities.

Useful for high-throughput applications and distributed systems.

### **D. Dedicated tenancy**

EC2 offers different tenancy options:

- **Shared:** Instances run on hardware shared with other AWS customers.
- **Dedicated Instances:** Run on hardware dedicated to a single AWS customer.
- **Dedicated Hosts:** A physical server dedicated to your use, with visibility and control over host-level placement.

## **6. How to select an instance type**

Think about the application's main bottleneck:

| Requirement                  | Choose    |
| ---------------------------- | --------- |
| Balanced application server  | M         |
| Low-usage development server | T         |
| CPU-heavy processing         | C         |
| Large in-memory database     | R / X / U |
| High-speed local storage     | I         |
| GPU-based machine learning   | P         |
| Graphics processing          | G         |
| ML inference                 | Inf       |
| ML training                  | Trn       |

Remember: **Choose the instance family based on the workload, then choose the size based on required capacity.**

## **7. EC2 instance vs AMI vs Launch Template**

These three concepts are related but serve different purposes.

| Concept         | Purpose                                      |
| --------------- | -------------------------------------------- |
| EC2 instance    | The running virtual server                   |
| AMI             | The template used to create an instance      |
| Launch Template | Stores configuration for launching instances |

**Example:**

Suppose you want to deploy 10 identical application servers.

1. Create and configure one EC2 instance.
2. Create an AMI from that instance.
3. Create a Launch Template containing the AMI ID, instance type, security groups, key pair, and other settings.
4. Use an Auto Scaling Group to launch and manage multiple instances.

## **8. Important EC2 instance states**

| State         | Meaning                                         |
| ------------- | ----------------------------------------------- |
| Pending       | Instance is being launched.                     |
| Running       | Instance is operational.                        |
| Stopping      | Instance is being stopped.                      |
| Stopped       | Instance is shut down but can be started again. |
| Shutting-down | Instance is being terminated.                   |
| Terminated    | Instance has been permanently deleted.          |

**Important distinction:**

- Stop: You can start the instance again. EBS data is retained.
- Reboot: Restarts the operating system without terminating the instance.
- Terminate: Permanently deletes the instance. Instance-store data is lost, and EBS volumes are deleted or retained according to their configured termination behaviour.

## **9. EC2 pricing options**

Instance family and purchasing option are two different decisions.

| Purchasing option  | Best suited for                                                          |
| ------------------ | ------------------------------------------------------------------------ |
| On-Demand          | Short-term or unpredictable workloads; no long-term commitment.          |
| Reserved Instances | Predictable usage with a 1-year or 3-year commitment.                    |
| Savings Plans      | Committed hourly spend in exchange for discounted usage.                 |
| Spot Instances     | Flexible workloads that can tolerate interruption.                       |
| Dedicated Hosts    | Workloads requiring dedicated physical servers or host-level visibility. |

**Exam point:** Spot Instances can be interrupted by AWS when capacity is needed. They are useful for fault-tolerant batch processing and distributed workloads.

## **10. Important exam takeaways**

1. **T = Burstable CPU performance.**
2. **M = General-purpose balanced performance.**
3. **C = Compute optimized.**
4. **R = Memory optimized.**
5. **I = Storage optimized.**
6. **P = GPU-intensive computing.**
7. **Graviton = AWS ARM-based processor.**
8. **Instance type determines the virtual hardware allocated to an EC2 instance.**
9. **Instance size determines the capacity within a family.**
10. **Spot Instances can be interrupted.**

Official reference: [AWS – Amazon EC2 instance types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html?utm_source=chatgpt.com).

## **11. Test your understanding**

**EC2 instance types quiz**

5/5 answered

**1. You are hosting a normal web application with balanced CPU and memory requirements. Which family is suitable?**

C – Compute optimized

M – General purpose

R – Memory optimized

I – Storage optimized

Correct – M instances provide balanced compute, memory, and networking.

**2. A workload needs high CPU performance for continuous batch processing. Which family should you choose?**

T

R

C

D

Incorrect – C instances are designed for compute-intensive workloads.

**3. A database processes a very large dataset in RAM. Which family is appropriate?**

R

C

T

G

Incorrect – R instances are memory optimized.

**4. What happens when a T-family instance uses more CPU than its baseline?**

It is terminated

It uses CPU credits

It automatically changes family

It creates an AMI

Incorrect – T instances use accumulated CPU credits to burst above baseline.

**5. Which purchasing option is suitable for fault-tolerant workloads that can tolerate interruptions?**

On-Demand

Dedicated Hosts

Spot Instances

Reserved Instances

Correct – Spot Instances offer discounted spare capacity but can be interrupted.

**Your score: 2/5**

Try again

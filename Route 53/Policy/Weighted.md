# AWS Route 53 – Weighted Routing Policy

## 1. What is Weighted Routing Policy?

Amazon Route 53 Weighted Routing Policy allows you to control the percentage of DNS responses sent to different resources using assigned weights.

In simple words, you decide how much DNS traffic should go to each resource.

### Example

Suppose you have three EC2 instances deployed in different AWS regions:

- EC2 Instance 1 – Weight: 70
- EC2 Instance 2 – Weight: 20
- EC2 Instance 3 – Weight: 10

| EC2 Instance | Weight | Traffic Percentage |
| --- | --- | --- |
| EC2 1 | 70 | 70% |
| EC2 2 | 20 | 20% |
| EC2 3 | 10 | 10% |
| Total | 100 | 100% |

This means:

- 70% of DNS responses point to EC2 Instance 1.
- 20% point to EC2 Instance 2.
- 10% point to EC2 Instance 3.

Important: Weighted routing controls DNS responses, not guaranteed percentages of actual application requests. DNS caching can affect the actual traffic distribution.

## 2. How to Calculate Weight Percentage

Formula:

text

```text
Traffic Percentage =
(Individual Weight / Sum of All Weights) × 100
```

Example:

text

```text
Total Weight = 70 + 20 + 10 = 100

EC2 Instance 1 = (70 / 100) × 100 = 70%

EC2 Instance 2 = (20 / 100) × 100 = 20%

EC2 Instance 3 = (10 / 100) × 100 = 10%
```

### Important: Weights Don't Need to Add Up to 100\!

For example:

- EC2 1 = 7
- EC2 2 = 2
- EC2 3 = 1

The resulting percentages are still:

- EC2 1 = 70%
- EC2 2 = 20%
- EC2 3 = 10%

Weights are relative values.

## 3. Requirements for Weighted Routing

When creating weighted records in Route 53:

1. All records must have the same DNS record name.
2. All records must have the same record type.
3. Each record must have a relative weight.
4. Each record must have a unique Record ID.
5. You can optionally associate health checks with records.

### What is Record ID?

Record ID uniquely identifies each record in a weighted record set.

Example:

| DNS Name | Record Value | Weight | Record ID |
| --- | --- | --- | --- |
| weighted.example.com | US East IP | 70 | US-East |
| weighted.example.com | EU IP | 20 | EU |
| weighted.example.com | Southeast IP | 10 | Southeast |

Notice:

- Same DNS name.
- Same record type (A).
- Different IP addresses.
- Different weights.
- Unique Record IDs.

## 4. What Happens When Weight = 0?

If you assign a weight of zero to a record, Route 53 stops returning that record under normal conditions when other records have positive weights.

Example:

| Resource | Weight | Traffic Share |
| --- | --- | --- |
| EC2 1 | 70 | 87.5% |
| EC2 2 | 10 | 12.5% |
| EC2 3 | 0 | 0% |

### Special Exam Scenario

If all records have a weight of zero, Route 53 returns all records with equal probability.

Remember:

- One record has weight 0 and others have positive weights → Zero-weight record is excluded.
- All records have weight 0 → Equal distribution.

## 5. Use Cases of Weighted Routing

### A. Load Distribution

Distribute DNS responses among EC2 instances deployed across different AWS regions.

### B. Application Testing

Suppose you have two application versions:

- Version 1 (Production) = 90%
- Version 2 (New Version) = 10%

You can send a small percentage of DNS responses to the new application version for testing.

### C. Gradual Migration

Gradually move traffic from an old application to a new application by changing the weights.

Example:

Initial distribution:

| Application | Weight | Percentage |
| --- | --- | --- |
| Old Application | 90 | 90% |
| New Application | 10 | 10% |

Later, you can change the weights:

- 50/50
- 20/80
- 0/100

This helps migrate applications gradually.

## 6. TTL – Time To Live

TTL determines how long DNS responses can be cached by DNS resolvers.

In the lecture, the instructor configures TTL to 3 seconds to demonstrate weighted routing.

| TTL | Meaning |
| --- | --- |
| 3 seconds | Very short caching duration |
| 60 seconds | 1 minute |
| 300 seconds | 5 minutes |

Important:

- Lower TTL means DNS changes can become visible sooner.
- Higher TTL means DNS responses remain cached longer.
- Lower TTL can increase DNS query volume.

The instructor uses 3 seconds only for demonstration, not as a recommended production setting.

## 7. Hands-on Example from the Lecture

The instructor creates three weighted A records.

Domain: `weighted.stephanetheteacher.com`

| AWS Region | Weight | Record ID | TTL |
| --- | --- | --- | --- |
| ap-southeast-1 | 10 | Southeast | 3 sec |
| us-east-1 | 70 | US-East | 3 sec |
| eu-central-1 | 20 | EU | 3 sec |

All records have:

- Same domain name.
- A record type.
- Weighted routing policy.
- Different EC2 public IP addresses.
- Unique Record IDs.

After creating these records, the instructor tests the domain using a browser and the `dig` command.

### Testing Using the dig Command

bash

```bash
dig weighted.stephanetheteacher.com
```

This command displays DNS information, including:

- DNS response.
- Returned IP address.
- TTL.

Repeated queries can return different IP addresses based on the assigned weights.

Important: You may receive the same IP multiple times consecutively. Weighted routing is probabilistic, not round-robin.

## 8. AWS Exam Cheat Sheet

| Question | Answer |
| --- | --- |
| What controls traffic distribution? | Relative weights |
| Must weights add up to 100? | No |
| Can multiple records have the same name? | Yes |
| Must record types be the same? | Yes |
| What identifies each record? | Record ID |
| Can health checks be associated? | Yes |
| What does weight 0 mean? | No normal traffic if other weights are positive |
| What if all weights are zero? | Equal distribution |
| Main use cases? | Load distribution, testing, migration |
| Does it guarantee exact HTTP traffic percentages? | No |

## 9. Quick AWS Exam Revision

- Weighted Routing: Distributes DNS responses based on assigned weights.
- Weight Calculation: Individual weight divided by total weights.
- Weights: Do not need to add up to 100.
- Record ID: Uniquely identifies each weighted record.
- Same DNS Name: All weighted records must have the same name and type.
- Weight 0: Stops normal traffic from going to that record when positive weights exist.
- All Weights 0: All records receive equal probability.
- TTL: Controls DNS caching duration.
- Use Cases: Load distribution, application testing and gradual migration.
- Health Checks: Can be associated with weighted records.

## 10. One-Line Revision

Amazon Route 53 Weighted Routing Policy distributes DNS responses among multiple resources based on their relative weights. It is commonly used for load distribution, application testing, and gradual application migration.



<img width="700" height="362" alt="image" src="https://github.com/user-attachments/assets/35fa5ae5-8266-403d-8010-6ff968ce0796" />



<img width="706" height="236" alt="image" src="https://github.com/user-attachments/assets/4a155e79-fc1c-47ad-9b7f-8725b593fe50" />



<img width="668" height="314" alt="image" src="https://github.com/user-attachments/assets/a174bb99-9423-45c1-96b8-bcb670062dea" />



<img width="851" height="369" alt="image" src="https://github.com/user-attachments/assets/d5474557-15b2-4d17-a4f7-9696c3524fc0" />



<img width="774" height="350" alt="image" src="https://github.com/user-attachments/assets/1fdeb02c-a115-49ca-bfd1-9d8a360ce6d0" />



<img width="657" height="307" alt="image" src="https://github.com/user-attachments/assets/4cdfd5ed-4c7d-4958-b46e-e50257cc7d5d" />

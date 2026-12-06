# AWS Route 53 – Latency-Based Routing Policy

## 1. What is Latency-Based Routing Policy?

Amazon Route 53 Latency-Based Routing Policy routes users to the AWS resource that provides the lowest network latency.

In simple words, Route 53 directs users to the AWS region that provides the fastest response time for them.

This routing policy is useful when application performance and low latency are the main priorities.

### Example

Suppose you deploy your application in three AWS regions:

- US East (us-east-1)
- Europe (eu-central-1)
- Asia Pacific Singapore (ap-southeast-1)

Route 53 evaluates latency and directs users to the region expected to provide the lowest latency.

| User Location | Selected AWS Region |
| --- | --- |
| Germany | eu-central-1 |
| Canada | us-east-1 |
| Hong Kong | ap-southeast-1 |

Important: Route 53 selects a region based on measured network latency, not simply geographical distance.

## 2. How Latency-Based Routing Works

Route 53 maintains latency information for different AWS regions.

When a user sends a DNS query:

1. The user requests a domain name.
2. Route 53 evaluates the user's location and available latency information.
3. Route 53 identifies the AWS region with the lowest latency.
4. Route 53 returns the corresponding resource IP address.
5. The user connects to that resource.

### Architecture Example

Suppose we have two application deployments:

- Application 1 → us-east-1
- Application 2 → ap-southeast-1

Users around the world will be directed to the region that offers the lowest latency.

Example:

- Users with lower latency to US East → US East resource.
- Users with lower latency to Singapore → Singapore resource.

## 3. Important Features of Latency-Based Routing

1. Routes users to the resource with the lowest latency.
2. Supports deployments across multiple AWS regions.
3. Requires specifying the AWS region for each latency record.
4. Can be combined with Route 53 Health Checks.
5. Useful for improving application performance and user experience.

### Why Do We Specify the AWS Region?

When creating a latency-based record, you must select the AWS region associated with that resource.

For example:

| Record | IP Address | AWS Region |
| --- | --- | --- |
| Record 1 | Singapore EC2 IP | ap-southeast-1 |
| Record 2 | US EC2 IP | us-east-1 |
| Record 3 | Europe EC2 IP | eu-central-1 |

AWS cannot necessarily identify the AWS region just by looking at an IP address because the IP could belong to any resource.

Therefore, you must explicitly specify the region.

## 4. Hands-on Example from the Lecture

The instructor creates three A records in Amazon Route 53.

Domain: `latency.stephanetheteacher.com`

| Record Name | AWS Region | Routing Policy | Record ID |
| --- | --- | --- | --- |
| latency.stephanetheteacher.com | ap-southeast-1 | Latency | ap-southeast-1 |
| latency.stephanetheteacher.com | us-east-1 | Latency | us-east-1 |
| latency.stephanetheteacher.com | eu-central-1 | Latency | eu-central-1 |

All three records have:

- Same DNS record name.
- Same record type (A).
- Different EC2 public IP addresses.
- Different AWS regions.
- Latency-based routing policy.

## 5. Testing Latency-Based Routing

The instructor tests the DNS records from different geographical locations.

### Test 1: Europe

The instructor is located in Europe.

- Opens `latency.stephanetheteacher.com`.
- Route 53 returns the IP address of the EC2 instance in `eu-central-1`.
- The application responds from the Europe region.

### Test 2: Canada

The instructor changes the VPN location to Canada.

- Refreshes the website.
- Route 53 returns the US East resource.
- The application responds from `us-east-1`.

### Test 3: Hong Kong

The instructor changes the VPN location to Hong Kong.

- Refreshes the website.
- Route 53 returns the Singapore resource.
- The application responds from `ap-southeast-1`.

### Summary

| User Location | AWS Region Selected |
| --- | --- |
| Europe | eu-central-1 |
| Canada | us-east-1 |
| Hong Kong | ap-southeast-1 |

Important: These are the results observed in the lecture. Actual region selection depends on Route 53's latency measurements and available records.

## 6. Testing Using the dig Command

You can use the `dig` command to check which IP address Route 53 returns.

bash

```bash
dig latency.stephanetheteacher.com
```

The command displays:

- DNS response.
- Returned IP address.
- TTL.

The instructor observes that only one IP address is returned for the DNS query.

If the DNS query is performed from Europe, it returns the Europe resource IP.

If performed from another location, it may return a different resource IP based on latency.

Important: Changing your VPN location does not automatically change the location of other DNS resolvers, such as an AWS CloudShell environment. The DNS resolver's location and caching also matter.

## 7. Latency-Based Routing vs Weighted Routing

This is an important AWS exam comparison.

| Feature | Weighted Routing | Latency-Based Routing |
| --- | --- | --- |
| Main purpose | Control traffic distribution | Minimize network latency |
| Selection method | Relative weights | Lowest latency |
| User location | Not the primary factor | Important |
| Traffic control | Percentage-based DNS responses | Latency-based DNS responses |
| Common use case | Application testing | Global application performance |
| Health checks | Supported | Supported |

### Simple Difference

- Weighted Routing: You decide how much DNS traffic goes to each resource.
- Latency-Based Routing: Route 53 decides which resource provides the lowest latency for the user.

## 8. AWS Exam Cheat Sheet

| Question | Answer |
| --- | --- |
| What is the purpose of latency routing? | Lowest latency |
| What determines the selected region? | Network latency |
| Can it work across multiple AWS regions? | Yes |
| Must you specify the AWS region? | Yes |
| Can health checks be associated? | Yes |
| Does it improve user experience? | Yes, by reducing latency |
| Is geographical distance the only factor? | No |
| Does it return all resource IPs? | Normally returns the selected record's answer |

## 9. Quick AWS Exam Revision

- Latency-Based Routing: Routes users to the AWS resource with the lowest latency.
- Main Goal: Improve application performance.
- AWS Regions: Supports multiple AWS regions.
- Region Selection: Must specify the region for each latency record.
- Health Checks: Can be associated with latency records.
- Common Use Case: Global applications serving users from different geographical locations.
- Testing: Use different client locations and the `dig` command to observe DNS responses.

## 10. One-Line Revision

Amazon Route 53 Latency-Based Routing Policy directs users to the AWS region that provides the lowest network latency, helping improve application performance and user experience.



## Demo

## Record 1
<img width="607" height="319" alt="image" src="https://github.com/user-attachments/assets/7c9eaea2-d1e0-462a-9133-ab439bdd206c" />

<img width="507" height="298" alt="image" src="https://github.com/user-attachments/assets/0d091262-78da-495f-afe6-294b7daf6077" />


## Record 2
<img width="690" height="291" alt="image" src="https://github.com/user-attachments/assets/c443695b-75ed-494f-9d1e-e63377682e47" />





<img width="573" height="108" alt="image" src="https://github.com/user-attachments/assets/77a27d3f-3c9c-4ae7-9f83-1d2b5c82480b" />


<img width="812" height="178" alt="image" src="https://github.com/user-attachments/assets/31bcf668-062a-4843-9d7a-58165fe00079" />


<img width="705" height="162" alt="image" src="https://github.com/user-attachments/assets/d51929c7-6370-4a0a-bb6a-10411aed9d78" />

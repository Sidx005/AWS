# AWS Route 53 Failover Routing Policy

This lecture explains how to configure DNS failover using Amazon Route 53 health checks to achieve high availability and disaster recovery.

Let's break it down step by step.

## 1. Architecture overview

We have three main components:

- Amazon Route 53: Handles DNS requests and decides which EC2 instance to return.
- Primary EC2 instance: The main server that handles normal traffic.
- Secondary EC2 instance: The backup server used when the primary becomes unhealthy.

\[AWS\] 7. AWS Route 53, DNS (Domain Name System), Routing Policies - DEV Community

[dev.to](<https://dev.to/sangwoo_rhie/aws-7-aws-route-53-dns-domain-name-system-routing-policies-lae?utm_source=chatgpt.com>)

## 2. How failover routing works

Route 53 uses health checks to determine whether the primary endpoint is healthy.

| Primary health | DNS response |
| --- | --- |
| Healthy | Primary EC2 instance |
| Unhealthy | Secondary EC2 instance |

Important points:

- A primary failover record must have an associated health check.
- A secondary health check is optional.
- You can have only one primary and one secondary record for a failover record set.
- Route 53 automatically switches the DNS response when the primary becomes unhealthy.

## 3. Hands-on configuration

The example uses two EC2 instances in different AWS regions.

Primary record

- Record name: `failover.stephanetheteacher.com`
- Record type: A
- Region: `eu-central-1`
- Routing policy: Failover
- Failover type: Primary
- TTL: 60 seconds
- Health check: `eu-central-1`
- Record ID: `EU`

PrimarySecondary record

- Record name: `failover.stephanetheteacher.com`
- Record type: A
- Region: `us-east-1`
- Routing policy: Failover
- Failover type: Secondary
- TTL: 60 seconds
- Health check: Optional
- Record ID: `US`

Disaster recovery

Both records have the same DNS name, but different record IDs and destinations.

## 4. Testing the failover

Initially, both health checks are healthy.

Primary: eu-central-1

Healthy

Secondary: us-east-1

Healthy

DNS response

# eu-central-1

Primary EC2 instance receives traffic.

Next, the instructor simulates a failure:

1. Opens the security group of the primary EC2 instance.
2. Removes the inbound HTTP rule on port 80.
3. The Route 53 health check can no longer reach the primary instance.
4. The primary health check becomes unhealthy.
5. Route 53 starts returning the secondary EC2 record.

Primary: eu-central-1

Unhealthy

Secondary: us-east-1

Healthy

DNS response

# us-east-1

Secondary EC2 instance is returned.

The failover happens automatically behind the scenes.

## 5. Recovering the primary instance

To restore normal operation:

1. Go back to the primary EC2 security group.
2. Add the inbound HTTP rule on port 80 again.
3. Wait for the Route 53 health check to become healthy.
4. Route 53 can then return to the primary record.

This is called automatic failback.

## 6. Important AWS exam notes

Remember these concepts for the AWS Solutions Architect exam:

| Concept | Key takeaway |
| --- | --- |
| Primary record | Requires a health check |
| Secondary record | Health check is optional |
| Failover policy | Supports Primary and Secondary |
| TTL | Controls DNS caching duration |
| Health check failure | Triggers failover to secondary |
| Recovery | Can automatically fail back to primary |

One important clarification: Route 53 does not instantly redirect existing connections. It changes DNS responses, and DNS caching can delay when clients start using the secondary endpoint. Also, the secondary instance should be running and have the application and data ready to serve traffic.

## 7. Final takeaway

The main purpose of Route 53 Failover Routing Policy is:

If the primary endpoint becomes unhealthy, automatically return the secondary endpoint in DNS responses.

This is particularly useful for:

- Disaster recovery.
- High availability.
- Business continuity.
- Multi-region application architectures.

Exam tip: Remember the difference:

- Failover = Primary and Secondary.
- Weighted = Distribute traffic by percentage.
- Latency-based = Route users to the lowest-latency region.
- Geolocation = Route users based on their geographic location.

<img width="623" height="381" alt="image" src="https://github.com/user-attachments/assets/fa968f40-8b12-456c-9593-a65ac2ef9246" />



<img width="672" height="382" alt="image" src="https://github.com/user-attachments/assets/4a5d7f73-d3cc-4f17-89a3-561eb84814f6" />

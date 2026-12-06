# Amazon Route 53 – Complete Notes

## 1. What is Amazon Route 53?

Amazon Route 53 is a highly available, scalable, fully managed and authoritative DNS service provided by AWS.

- Highly available: Designed to provide reliable DNS services.
- Scalable: Can handle a large number of DNS queries.
- Fully managed: AWS manages the underlying infrastructure.
- Authoritative DNS: Customers have control over their DNS records and can create, update and delete them.

### What does Route 53 do?

It translates domain names into IP addresses so clients can access AWS resources.

Example:

Client / Browser

Requests example.com

Amazon Route 53

DNS lookup in Hosted Zone

Returns IP: 54.22.33.34

EC2 Instance

Public IP: 54.22.33.34

Flow:

1. Client requests `example.com`.
2. Route 53 checks its DNS records.
3. Route 53 returns the corresponding IP address.
4. Client connects directly to the EC2 instance.

### Important facts

- Route 53 is also a Domain Registrar (you can register domain names).
- Supports health checks for resources.
- Provides a 100% DNS query availability SLA.
- The number 53 refers to the traditional DNS port (UDP/TCP 53).

## 2. DNS Records in Route 53

DNS records define how traffic should be routed for a domain or subdomain.

Each DNS record contains:

| Component | Meaning |
| --- | --- |
| Record Name | Domain or subdomain, e.g. example.com |
| Record Type | A, AAAA, CNAME, NS, etc. |
| Value | IP address or target domain |
| Routing Policy | How Route 53 responds to queries |
| TTL | Time To Live – how long DNS responses are cached |

### Important DNS Record Types (Exam Focus)

Must know1. A Record

Maps a hostname to an IPv4 address.

Example: `example.com → 1.2.3.4`

Must know2. AAAA Record (Quad A)

Maps a hostname to an IPv6 address.

Example: `example.com → 2001:db8::1`

Must know3. CNAME Record

Maps one hostname to another hostname.

Example: `www.example.com → example.com`

Important:

- CNAME cannot be created at the Zone Apex (root domain).
- You cannot create a CNAME for `example.com`.
- You can create a CNAME for `www.example.com`.

Must know4. NS Record (Name Server)

Specifies the DNS name servers responsible for a hosted zone.

These servers answer DNS queries for that domain.

Other supported record types include MX, TXT, SRV, PTR, SOA, CAA and DS.

## 3. What is a Hosted Zone?

A Hosted Zone is a container that holds DNS records.

It defines how traffic should be routed for a domain and its subdomains.

There are two types:

1. Public Hosted Zone
2. Private Hosted Zone

## 4. Public Hosted Zone

A Public Hosted Zone allows DNS queries from clients on the public internet.

Example domain:

`mypublicdomain.com`

Suppose someone requests:

`application1.mypublicdomain.com`

Route 53 can return its corresponding public IP address.

## Public Hosted Zone

Internet / Public Client

Route 53 – Public Hosted Zone

mypublicdomain.com

Public IP Address

Key point: Anyone on the internet can query publicly accessible DNS records.

## 5. Private Hosted Zone

A Private Hosted Zone is used for internal domain names that should only be resolved within associated VPCs.

Example:

`company.internal`

Suppose you have three AWS resources:

- EC2 Web Server: `webapp.example.internal`
- EC2 API Server: `api.example.internal`
- Database: `database.example.internal`

## Private Hosted Zone

AWS VPC

Private network

EC2 Web Server

webapp.example.internal

Route 53 – Private Hosted Zone

Resolves internal DNS records

EC2 API

10.0.0.10

Database

10.0.0.20

Example flow:

1. Web Server requests `api.example.internal`.
2. Route 53 Private Hosted Zone resolves the name.
3. It returns the private IP `10.0.0.10`.
4. Web Server connects to the API Server using its private IP.

Key point: Private Hosted Zones are associated with VPCs. Only resources using an appropriate VPC DNS resolution path can resolve their records.

## 6. Public vs Private Hosted Zone

| Feature | Public Hosted Zone | Private Hosted Zone |
| --- | --- | --- |
| Accessibility | Public internet DNS | Associated VPCs |
| Domain | example.com | company.internal |
| IP address | Public IP | Private IP |
| Purpose | Public websites/apps | Internal resources |
| DNS queries | Public clients | VPC-connected resources |

## 7. Amazon Route 53 Pricing

According to the lecture:

| Service | Cost |
| --- | --- |
| Hosted Zone | $0.50/month (first 25 hosted zones, standard pricing) |
| Domain Registration | Starting around $12/year |

Additional charges may apply for DNS queries, health checks and other features.

Note: Actual domain registration prices vary by domain extension.

## 8. Important AWS Exam Points

## Remember These

- Route 53 is a highly available, scalable, managed DNS service.
- Route 53 is also a domain registrar.
- DNS uses port 53.
- A record = IPv4.
- AAAA record = IPv6.
- CNAME = hostname to another hostname.
- NS = Name Servers.
- Hosted Zone = Container of DNS records.
- Public Hosted Zone = Public DNS resolution.
- Private Hosted Zone = Internal DNS resolution within associated VPCs.
- CNAME cannot be created at the Zone Apex.
- Route 53 supports health checks.
- Route 53 has a 100% DNS query availability SLA.

## 9. Quick Practice – Test Your Understanding

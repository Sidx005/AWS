# AWS API Gateway

## 1. What is API Gateway?

- **Amazon API Gateway** is a serverless service used to create and expose REST APIs to clients.
- Clients send HTTP requests to API Gateway, which forwards them to backend services such as Lambda.
- It acts as a layer between clients and backend services.

**Why use API Gateway instead of directly exposing Lambda or using an Application Load Balancer (ALB)?**

It provides additional features such as:

- Authentication and authorization
- API keys and usage plans
- Request throttling and rate limiting
- API versioning and stages
- Request and response validation and transformation
- Response caching
- API documentation and SDK generation

API Gateway + Lambda provides a fully serverless application without managing infrastructure.

## 2. Key Features

- **WebSocket support:** Enables real-time, two-way communication.
- **API versioning:** Supports multiple API versions without breaking existing clients.
- **Multiple environments:** Supports development, testing and production stages.
- **Security:** Provides multiple authentication and authorization mechanisms.
- **Throttling:** Limits excessive requests from clients.
- **OpenAPI support:** Import and export API definitions using Swagger / OpenAPI 3.0.
- **Request/response transformation:** Modify and validate requests and responses.
- **Caching:** Cache API responses to reduce backend calls.
- **SDK generation:** Generate SDKs and API specifications.

## 3. API Gateway Integrations

API Gateway can integrate with three types of backends:

### A. Lambda Function

- API Gateway invokes a Lambda function.
- Commonly used to expose REST APIs backed by Lambda.
- Useful for building serverless applications.

### B. HTTP Endpoints

- Can expose any existing HTTP endpoint.
- Examples:
  - On-premises HTTP APIs
  - Application Load Balancers (ALB)
- API Gateway adds features such as authentication, caching, API keys and rate limiting.

### C. AWS Services

- API Gateway can directly expose AWS service APIs.
- Examples:
  - Start a Step Functions workflow.
  - Send messages to Amazon SQS.
  - Send records to Kinesis Data Streams.

**Why use this integration?**

Clients can access AWS services through HTTP APIs without requiring direct AWS credentials. API Gateway can provide authentication and request control.

### Example: API Gateway + Kinesis

1. Client sends an HTTP request to API Gateway.
2. API Gateway forwards the data to Kinesis Data Streams.
3. Kinesis Data Streams sends records to Kinesis Data Firehose.
4. Firehose delivers the records to an Amazon S3 bucket in JSON format.

No servers need to be managed in this architecture.

## 4. API Gateway Endpoint Types

There are three endpoint types:

### A. Edge-Optimized (Default)

- Designed for clients distributed globally.
- Requests are routed through CloudFront Edge Locations to improve latency.
- API Gateway itself remains deployed in a single AWS Region.

### B. Regional

- Designed for clients located primarily in the same Region as the API Gateway.
- Does not use CloudFront Edge Locations by default.
- You can create your own CloudFront distribution for additional control over distribution and settings.

### C. Private

- Not publicly accessible.
- Can only be accessed from within your VPC.
- Uses Interface VPC Endpoints (ENIs).
- Access can be controlled using a resource policy.

## 5. API Gateway Security

API Gateway supports multiple ways to authenticate users:

| Method            | Use case                                                      |
| ----------------- | ------------------------------------------------------------- |
| IAM Roles         | Internal applications, such as applications running on EC2    |
| Amazon Cognito    | External users, such as mobile and web application users      |
| Custom Authorizer | Implement custom authentication logic using a Lambda function |

## 6. Custom Domain and HTTPS

API Gateway supports custom domain names with HTTPS using **AWS Certificate Manager (ACM)**.

**Certificate Region requirements:**

- **Edge-Optimized endpoint:** ACM certificate must be in `us-east-1`.
- **Regional endpoint:** ACM certificate must be in the same Region as the API Gateway stage.

**Route 53 configuration:**

Create a DNS record pointing your custom domain to API Gateway:

- CNAME record, or
- A-Alias record.

## Quick Revision

| Topic                   | Key point                                         |
| ----------------------- | ------------------------------------------------- |
| API Gateway             | Serverless service for creating and exposing APIs |
| Lambda integration      | Exposes Lambda functions through HTTP APIs        |
| HTTP integration        | Connects existing HTTP endpoints                  |
| AWS Service integration | Directly invokes AWS services                     |
| Edge-Optimized          | Uses CloudFront Edge Locations                    |
| Regional                | Serves clients primarily within the same Region   |
| Private                 | Accessible only from within a VPC                 |
| IAM                     | Suitable for internal applications                |
| Cognito                 | Suitable for external application users           |
| Custom Authorizer       | Uses Lambda for custom authentication             |
| ACM                     | Provides HTTPS certificates                       |
| Route 53                | Points custom domains to API Gateway              |

Add REST versus HTTP APIsClarify stages versus API versioning

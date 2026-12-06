# AWS API Gateway – Logging, Tracing, Monitoring & Throttling

## 1. CloudWatch Logs

API Gateway integrates with Amazon CloudWatch Logs to capture information about API requests and responses.

- Logs can contain request and response information.
- Logging is configured at the Stage level.
- You can configure different logging levels.
- Logging can be overridden for individual APIs/methods, depending on the API Gateway type and configuration.

### Log levels

| Level | Description |
| --- | --- |
| ERROR | Logs errors only |
| INFO | Logs informational events |
| DEBUG | Provides detailed debugging information |

Important Be careful when enabling detailed logging. Request and response data may contain sensitive information, such as passwords, tokens, or personal information. Avoid logging sensitive payloads.

### Request flow

text

```text
Client
  |
  v
API Gateway
  |
  +----> CloudWatch Logs (Request information)
  |
  v
Backend (Lambda / HTTP)
  |
  v
API Gateway
  |
  +----> CloudWatch Logs (Response information)
  |
  v
Client
```

Remember: CloudWatch Logs help you understand what happened during API requests.

## 2. AWS X-Ray – Distributed Tracing

AWS X-Ray provides distributed tracing to understand how requests travel through your application.

When enabled for API Gateway and Lambda, you can trace the request across both services.

- Identify where requests spend their time.
- Find performance bottlenecks.
- Identify errors across services.
- Understand the complete request journey.

text

```text
Client
  |
  v
API Gateway
  |
  v
Lambda
  |
  v
Database / Other AWS Services
```

X-Ray helps you understand the complete request path rather than looking at individual service logs.

Exam tip:

- CloudWatch Logs = Logging.
- AWS X-Ray = Distributed tracing.

## 3. API Gateway – CloudWatch Metrics

API Gateway publishes monitoring metrics to CloudWatch.

Metrics are available per API Stage.

You can also enable detailed CloudWatch metrics for more granular monitoring.

### Important metrics for the exam

| Metric | Meaning |
| --- | --- |
| CacheHitCount | Number of requests served from cache |
| CacheMissCount | Number of requests not served from cache |
| IntegrationLatency | Time taken by API Gateway to receive a response from the backend |
| Latency | Total time taken from receiving the client request to returning the response |
| 4XXError | Number of client-side errors |
| 5XXError | Number of server-side errors |

### CacheHitCount vs CacheMissCount

- High CacheHitCount generally means your cache is being used effectively.
- High CacheMissCount generally means more requests are reaching the backend instead of being served from cache.

### IntegrationLatency vs Latency

This is particularly important for the AWS exam.

IntegrationLatency

Time between API Gateway forwarding the request to the backend and receiving the backend response.

Latency

Total time between API Gateway receiving the client request and returning the response to the client.

Includes:

- Authorization and authentication.
- Cache processing.
- Request/response mapping.
- Backend integration time.
- Other API Gateway processing.
  Remember\\\[ \\text{Latency} \\geq \\text{IntegrationLatency} \\\]

### Example

Suppose:

- Authentication takes 20 ms.
- API Gateway processing takes 10 ms.
- Backend processing takes 200 ms.
- Response processing takes 10 ms.

Then:

- IntegrationLatency = 200 ms.
- Latency = 240 ms.

The difference tells you how much time is being spent outside the backend integration.

## 4. API Gateway Timeout

For the traditional API Gateway integration timeout discussed in the course:

- Default integration timeout is 29 seconds.
- If the backend does not respond within the configured timeout, API Gateway returns a timeout error.
- The typical response is 504 Gateway Timeout.

Exam tip: Don't confuse IntegrationLatency with Latency. Both can indicate performance problems, but IntegrationLatency focuses on the backend integration.

Note: The 29-second limit is not universal for every API Gateway configuration. Regional and private REST APIs can support higher integration timeouts in eligible configurations.

## 5. API Gateway Throttling

API Gateway provides throttling to control the number of requests your APIs receive.

### Account-level throttling

Default account-level throttle quota:

# 10,000

Requests per second (RPS)

- Applies across APIs in an AWS account and Region.
- It is a soft limit.
- You can request a quota increase.
- One heavily used API can consume shared capacity and affect other APIs.

### Throttling at different levels

| Level | Purpose |
| --- | --- |
| Account level | Limits requests across APIs |
| Stage level | Controls traffic for a particular stage |
| Method level | Controls traffic for a particular API method |
| Usage plan | Controls traffic for individual API customers/API keys |

These limits help prevent one API, customer, or method from consuming all available capacity.

## 6. What happens when throttling occurs?

API Gateway returns:

429 – Too Many RequestsThis indicates that the client has exceeded the allowed request rate or quota.

### How should clients retry?

Use Exponential Backoff.

Instead of retrying immediately, progressively increase the delay between retries.

Example:

| Attempt | Wait time |
| --- | --- |
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |

You can also add random jitter to prevent multiple clients from retrying simultaneously.

## 7. API Gateway Error Codes

One of the most important exam topics.

### 4XX – Client-side errors

These indicate a problem with the client request, authorization, or request limits.

| Error | Meaning |
| --- | --- |
| 400 | Bad Request |
| 403 | Forbidden / Access Denied |
| 429 | Too Many Requests / Throttling |

Examples:

- Invalid request parameters.
- Access denied by authorization policies.
- AWS WAF blocks a request.
- API quota exceeded.

### 5XX – Server-side errors

These generally indicate backend or integration failures.

| Error | Meaning |
| --- | --- |
| 502 | Bad Gateway |
| 503 | Backend service unavailable |
| 504 | Gateway Timeout |

Examples:

- 502: Lambda proxy integration returns an invalid response or encounters an integration error.
- 503: Backend service is unavailable.
- 504: API Gateway times out waiting for the backend.

## 8. AWS Exam Revision – Quick Cheat Sheet

| Concept | Remember this |
| --- | --- |
| CloudWatch Logs | Request and response logging |
| X-Ray | Distributed tracing |
| CacheHitCount | Requests served from cache |
| CacheMissCount | Requests not served from cache |
| IntegrationLatency | Backend integration response time |
| Latency | Total API Gateway response time |
| Account throttle | Default 10,000 RPS |
| 429 | Too many requests |
| 400 | Bad request |
| 403 | Access denied |
| 502 | Bad Gateway |
| 503 | Backend unavailable |
| 504 | Integration timeout |
| Exponential Backoff | Retry with increasing delays |

## 9. Test Your AWS Knowledge

Practice questions

6/6 answered

1. Which AWS service provides distributed tracing for API Gateway and Lambda?

CloudWatch Logs

1 AWS X-Ray

ElastiCache

CloudTrail

Correct

X-Ray traces requests across multiple services.

2. Which metric measures the time taken by API Gateway to receive a response from the backend?

0 Latency

CacheHitCount

IntegrationLatency

5XXError

Incorrect — IntegrationLatency

IntegrationLatency measures backend integration time.

3. What HTTP status code is returned when API Gateway throttles a request?

400

403

2 429

504

Correct

429 means Too Many Requests.

4. Which metric represents the total time from API Gateway receiving a request until returning a response?

0 IntegrationLatency

Latency

CacheMissCount

4XXError

Incorrect — Latency

Latency includes integration time and API Gateway processing.

5. What does a 504 error generally indicate?

Invalid client request

Access denied

2 Backend timeout

Quota exceeded

Correct

504 indicates Gateway Timeout.

6. Which logging level provides the most detailed information?

ERROR

INFO

2 DEBUG

WARN

Correct

DEBUG provides the most detailed logging information.

# 4 / 6

 Try again

Final exam takeaway: CloudWatch tells you what happened, X-Ray tells you where it happened, CloudWatch Metrics tell you how the API is performing, and throttling controls how much traffic your API accepts.

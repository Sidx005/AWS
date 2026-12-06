## Caching API Responses
- Caching reduces the number of calls made to the backend.
- IF the cache check misses then the call goes to the backend.
- Default **TTL** (time to live) is 300 seconds (min:0s, max: 3600s);
- Caches are defined per stage
- Possible to override cache settings per method
- Cache encryption option
- Cache capacity between 0.5GB to 237GB
- Cache is expensive, makes sense in production, may not make sense in dev/test.

  <img width="244" height="306" alt="image" src="https://github.com/user-attachments/assets/702a22c1-6668-41a6-a65b-9597d1f417ea" />


- Able to flush the entire cache (invalidate it) immediately
- Clients can invalidate the cache with header: Cache-Control: max-age=0 (with proper IAM authorization)
- If you don't impose an InvalidateCache Policy , any clint can invalidate the API cache.
- ```code
  {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [ "execute-api:InvalidateCache" ],
            "Resource": ["arn:...:api-id/stage-name/GET/resource-path-speicifier"]

        }
  ]
  }
  ```



**Stage Settings of Amazon API Gateway (REST API)**. 

<img width="454" height="309" alt="image" src="https://github.com/user-attachments/assets/85a0f76f-8188-407c-9ed5-52ba5a95c3b4" />


It contains settings for controlling API traffic, monitoring, and caching.

Let's understand each setting.

## **1. Detailed metrics**

Disabled

- By default, API Gateway sends stage-level metrics to Amazon CloudWatch.
- Enabling detailed metrics provides additional method-level metrics.
- You can monitor individual API methods such as `GET`, `POST`, and `DELETE`.
- Useful for identifying which API endpoint has performance or traffic issues.

**Example:** You can monitor how many requests `/users` receives compared to `/orders`.

## **2. Throttling**

Enabled

Throttling controls how many requests clients can send to your API.

It has two settings:

**Rate: 10,000 requests per second**

- Maximum average request rate allowed.
- Here, API Gateway is configured to allow up to 10,000 requests per second.

**Burst: 5,000 requests**

- Controls the number of requests that can be accommodated in a short traffic spike.
- Think of it as a temporary buffer for sudden increases in traffic.

**Example:**

Suppose your API normally receives 2,000 requests per second.

Suddenly, 4,000 requests arrive within a short period.

Burst capacity helps accommodate temporary spikes rather than immediately rejecting requests.

If clients exceed the configured throttling limits, API Gateway can return:

`429 Too Many Requests`

**Remember:**

- Rate = sustained request rate.
- Burst = temporary spike capacity.

These are throttling limits, not guaranteed processing capacity.

## **3. Enable method cache**

Enabled

API Gateway can cache responses from your backend.

Instead of invoking the backend every time a client requests the same resource, API Gateway can return a previously cached response.

**Example:**

Consider this API:

`GET /products`

Without caching:

1. Client sends request.
2. API Gateway invokes Lambda.
3. Lambda fetches products from DynamoDB.
4. Response is returned.

With caching:

1. First request invokes Lambda.
2. API Gateway stores the response in its cache.
3. Subsequent requests can receive the cached response without invoking Lambda.

Benefits:

- Reduces backend invocations.
- Improves response time.
- Reduces backend workload.

### **Encrypt cache data**

Enabled

Encrypts data stored in the API Gateway cache.

This provides additional protection for cached responses.

### **Cache time-to-live (TTL)**

Currently set to `0`.

TTL determines how long a cached response remains valid.

For example:

| TTL          | Meaning                      |
| ------------ | ---------------------------- |
| 0 seconds    | Caching effectively disabled |
| 60 seconds   | Cache response for 1 minute  |
| 300 seconds  | Cache response for 5 minutes |
| 3600 seconds | Cache response for 1 hour    |

Once the TTL expires, API Gateway needs to fetch a fresh response from the backend.

## **4. Per-key cache invalidation**

This section controls how individual cache entries can be invalidated.

### **Require authorization**

Enabled

Requires clients to be authorized before they can request cache invalidation.

Why?

Imagine a client sends a request with a cache-control header asking API Gateway to invalidate a cached response.

You don't want every client to be able to invalidate the cache because it could increase backend traffic.

Authorization restricts this capability.

### **Handle unauthorized requests**

Currently selected:

`Ignore cache control header; Add a warning in response header`

This determines what happens when an unauthorized client attempts to invalidate cached data.

In this configuration:

1. API Gateway ignores the client's cache invalidation request.
2. The cached response is not invalidated.
3. A warning is added to the response header.

## **Quick revision**

| Setting                      | Purpose                                                |
| ---------------------------- | ------------------------------------------------------ |
| Detailed metrics             | Monitor individual API methods in CloudWatch           |
| Rate                         | Control sustained requests per second                  |
| Burst                        | Handle temporary traffic spikes                        |
| Method cache                 | Store backend responses                                |
| Encrypt cache data           | Protect cached information                             |
| TTL                          | Determine how long responses remain cached             |
| Require authorization        | Restrict cache invalidation to authorized clients      |
| Handle unauthorized requests | Define behavior for unauthorized invalidation attempts |

## **Important AWS exam concepts**

Remember these three distinctions:

1. **Throttling** protects your API and backend from excessive incoming traffic.
2. **Caching** improves performance and reduces unnecessary backend invocations.
3. **CloudWatch metrics** help you monitor API performance and usage.

One important distinction: API Gateway caching is primarily a REST API feature. HTTP APIs do not offer the same built-in stage caching functionality.

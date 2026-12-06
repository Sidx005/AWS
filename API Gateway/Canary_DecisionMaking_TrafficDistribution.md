Great question\! API Gateway itself decides whether a request goes to v1 or v2. You don't manually assign individual users.

## 1. Who decides?

AWS API Gateway manages the traffic distribution using the Canary traffic percentage configured on the Stage.

For example, suppose you configure:

- Stage (v1): 90%
- Canary (v2): 10%

API Gateway distributes incoming requests according to that percentage.

Incoming API requests

API Gateway – Production Stage

# 90%

Stage

Lambda v1

# 10%

Canary

Lambda v2

## 2. How does it decide?

API Gateway uses traffic distribution to route requests between the stage deployment and canary deployment.

For example, imagine 1,000 API requests arrive.

| Destination | Approximate requests |
| --- | --- |
| v1 (90%) | 900 |
| v2 (10%) | 100 |

The distribution is probabilistic, so you shouldn't expect exactly 900 and 100 requests in every small batch.

## 3. Does it remember users?

An important distinction:

Suppose the same user makes five API requests.

text

```text
User A
  |
  |--- Request 1 → v1
  |--- Request 2 → v2
  |--- Request 3 → v1
  |--- Request 4 → v1
  |--- Request 5 → v2
```

The user can potentially hit different versions on different requests.

Canary traffic percentage does not mean 10% of users are permanently assigned to v2.

It controls the percentage of requests routed to the canary deployment.

## 4. AWS Exam takeaway

Remember:

- API Gateway decides the traffic distribution.
- You configure the canary percentage.
- The existing stage deployment receives the remaining traffic.
- Canary receives the configured percentage.
- Requests are not necessarily sticky to a particular version or user.

One-line interview answer:

"API Gateway distributes incoming requests between the existing stage deployment and the canary deployment based on the configured canary traffic percentage. It is request-based traffic distribution, not necessarily user-based assignment."

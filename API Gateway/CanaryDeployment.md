# AWS API Gateway – Canary Deployment

## 1. What is Canary Deployment?

Canary deployment is a deployment strategy in which you release a new API version to a small percentage of users first, while the remaining users continue using the existing version.

This allows you to test a new deployment in production before making it available to everyone.

For example:

- Existing version (v1): 90% of traffic.
- New version (v2): 10% of traffic.

If everything works correctly, you promote the canary deployment to 100%.

Canary Deployments in AWS API Gateway: A Step-by-Step Guide | by Shiv Pal Singh Kaundal | Medium

[medium.com](<https://medium.com/%40shivkaundal/canary-deployments-in-aws-api-gateway-a-step-by-step-guide-a7899dce4c05?utm_source=chatgpt.com>)

## 2. Demo – Setting up Canary Deployment

The demonstration uses API Gateway with Lambda integration.

### Step 1: Create an API resource

Create a new resource:

text

```text
Resource: canary-demo
Method: GET
Integration: Lambda Proxy Integration
Lambda: stage-variables-get
```

### Step 2: Create Lambda versions

The Lambda function has two published versions.

| Lambda version | Response |
| --- | --- |
| Version 1 | Hello from Lambda v1 |
| Version 2 | Hello from Lambda v2 |

Initially, configure API Gateway to invoke Lambda version 1.

text

```text
stage-variables-get:1
```

Important: The `:1` specifies the published Lambda version.

### Step 3: Test the API

Before deploying, test the GET method.

Expected response:

text

```text
Hello from Lambda v1
```

This confirms that the API is invoking Lambda version 1.

### Step 4: Deploy API to a stage

Create a new API Gateway stage:

text

```text
Stage name: canary
```

The API is now accessible through its invoke URL.

Example:

text

```text
https://api-id.execute-api.region.amazonaws.com/canary/canary-demo
```

Expected response:

text

```text
Hello from Lambda v1
```

### Step 5: Create a Canary

Go to:

text

```text
API Gateway
  → Stages
    → canary
      → Canary
        → Create Canary
```

Configure the traffic distribution:

| Deployment | Traffic |
| --- | --- |
| Current stage (v1) | 50% |
| Canary deployment | 50% |

In a real production environment, you might start with 5% or 10%.

For demonstration purposes, the instructor uses 50%.

## 3. Deploy the New Version to Canary

Now update the Lambda integration.

Previously:

text

```text
stage-variables-get:1
```

Change it to:

text

```text
stage-variables-get:2
```

Test the method again.

Expected response:

text

```text
Hello from Lambda v2
```

Now deploy the API changes, selecting the Canary deployment option.

Canary Deployments in AWS API Gateway: A Step-by-Step Guide | by Shiv Pal Singh Kaundal | Medium

[medium.com](<https://medium.com/%40shivkaundal/canary-deployments-in-aws-api-gateway-a-step-by-step-guide-a7899dce4c05?utm_source=chatgpt.com>)

The result:

- Existing stage deployment continues serving v1.
- Canary deployment serves v2.
- Traffic is distributed according to the configured percentage.

With a 50/50 split:

text

```text
                 API Gateway
                      |
              Traffic Distribution
                 /         \
              50%           50%
               |             |
          Current Stage    Canary
               |             |
          Lambda v1       Lambda v2
```

## 4. Verify Canary Deployment

Refresh the API endpoint multiple times.

You should receive responses from both versions:

text

```text
Hello from Lambda v1
Hello from Lambda v2
Hello from Lambda v1
Hello from Lambda v2
```

This demonstrates that API Gateway is distributing traffic between the existing deployment and the canary deployment.

Note: A 50/50 traffic split is probabilistic, not a guarantee that every two consecutive requests will produce one response from each version.

## 5. Promote Canary to Production

Once you have verified that the new deployment works correctly, you can promote the canary.

Go to:

text

```text
API Gateway
  → Stages
    → canary
      → Canary
        → Promote Canary
```

Promotion makes the canary deployment the new stage deployment.

Traffic distribution becomes:

| Deployment | Traffic |
| --- | --- |
| Previous version (v1) | 0% |
| New version (v2) | 100% |

Now every request should return:

text

```text
Hello from Lambda v2
```

Canary promoted## 6. Complete Canary Deployment Flow

1. Create API resource
   Create a GET method with Lambda proxy integration.
2. Configure existing version
   Point the integration to Lambda v1.
3. Deploy to a stage
   Create the API Gateway stage.
4. Enable Canary
   Configure traffic distribution, such as 90/10.
5. Update integration
   Point the new deployment to Lambda v2.
6. Deploy to Canary
   Send a percentage of traffic to the new deployment.
7. Monitor and test
   Check errors, latency, and application behavior.
8. Promote Canary
   Make the canary deployment the new stage deployment.

## 7. AWS Exam – Important Points

| Question | Answer |
| --- | --- |
| What is Canary deployment? | Gradually releasing a new API version to a percentage of users |
| Where is Canary configured? | API Gateway Stage |
| Can you control traffic percentage? | Yes |
| Can you test a new deployment without sending all traffic to it? | Yes |
| What happens when Canary is promoted? | Canary deployment becomes the stage deployment |
| What happens to traffic after promotion? | 100% goes to the promoted deployment |
| Can you use Lambda versions? | Yes |

### Canary vs Blue-Green Deployment

- Canary: Gradually shifts a percentage of traffic to the new version.
- Blue-Green: Maintains two separate environments and switches traffic from the old environment to the new environment.

Remember for the AWS exam:

Canary deployment in API Gateway allows you to test a new API deployment with a controlled percentage of production traffic before promoting it to the main stage.

The most important keywords are:

- Traffic percentage.
- Stage-level configuration.
- Canary deployment.
- Monitoring.
- Promote Canary.
- 100% traffic to the new deployment.


# STAGE & CANARY
In AWS API Gateway, Stage and Canary are not two separate environments in the same sense. A Canary is an additional deployment associated with an existing Stage.

Let's understand the difference.

## 1. What is a Stage?

A Stage represents a named environment or deployment of your API.

For example:

- `dev` – Development environment.
- `test` – Testing environment.
- `prod` – Production environment.

Each stage points to a particular API deployment.

Example:

text

```text
API Gateway
    |
    |--- dev
    |--- test
    |--- prod
```

Each stage can have its own:

- Invoke URL.
- Logging and monitoring configuration.
- Throttling settings.
- Stage variables.
- Deployment configuration.

## 2. What is Canary?

Canary allows you to test a new deployment alongside the existing deployment of a stage.

It distributes a percentage of traffic to the new deployment while the rest continues using the existing deployment.

Example:

text

```text
                 API Gateway
                      |
                  PROD Stage
                      |
               Traffic Split
                 /       \
              90%         10%
               |           |
          Stage Version   Canary
              (v1)         (v2)
```

- 90% of requests go to the existing deployment.
- 10% go to the new deployment.

If the new deployment works correctly, promote it.

## 3. Stage vs Canary – Comparison

| Feature | Stage | Canary |
| --- | --- | --- |
| Purpose | Represents an API deployment environment | Tests a new deployment |
| Deployment | Holds the current deployment | Holds an additional deployment |
| Traffic | Receives normal stage traffic | Receives configured percentage |
| Configuration | Has its own settings | Has canary-specific settings |
| URL | Has an invoke URL | Shares the stage invoke URL |
| Promotion | Not applicable | Can be promoted to the stage |
| Example | Production v1 | Testing v2 with 10% traffic |

## 4. Real-world example

Imagine you have an e-commerce API.

Your current production API is running successfully.

Without Canary:

You deploy v2 directly to production.

text

```text
Users → Production → API v2
```

If v2 has bugs, potentially all users are affected.

With Canary:

You deploy v2 as a canary.

text

```text
                 Production Stage
                       |
                 Traffic Split
                  /         \
                90%          10%
                 |            |
               API v1       API v2
```

You monitor the new version.

If everything works:

text

```text
Promote Canary
      |
      v
Production → API v2 (100%)
```

If something goes wrong, you can disable the canary and keep the original stage deployment serving traffic.

## 5. Important AWS Exam Point

Remember this- Stage = Where your API deployment lives.
- Canary = A mechanism to test a new deployment using a percentage of traffic.
- Promote Canary = Make the canary deployment the new stage deployment.

Think of it this way:

A Stage is your production environment, while Canary is your controlled experiment inside that production stage.

## DEMO

<img width="811" height="646" alt="image" src="https://github.com/user-attachments/assets/9448979d-1374-46dd-a3bf-2e79dc6aef86" />


<img width="633" height="323" alt="image" src="https://github.com/user-attachments/assets/c5f700ea-c3ec-48de-8b04-e07ca4067202" />



<img width="707" height="407" alt="image" src="https://github.com/user-attachments/assets/76073b33-183d-45e3-baf4-d4568c00fba0" />


<img width="672" height="421" alt="image" src="https://github.com/user-attachments/assets/d749916b-2e81-4f56-a4c2-88b874e78f89" />

<img width="616" height="277" alt="image" src="https://github.com/user-attachments/assets/18d5b342-0b80-4e68-8b56-ce94a29711ce" />



### Deploy api in stage

<img width="575" height="354" alt="image" src="https://github.com/user-attachments/assets/16d20e3c-bf1e-4279-9e77-9b3bd8a70e13" />



### Demo of the deployed api

<img width="512" height="151" alt="image" src="https://github.com/user-attachments/assets/346dcfbc-98a1-468e-ab78-2cd53b2e914f" />



### Create a Canary


<img width="717" height="357" alt="image" src="https://github.com/user-attachments/assets/54e6070f-6194-41a6-afc4-8392e02f1228" />


<img width="512" height="327" alt="image" src="https://github.com/user-attachments/assets/40eec2c5-0596-4548-9f9b-4f3f92ace2a8" />


## Canary Demo (Switches btw v1 and v2 )

1. V1:
<img width="443" height="108" alt="image" src="https://github.com/user-attachments/assets/7c035034-ab21-49bd-a7b6-f6ae6bae2d2c" />



2. V2:

<img width="562" height="118" alt="image" src="https://github.com/user-attachments/assets/628a51ae-b86c-4fea-b163-8262bd61ab49" />


## Promote a Canary to Deployment ie make it available to all the users


<img width="427" height="169" alt="image" src="https://github.com/user-attachments/assets/5627806a-f3e0-4a13-9363-4ccc46b6b7ce" />

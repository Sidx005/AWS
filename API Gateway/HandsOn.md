# API Gateway 

# AWS API Gateway

## 1. What is API Gateway?

- **Amazon API Gateway** is a serverless service used to create and expose APIs to clients.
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

## 2. REST APIs vs HTTP APIs

API Gateway provides two main options for building HTTP-based APIs:

| Feature | REST API | HTTP API |
|---|---|---|
| Complexity | More feature-rich | Simpler and lightweight |
| Cost | More expensive | Lower cost |
| Performance | Standard | Lower latency |
| API keys and usage plans | Supported | Not supported |
| Request/response transformation | Advanced support | Limited |
| Caching | Supported | Not supported |
| Authentication | IAM, Cognito, Lambda authorizers | IAM, JWT, Lambda authorizers |
| Private endpoints | Supported | Not supported |
| Best suited for | Advanced API management | Simple, low-cost APIs |

- **REST API:** Choose when you need advanced features such as API keys, usage plans, caching and detailed request validation.
- **HTTP API:** Choose when you need a simpler, lower-cost API with lower latency.

## 3. Key Features

- **WebSocket support:** Enables real-time, two-way communication.
- **API versioning:** Supports multiple API versions without breaking existing clients.
- **Multiple environments:** Supports development, testing and production stages.
- **Security:** Provides multiple authentication and authorization mechanisms.
- **Throttling:** Limits excessive requests from clients.
- **OpenAPI support:** Import and export API definitions using Swagger / OpenAPI 3.0.
- **Request/response transformation:** Modify and validate requests and responses.
- **Caching:** Cache API responses to reduce backend calls.
- **SDK generation:** Generate SDKs and API specifications.

## 4. API Gateway Integrations

API Gateway can integrate with three types of backends:

### A. Lambda Function

- API Gateway invokes a Lambda function.
- Commonly used to expose APIs backed by Lambda.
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

## 5. API Gateway Endpoint Types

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

## 6. Creating a REST API and Integrating Lambda

### Step 1: Create a REST API

1. Open the API Gateway console.
2. Select **REST API** and click **Build**.
3. Choose how to create the API:
   - New API
   - Import an OpenAPI definition
   - Clone an existing API
   - Start with an example API
4. Select **New API**.
5. Enter the API name, for example `MyFirstAPI`.
6. Choose the endpoint type. In this example, select **Regional**.
7. Create the API.

### Step 2: Create a Lambda Function

Create a Lambda function named `api-gateway-route-gets`.

- Runtime: Python 3.11 (or another supported Python runtime).
- Add the following code:

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json"
        },
        "body": json.dumps("Hello from Lambda")
    }
```

8. Deploy the function.
9. Create a test event and test the function.
10. Verify that it returns `Hello from Lambda` with status code `200`.

### Step 3: Integrate Lambda with API Gateway

1. Go back to API Gateway.
2. Select the root resource `/`.
3. Click **Create method**.
4. Select the HTTP method **GET**.
5. Choose the integration type **Lambda function**.
6. Select the Lambda Region.
7. Enter the Lambda function name or ARN.
8. Enable **Lambda proxy integration**.
9. Create the method.

**What is Lambda Proxy Integration?**

- It passes the incoming request information to Lambda.
- Lambda receives the request details through the `event` object.
- Lambda returns a response containing the status code, headers and body.
- API Gateway interprets the returned response and sends it back to the client.

**Important: API Gateway timeout**

- Default integration timeout for a Regional REST API is 29 seconds.
- API Gateway has its own timeout limit, independent of the Lambda function timeout.
- Some API types and configurations support higher limits, but the default is 29 seconds.

### Step 4: Lambda Permissions

When creating the Lambda integration, API Gateway automatically adds permission to invoke the Lambda function.

This is done through the Lambda function's **resource-based policy**.

The policy allows API Gateway to invoke the function, restricted to the relevant API and method/resource.

You can verify this in:

Lambda → Configuration → Permissions → Resource-based policy.

### Step 5: Test the API

1. Select the GET method in API Gateway.
2. Open the **Test** section.
3. Click **Test** without providing any query parameters or headers.
4. Check the response.

Expected result:

```json
{
  "statusCode": 200,
  "body": "\"Hello from Lambda\""
}
```

The response includes:
- Status code: `200`
- Body: `Hello from Lambda`
- Content-Type: `application/json`

API Gateway also provides execution logs that help debug requests and responses.

## 7. Understanding the Lambda Event

To inspect what API Gateway sends to Lambda, add:

```python
print(event)
```

Deploy the function and invoke it again through API Gateway.

Then open:

Lambda → Monitor → CloudWatch Logs → Latest Log Stream.

The event contains information such as:

| Field | Description |
|---|---|
| `resource` | API resource path |
| `path` | Actual request path |
| `httpMethod` | HTTP method, such as GET |
| `headers` | Request headers |
| `queryStringParameters` | Query string parameters |
| `body` | Request body, if provided |

Lambda can use this information to process the request and generate an appropriate response.

## 8. Creating Additional Resources and Routes

An API can have multiple resources, each connected to a different Lambda function.

Example:

| Resource | Method | Lambda Function | Response |
|---|---|---|---|
| `/` | GET | `api-gateway-route-gets` | Hello from Lambda |
| `/houses` | GET | `houses` | Hello from my pretty house |

### Steps to create `/houses`

1. Select the root resource `/`.
2. Click **Create resource**.
3. Enter the resource name `houses`.
4. Create the resource.
5. Select `/houses` and create a **GET** method.
6. Choose Lambda function integration with proxy integration enabled.
7. Create a separate Lambda function named `houses`.
8. Add and deploy the following code:

```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json"
        },
        "body": json.dumps("Hello from my pretty house")
    }
```

9. Copy the Lambda ARN and configure it in the API Gateway integration.
10. Create the method and test it.

The `/houses` GET method now invokes a different Lambda function.

## 9. Deploying the API

Testing a method inside the API Gateway console does not make it publicly accessible through the API's invoke URL.

You must deploy the API.

Steps:

1. Click **Deploy API**.
2. Select **New Stage**.
3. Enter the stage name `dev`.
4. Deploy the API.
5. Copy the generated **Invoke URL**.

A stage represents a deployed environment, such as `dev`, `test` or `prod`.

### Accessing the API

Suppose the invoke URL is:

`https://<api-id>.execute-api.<region>.amazonaws.com/dev`

| Request URL | Lambda invoked | Response |
|---|---|---|
| `/dev` | Root GET Lambda | Hello from Lambda |
| `/dev/houses` | Houses GET Lambda | Hello from my pretty house |
| `/dev/wrong` | No matching resource/method | Error response |

If you visit an invalid route, API Gateway may return:

`{"message": "Missing Authentication Token"}`

This usually means the requested resource or HTTP method does not match a deployed API route.

## 10. Complete Architecture

```text
                 Client / Browser
                        |
                        | HTTP GET
                        v
                 API Gateway
                  MyFirstAPI
                        |
                 Stage: dev
                        |
              +---------+---------+
              |                   |
          GET /               GET /houses
              |                   |
              v                   v
       Lambda Function      Lambda Function
       api-gateway-         houses
       route-gets               |
              |                 |
              v                 v
       Hello from Lambda   Hello from my
                            pretty house
              |                   |
              +---------+---------+
                        |
                        v
                 HTTP Response
                    to Client
```

## Quick Revision

| Concept | Key point |
|---|---|
| REST API | Feature-rich API Gateway option |
| Regional endpoint | API deployed in one Region |
| GET method | Retrieves data or a resource |
| Lambda integration | Connects an API method to Lambda |
| Proxy integration | Passes request details to Lambda and interprets its response |
| Lambda resource policy | Allows API Gateway to invoke Lambda |
| `event` | Contains request information sent to Lambda |
| CloudWatch Logs | Used to inspect Lambda execution logs |
| Resource | A path such as `/houses` |
| Method | HTTP operation such as GET |
| Stage | A deployed API environment, such as `dev` |
| Invoke URL | URL used by clients to access the deployed API |

**Important distinction:** Creating an API and testing its methods is not the same as deploying it. Deploy the API to a stage before accessing it through its invoke URL.




## Hands On


**1. Go to console > API Gateway**

<img width="592" height="303" alt="image" src="https://github.com/user-attachments/assets/5b3ef8b0-92a7-480d-86ab-73c8a256b998" />



**2. Build REST API**

<img width="526" height="360" alt="image" src="https://github.com/user-attachments/assets/7f63e54a-6ed4-4427-819d-7fafe7fe6d52" />


<img width="449" height="341" alt="image" src="https://github.com/user-attachments/assets/f7746e28-eb9f-4d8d-8e88-74b8041b4252" />


<img width="511" height="290" alt="image" src="https://github.com/user-attachments/assets/c1e0b7b1-9208-4da7-829b-024d1422903d" />


<img width="503" height="313" alt="image" src="https://github.com/user-attachments/assets/964dafcc-d9dd-448f-b8e3-b085f3984cd2" />


<img width="462" height="264" alt="image" src="https://github.com/user-attachments/assets/61f293df-623f-46d0-b813-5226f9bf2d8b" />


**3. Lambda Function**

<img width="516" height="301" alt="image" src="https://github.com/user-attachments/assets/7453c7c1-99bd-4c98-9ae9-7760d634d4be" />



<img width="500" height="255" alt="image" src="https://github.com/user-attachments/assets/dac0e30f-ce37-4d53-b653-b4d8149d5ea7" />


<img width="439" height="271" alt="image" src="https://github.com/user-attachments/assets/9a448c1a-94b7-47e8-9854-9347e1b5720f" />



<img width="459" height="288" alt="image" src="https://github.com/user-attachments/assets/b8547574-48c1-4f3c-bf02-fa913913a9fc" />


<img width="472" height="284" alt="image" src="https://github.com/user-attachments/assets/7b96de3c-f51d-46a9-b451-8ed6e3b7f0e4" />



**3. Creating a resource**

<img width="505" height="263" alt="image" src="https://github.com/user-attachments/assets/fe897bb5-ae75-409b-97b0-192073f363e7" />


<img width="574" height="511" alt="image" src="https://github.com/user-attachments/assets/b2a40ea4-f583-4358-b196-8197431359b4" />

**4. Deploying the function**

<img width="646" height="339" alt="image" src="https://github.com/user-attachments/assets/fea512df-f1d9-4ac2-aa7d-dd0b3a510585" />


Copy the function ARN

<img width="631" height="322" alt="image" src="https://github.com/user-attachments/assets/619772c1-aa20-4604-a57e-4a0586a413a9" />


### Test:
<img width="471" height="323" alt="image" src="https://github.com/user-attachments/assets/7f346985-0702-4fed-a784-d3d0e7bd27c2" />

<img width="424" height="286" alt="image" src="https://github.com/user-attachments/assets/48ba924e-2364-43bc-87e9-023551414b36" />


### Deploy the API

<img width="557" height="358" alt="image" src="https://github.com/user-attachments/assets/4d8196dc-adfe-493e-a2d0-de4c77d496d2" />


## Copy & Paste the invoke url

<img width="492" height="173" alt="image" src="https://github.com/user-attachments/assets/214b795a-0e97-41f8-ab36-19e1d90cb03f" />


<img width="257" height="172" alt="image" src="https://github.com/user-attachments/assets/22963aed-bfc4-4990-bb80-a6b429dacbf6" />



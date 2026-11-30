# AWS API Gateway – Stage Variables with Lambda Aliases

## 1. Introduction

**Stage Variables** in Amazon API Gateway allow us to configure different values for different deployment stages, such as:

- DEV
- TEST
- PROD

They help us connect the same API Gateway configuration to different Lambda function versions or aliases without modifying the API integration every time.

### Example

Suppose we have one Lambda function with three aliases:

| Environment | Lambda Alias | Lambda Response |
|---|---|---|
| DEV | DEV | Hello from Lambda DEV |
| TEST | TEST | Hello from Lambda v2 |
| PROD | PROD | Hello from Lambda v1 |

Using API Gateway stage variables, we can dynamically decide which Lambda alias should be invoked.

---

## 2. Architecture and Workflow

We use the following components:

1. AWS Lambda – Contains the application logic.
2. Lambda Versions – Immutable snapshots of the Lambda function code.
3. Lambda Aliases – Named pointers to specific Lambda versions.
4. API Gateway – Exposes the Lambda function through an HTTP API.
5. Stage Variables – Dynamically configure which Lambda alias API Gateway invokes.

### Architecture

```text
                 API Gateway
                      |
             GET /stage-variables
                      |
             Stage Variable
             lambdaAlias
                      |
          -----------------------
          |          |          |
         DEV        TEST       PROD
          |          |          |
          v          v          v
      Lambda:DEV Lambda:TEST Lambda:PROD
          |          |          |
       Latest       v2         v1
          |          |          |
          v          v          v
      Hello DEV  Hello v2   Hello v1
```

---

## 3. Step 1 – Create a Lambda Function

Create a Lambda function with these details:

| Configuration | Value |
|---|---|
| Function name | api-gateway-stage-variables-get |
| Runtime | Python 3.11 |
| Function type | Author from scratch |

### Lambda Code – Version 1

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from Lambda v1"
    }
```

Deploy the code and test the function.

Expected response:

```text
Hello from Lambda v1
```

### Publish Version 1

Navigate to:

Lambda → Actions → Publish new version

This creates an immutable snapshot of the current function.

Version 1 is now published.

---

## 4. Step 2 – Create Lambda Version 2

Modify the Lambda function code:

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from Lambda v2"
    }
```

Deploy and test the function.

Expected response:

```text
Hello from Lambda v2
```

Now publish another version.

Navigate to:

Lambda → Actions → Publish new version

This creates Version 2.

**Important:** Published Lambda versions are immutable. Changes to the editable `$LATEST` version do not modify previously published versions.

---

## 5. Step 3 – Update the Latest Version for DEV

Modify the function code again:

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "body": "Hello from Lambda DEV"
    }
```

Deploy the code and test it.

Expected response:

```text
Hello from Lambda DEV
```

Do not publish another version.

This code remains in the mutable `$LATEST` version.

We now have:

| Lambda Version | Code |
|---|---|
| Version 1 | Hello from Lambda v1 |
| Version 2 | Hello from Lambda v2 |
| $LATEST | Hello from Lambda DEV |

---

## 6. Step 4 – Create Lambda Aliases

### What is a Lambda Alias?

A Lambda alias is a named pointer to a particular published Lambda version.

It allows us to refer to a Lambda version using a meaningful name instead of its version number.

For example:

- DEV → $LATEST
- TEST → Version 2
- PROD → Version 1

### Create DEV Alias

Navigate to:

Lambda → Versions → Aliases → Create alias

Configuration:

| Field | Value |
|---|---|
| Name | DEV |
| Version | $LATEST |

Save the alias.

### Create TEST Alias

| Field | Value |
|---|---|
| Name | TEST |
| Version | 2 |

Save the alias.

### Create PROD Alias

| Field | Value |
|---|---|
| Name | PROD |
| Version | 1 |

Save the alias.

### Final Alias Mapping

| Alias | Points To | Response |
|---|---|---|
| DEV | $LATEST | Hello from Lambda DEV |
| TEST | Version 2 | Hello from Lambda v2 |
| PROD | Version 1 | Hello from Lambda v1 |

**Remember:**

- Versions are immutable snapshots.
- Aliases are named pointers.
- `$LATEST` is mutable.
- An alias can be updated to point to another published version.

---

## 7. Step 5 – Create API Gateway Integration

Now we connect API Gateway to the Lambda function.

Create an API Gateway resource:

```text
/stage-variables
```

Create a method:

| Configuration | Value |
|---|---|
| Resource | /stage-variables |
| HTTP Method | GET |
| Integration Type | Lambda Function |
| Lambda Proxy Integration | Enabled |

### Configure the Lambda ARN with a Stage Variable

Instead of specifying a fixed Lambda alias, configure the integration using:

```text
arn:aws:lambda:REGION:ACCOUNT_ID:function:api-gateway-stage-variables-get:${stageVariables.lambdaAlias}
```

Here:

- `arn:aws:lambda` identifies the Lambda service.
- `REGION` represents the AWS region.
- `ACCOUNT_ID` represents your AWS account.
- Function name identifies the Lambda function.
- `${stageVariables.lambdaAlias}` dynamically resolves the Lambda alias from the current API Gateway stage.

This is the key implementation.

The API Gateway integration will dynamically select the Lambda alias based on the value of the stage variable.

---

## 8. Step 6 – Configure Lambda Permissions

API Gateway must have permission to invoke the Lambda aliases.

This is controlled through Lambda resource-based policies.

For each alias, add permission for API Gateway to invoke it.

### DEV Permission

```bash
aws lambda add-permission \
  --function-name api-gateway-stage-variables-get \
  --qualifier DEV \
  --statement-id apigateway-dev \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:REGION:ACCOUNT_ID:API_ID/*/GET/stage-variables"
```

### TEST Permission

```bash
aws lambda add-permission \
  --function-name api-gateway-stage-variables-get \
  --qualifier TEST \
  --statement-id apigateway-test \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:REGION:ACCOUNT_ID:API_ID/*/GET/stage-variables"
```

### PROD Permission

```bash
aws lambda add-permission \
  --function-name api-gateway-stage-variables-get \
  --qualifier PROD \
  --statement-id apigateway-prod \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:REGION:ACCOUNT_ID:API_ID/*/GET/stage-variables"
```

Replace the placeholders with your actual AWS configuration.

**Important concepts:**

- `--qualifier` specifies the Lambda alias.
- `--action` specifies the permitted Lambda operation.
- `--principal` identifies API Gateway as the service allowed to invoke Lambda.
- `--source-arn` restricts permission to the specified API Gateway resource.

Each alias receives its own permission statement.

---

## 9. Step 7 – Test Using API Gateway

Before deploying, test the integration.

Navigate to:

API Gateway → Resources → GET → Test

Under Stage Variables, enter:

```text
lambdaAlias = PROD
```

Execute the request.

Expected response:

```text
Hello from Lambda v1
```

Change the stage variable:

```text
lambdaAlias = TEST
```

Expected response:

```text
Hello from Lambda v2
```

Change it again:

```text
lambdaAlias = DEV
```

Expected response:

```text
Hello from Lambda DEV
```

### Test Results

| Stage Variable | Lambda Alias | Expected Response |
|---|---|---|
| PROD | PROD | Hello from Lambda v1 |
| TEST | TEST | Hello from Lambda v2 |
| DEV | DEV | Hello from Lambda DEV |

This confirms that API Gateway dynamically invokes the appropriate Lambda alias.

---

## 10. Step 8 – Deploy API Gateway into Multiple Stages

Now deploy the API Gateway configuration into three separate stages.

Navigate to:

API Gateway → Deploy API

Create the following deployments:

### DEV Stage

| Setting | Value |
|---|---|
| Stage name | dev |
| Stage variable | lambdaAlias |
| Variable value | DEV |

### TEST Stage

| Setting | Value |
|---|---|
| Stage name | test |
| Stage variable | lambdaAlias |
| Variable value | TEST |

### PROD Stage

| Setting | Value |
|---|---|
| Stage name | prod |
| Stage variable | lambdaAlias |
| Variable value | PROD |

### How stage variables work

Each stage maintains its own configuration.

```text
API Gateway
    |
    |--- DEV Stage
    |       lambdaAlias = DEV
    |
    |--- TEST Stage
    |       lambdaAlias = TEST
    |
    |--- PROD Stage
            lambdaAlias = PROD
```

The same API Gateway resource and integration can now invoke different Lambda aliases depending on the stage.

---

## 11. Step 9 – Test the Deployed API

After deployment, API Gateway generates an Invoke URL for each stage.

Assuming the API ID is `abc123`:

### Production

```http
GET https://abc123.execute-api.ap-south-1.amazonaws.com/prod/stage-variables
```

Response:

```text
Hello from Lambda v1
```

### Development

```http
GET https://abc123.execute-api.ap-south-1.amazonaws.com/dev/stage-variables
```

Response:

```text
Hello from Lambda DEV
```

### Testing

```http
GET https://abc123.execute-api.ap-south-1.amazonaws.com/test/stage-variables
```

Response:

```text
Hello from Lambda v2
```

The URL determines the API Gateway stage, and the stage variable determines which Lambda alias is invoked.

---

## 12. Why Do We Need Stage Variables?

Consider a real-world application.

Suppose you have an API used by your frontend application.

You need three environments:

| Environment | Purpose |
|---|---|
| DEV | Developers test new changes |
| TEST | QA team validates changes |
| PROD | Actual users access stable functionality |

Without stage variables, you might need to maintain separate Lambda integration configurations for each environment.

With stage variables:

1. Maintain a common API Gateway integration.
2. Configure different stage variable values.
3. Map each stage to the appropriate Lambda alias.
4. Keep DEV, TEST and PROD deployments independent.

This simplifies environment management.

---

## 13. Important Concepts for Interviews and AWS Certification

| Concept | Explanation |
|---|---|
| Lambda Version | Immutable snapshot of Lambda code and configuration |
| $LATEST | Mutable working version of Lambda |
| Lambda Alias | Named pointer to a Lambda version |
| API Gateway Stage | A named deployment environment |
| Stage Variable | Stage-specific key-value configuration |
| Lambda Proxy Integration | Forwards the HTTP request to Lambda and uses Lambda's response to generate the HTTP response |
| Resource-based Policy | Controls which AWS principals or services can invoke Lambda |
| Invoke URL | Public endpoint generated by API Gateway for a deployed stage |

### Important distinction

**Lambda Alias vs API Gateway Stage**

They are different concepts:

- API Gateway Stage determines which API deployment and stage configuration are used.
- Lambda Alias determines which Lambda version is invoked.

The stage variable connects these two.

---

## 14. Key Takeaways

1. One Lambda function can have multiple published versions.
2. Each published version is immutable.
3. Lambda aliases provide meaningful names for versions.
4. API Gateway stage variables allow dynamic Lambda alias selection.
5. Each API Gateway stage can have its own stage variable values.
6. API Gateway needs permission to invoke each Lambda alias.
7. The same API endpoint structure can serve different environments through separate stages.

**Core concept to remember:**

```text
API Gateway Stage
       |
       v
Stage Variable
lambdaAlias = PROD
       |
       v
Lambda Alias
PROD
       |
       v
Lambda Version
1
       |
       v
Hello from Lambda v1
```

This is how AWS API Gateway Stage Variables help manage multiple deployment environments without hardcoding Lambda versions into separate integrations.




<img width="604" height="245" alt="image" src="https://github.com/user-attachments/assets/73d086b0-01f3-4171-862c-4bf6ff23bce5" />


## Create a lambda function (sample)

<img width="569" height="334" alt="image" src="https://github.com/user-attachments/assets/77637c61-d12b-4a3a-83d2-c7877c990347" />


<img width="562" height="307" alt="image" src="https://github.com/user-attachments/assets/e1e75109-54d7-4126-962f-87da2bea8fa7" />


<img width="493" height="270" alt="image" src="https://github.com/user-attachments/assets/9237e826-6cba-400d-9f9f-9a4a2f572459" />


## Test it and then Deploy


## Crete a new version of it

<img width="885" height="494" alt="image" src="https://github.com/user-attachments/assets/b27d6b3e-9086-4294-9bd8-5c2f7e89bc46" />



## V1

<img width="644" height="325" alt="image" src="https://github.com/user-attachments/assets/60d965b3-c4a8-4923-92b1-73b517738eca" />


# Deploy & Publish
<img width="568" height="240" alt="image" src="https://github.com/user-attachments/assets/2db05daa-3014-408c-a267-0f068b35ca33" />

## Click on Action and Publish

<img width="627" height="349" alt="image" src="https://github.com/user-attachments/assets/a5b1cc07-8aff-4a29-9150-d9c9930b58b2" />


## Create an alias (DEV, TEST, PROD (v1,v2,v3....))

<img width="569" height="306" alt="image" src="https://github.com/user-attachments/assets/a3dfe0a8-3e35-4d45-98bc-61c1cdd54be6" />

<img width="537" height="306" alt="image" src="https://github.com/user-attachments/assets/b0fc06f5-9b8d-4cfd-98e9-439038ed5f16" />



## COPY the ARNs and go to API Gateway and select Lambda Function and paste the ARN No
<img width="504" height="133" alt="image" src="https://github.com/user-attachments/assets/a069d42d-5068-4ed8-b63f-827e3a6a8074" />

<img width="532" height="306" alt="image" src="https://github.com/user-attachments/assets/f6c8feb8-972c-4f91-9f1c-b5a2d951a62a" />

<img width="666" height="148" alt="image" src="https://github.com/user-attachments/assets/ce6d85b1-4ff1-4dd5-b573-219f85195b63" />

<img width="127" height="32" alt="image" src="https://github.com/user-attachments/assets/9af88836-ae7d-43ab-b375-ef0af0be78f5" />



## Test

**Test Alias**
<img width="618" height="319" alt="image" src="https://github.com/user-attachments/assets/184cb40b-7fc9-493d-a448-36fb56b1d13c" />


**Prod Alias**
<img width="461" height="278" alt="image" src="https://github.com/user-attachments/assets/67c52e92-1987-452f-be91-fd13d6f90157" />


## Deploy API
<img width="764" height="342" alt="image" src="https://github.com/user-attachments/assets/75a23ab3-6219-4d48-9267-c9f44a60b03f" />

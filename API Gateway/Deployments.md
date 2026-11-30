## 11. API Gateway Deployment Stages

### What are Stages?

- A **stage** is a named reference to a deployed API configuration.
- API Gateway changes do not become live until the API is deployed to a stage.
- Forgetting to redeploy after making changes is a common mistake.
- You can create multiple stages with names such as:
  - `dev`
  - `test`
  - `prod`
  - `v1`
  - `v2`

### Important Points

- Each stage has its own configuration.
- Each stage gets its own Invoke URL.
- API Gateway maintains deployment history for each stage.
- You can roll back a stage to a previous deployment.

### Example: API Versioning Using Stages

Suppose you have an existing API with a breaking change.

Instead of changing the existing API and breaking old clients, create a separate stage.

<escape>
```text
                 API Gateway
                      |
              +-------+-------+
              |               |
           Stage v1         Stage v2
              |               |
          Lambda v1        Lambda v2
              |               |
          Old Clients      New Clients
```
</escape>

- `v1` stage invokes the v1 Lambda function.
- `v2` stage invokes the v2 Lambda function.
- Both stages can coexist.
- Clients can gradually migrate from v1 to v2.
- Once no clients use v1, the old stage can be removed.

This allows backward compatibility during API migration.

## 12. Stage Variables

**Stage variables** are similar to environment variables, but they are configured at the API Gateway stage level.

They allow you to change configuration values between stages without changing the API definition.

### Use Cases

- Point different stages to different HTTP endpoints.
- Pass configuration parameters to Lambda functions.
- Select different Lambda functions or aliases for different stages.
- Configure parameter mapping templates.

### Accessing Stage Variables

The syntax to access a stage variable is:

```text
$stageVariables.variableName
```

For example:

```text
$stageVariables.lambdaAlias
```

Stage variables are also passed to the Lambda function through the `context` object, allowing Lambda to access and log their values.

## 13. Stage Variables with Lambda Aliases

A common use case is using stage variables to select which Lambda alias API Gateway should invoke.

Example:

| API Gateway Stage | Stage Variable | Lambda Alias |
|---|---|---|
| dev | `lambdaAlias=dev` | dev |
| test | `lambdaAlias=test` | test |
| prod | `lambdaAlias=prod` | prod |

Each stage points to its corresponding Lambda alias.

### Lambda Alias Traffic Distribution

Lambda aliases can point to specific function versions and support weighted routing.

Example:

<escape>
```text
API Gateway Stage       Lambda Alias       Lambda Versions

dev  ----------------->  dev  ----------->  100% v2

test ----------------->  test ----------->  100% v2

prod ----------------->  prod ----------->   95% v1
                                             5% v2
```
</escape>

**How this helps:**

- API Gateway stages remain unchanged.
- You can change Lambda alias configuration independently.
- Production traffic can gradually move from v1 to v2.
- You can test new versions without affecting all production users.

## Quick Revision

| Concept | Key point |
|---|---|
| Deployment | Makes API changes live |
| Stage | Named reference to a deployed API |
| Multiple stages | Support dev, test, prod or API versions |
| Stage URL | Each stage has its own Invoke URL |
| Deployment history | Allows rollback to previous deployments |
| Stage variables | Configuration values specific to a stage |
| Stage variable syntax | `$stageVariables.variableName` |
| Lambda alias | Routes API requests to a Lambda version |
| Weighted routing | Distributes traffic across Lambda versions |
```

**Remember:** API Gateway stages control the deployed API environment, while Lambda aliases control which Lambda versions receive traffic.


<img width="563" height="284" alt="image" src="https://github.com/user-attachments/assets/1cf0061e-ef54-4165-b45f-574ed746968a" />




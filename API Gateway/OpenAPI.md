# **AWS API Gateway – OpenAPI Specification & Request Validation**

## **1. What is OpenAPI Specification (OAS)?**

- OpenAPI Specification (OAS) is a standard, language-independent way of defining REST APIs.
- It describes how an API works, including:
  - API endpoints (paths).
  - HTTP methods (GET, POST, PUT, DELETE).
  - Request parameters.
  - Request headers.
  - Request body and its structure.
  - Expected responses.
  - Backend integration details.
- API definitions are written in either **YAML or JSON**.
- API Gateway supports OpenAPI 3.0 specifications.

## **2. OpenAPI Integration with AWS API Gateway**

API Gateway provides tight integration with OpenAPI.

### **A. Import OpenAPI Specification**

- Create an API definition using an OpenAPI YAML/JSON file.
- Import the specification into API Gateway.
- API Gateway creates the API configuration based on the specification.

### **B. Export API Gateway as OpenAPI Specification**

- Export an existing API Gateway API as an OpenAPI specification.
- The exported specification can be used for:
  - API documentation.
  - Sharing API definitions.
  - Generating client SDKs.
  - Version control and maintenance.

## **3. What Can We Configure Through OpenAPI?**

| Configuration       | Purpose                                     |
| ------------------- | ------------------------------------------- |
| Methods             | GET, POST, PUT, DELETE                      |
| Method Request      | Define incoming parameters                  |
| Integration Request | Define backend integration                  |
| Method Response     | Define expected responses                   |
| AWS Extensions      | Configure AWS-specific API Gateway features |
| Request Validation  | Validate incoming requests                  |

**Important:** AWS-specific API Gateway configurations are supported through extensions such as `x-amazon-apigateway-*`.

## **4. Generating Client SDKs**

OpenAPI specifications can be used to generate client SDKs.

Example API endpoints:

```
GET /users
POST /users
GET /users/{id}
```

Using the OpenAPI specification, client-side code can be generated for:

- JavaScript
- Python
- Java
- TypeScript

**Benefit:** Developers don't need to manually write all API communication code.

## **5. API Gateway Request Validation**

API Gateway can validate incoming requests before forwarding them to the backend.

### **Without Request Validation**

1. Client sends an API request.
2. API Gateway receives the request.
3. API Gateway forwards it to the backend.
4. Backend attempts to process the request.
5. Invalid requests may cause backend processing errors.

### **With Request Validation**

1. Client sends an API request.
2. API Gateway receives the request.
3. API Gateway validates the request.
4. If valid, the request is forwarded to the backend.
5. If invalid, API Gateway directly returns **HTTP 400 Bad Request**.

### **Example**

Expected request:

```
{
  "name": "Siddharth",
  "age": 21
}
```

Invalid request:

```
{
  "name": 123,
  "age": "twenty-one"
}
```

If validation fails:

- API Gateway returns HTTP 400.
- The invalid request is not forwarded to the backend.
- Unnecessary backend processing is avoided.

## **6. What Does API Gateway Validate?**

| Validation              | What It Checks                                  |
| ----------------------- | ----------------------------------------------- |
| URI Parameters          | Required path parameters                        |
| Query String Parameters | Required query parameters                       |
| Headers                 | Required headers and non-blank values           |
| Request Body            | Whether payload matches the defined JSON Schema |

### **A. Query Parameter Validation**

Example:

```
GET /users?userId=101
```

Checks whether the required `userId` parameter is present.

### **B. Header Validation**

Example:

```
Authorization: Bearer <token>
```

Checks whether a required header is present and non-blank.

### **C. Request Body Validation**

Checks whether the incoming JSON payload matches the expected JSON Schema.

**Note:** Basic API Gateway parameter validation checks parameter presence, not complete business validity. JSON Schema validates the configured request body structure and constraints.

## **7. OpenAPI Extension: Request Validator**

AWS provides a special OpenAPI extension:

```
x-amazon-apigateway-request-validator
```

This allows request validation to be configured directly inside the OpenAPI definition.

### **Types of Request Validators**

| Validator     | What It Validates                         |
| ------------- | ----------------------------------------- |
| `params-only` | URI parameters, query strings and headers |
| `body`        | Request body only                         |
| `all`         | Both parameters and request body          |

### **Example Configuration**

```
x-amazon-apigateway-request-validators:
  validate-all:
    validateRequestBody: true
    validateRequestParameters: true

  validate-params:
    validateRequestBody: false
    validateRequestParameters: true
```

### **Applying Validator to an API Method**

```
paths:
  /validation:
    post:
      x-amazon-apigateway-request-validator: validate-all
```

This enables complete request validation for the POST `/validation` endpoint.

You can configure:

- A default validator for all API methods.
- Parameter-only validation for selected methods.
- Complete validation for specific methods.
- Different validation configurations for different endpoints.

## **8. Why Is OpenAPI Request Validation Useful?**

1. **Reduced Backend Load:** Invalid requests are rejected before reaching the backend.
2. **Better API Reliability:** Prevents structurally invalid payloads from reaching backend services.
3. **Standardization:** API definitions can be maintained in YAML or JSON.
4. **Code Generation:** Generate client SDKs from API specifications.
5. **Easier Maintenance:** API definitions can be version-controlled alongside application code.

# **9. AWS Certification Practice Questions with Answers**

### **Q1. What is the primary purpose of OpenAPI?**

- A. Deploy Lambda functions
- B. Define REST APIs in a standard format
- C. Store API responses
- D. Manage IAM users

Correct Answer: B

**Explanation:** OpenAPI is a standard specification used to define REST APIs, including endpoints, methods, parameters, request bodies and responses.

### **Q2. What happens when API Gateway detects an invalid request?**

- A. It retries the request
- B. It forwards it to Lambda
- C. It returns HTTP 400
- D. It returns HTTP 500

Correct Answer: C

**Explanation:** API Gateway rejects invalid requests and returns HTTP 400 Bad Request without forwarding them to the backend.

### **Q3. Which validator checks both request parameters and the request body?**

- A. `params-only`
- B. `body`
- C. `all`
- D. `none`

Correct Answer: C

**Explanation:**

- `params-only` → Validates URI parameters, query strings and headers.
- `body` → Validates request body.
- `all` → Validates both parameters and request body.

### **Q4. Which AWS extension configures request validation in OpenAPI?**

- A. `x-amazon-apigateway-request-validator`
- B. `x-amazon-lambda-validator`
- C. `aws-request-check`
- D. `api-gateway-schema`

Correct Answer: A

**Explanation:** AWS uses `x-amazon-apigateway-request-validator` to associate a request validator with an API method in the OpenAPI specification.

## **10. Quick Revision – Important Exam Points**

| Concept                 | Remember                                    |
| ----------------------- | ------------------------------------------- |
| OpenAPI                 | Standard for defining REST APIs             |
| Supported Formats       | YAML and JSON                               |
| API Gateway Integration | Import and export OpenAPI specifications    |
| AWS Extensions          | `x-amazon-apigateway-*`                     |
| Client SDKs             | Can be generated using OpenAPI              |
| Request Validation      | Validates requests before backend execution |
| Invalid Request         | HTTP 400                                    |
| `params-only`           | Validates request parameters                |
| `body`                  | Validates request body                      |
| `all`                   | Validates both parameters and body          |

**Key takeaway:** OpenAPI defines the API, API Gateway manages and exposes it, and request validation ensures incoming requests meet the configured requirements before reaching the backend.



## **1. Define the Request Validators**

```
{
  "openapi": "3.0.0",
  "info": {
    "title": "ReqValidation Sample",
    "version": "1.0.0"
  },
  "servers": [ ... ],
  "x-amazon-apigateway-request-validators": {
    "all": {
      "validateRequestBody": true,
      "validateRequestParameters": true
    },
    "params-only": {
      "validateRequestBody": false,
      "validateRequestParameters": true
    }
  }
}
```

## **2. Enable params-only Validator on All API Methods**

```
{
  "openapi": "3.0.0",
  "info": {
    "title": "ReqValidation Sample",
    "version": "1.0.0"
  },
  "servers": [ ... ],
  "x-amazon-apigateway-request-validator": "params-only",
  ...
}
```

## **3. Enable all Validator on POST /validation Method**

```
{
  "openapi": "3.0.0",
  "info": {
    "title": "ReqValidation Sample",
    "version": "1.0.0"
  },
  "servers": [ ... ],
  "paths": {
    "/validation": {
      "post": {
        "x-amazon-apigateway-request-validator": "all"
      }
    }
  },
  ...
}
```

**Important concepts:**

- `x-amazon-apigateway-request-validators`: Defines the available validators.
- `params-only`: Validates request parameters but not the request body.
- `all`: Validates both request parameters and request body.
- `x-amazon-apigateway-request-validator`: Assigns a validator to an API or individual method.
- The POST `/validation` method overrides the API-level `params-only` validator with `all`.

**Remember:** Define validators first, then assign them globally or override them for specific API methods.

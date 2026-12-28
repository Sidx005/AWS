# CloudFront

AWS Cloudfront is a content delivery Network (CDN) service provided by AWS. It's designed to accelerate delivery of web content
such as images, videos, and static files , to users by caching the content at edge locations around the world.
This reduces latency and improves the overall user experience.


## Benefits of AWS CloudFront
Some of the key benefits of using AWS CloudFront include:

- **Faster content delivery.** CloudFront caches content at edge locations, reducing the time it takes for users to access your content.
- **Global coverage.** With a vast network of edge locations, CloudFront can deliver content to users worldwide with low latency.
- **Scalability.** CloudFront automatically scales to handle traffic spikes, ensuring consistent performance.
- **Security.** CloudFront integrates with AWS security services, such as AWS Shield and AWS WAF, to protect your content from DDoS attacks and other threats.
- **Cost-effective.** CloudFront offers a pay-as-you-go pricing model, allowing you to pay only for the data transfer and requests you use.


## Setting Up a CloudFront Distribution
There are two things you need to have set up before you can get started with CloudFront:

- An AWS account. If you don’t have one, sign up for a free-tier account.
- An S3 bucket with your website or application files. If you don’t have one, follow this guide to creating an S3 bucket.

Once that’s done, you’re ready to set up your CloudFront distro.

## Steps

1. Signin to AWS Management Console
  - Go to https://aws.amazon.com
  - Click on Sign in to the console in the top-right corner
  - Enter your email address and password, then click Sign in.

2. Navigate to the CloudFront console
  - In the CloudFront console, click on the Create Distribution button.
  - Under Networking > Content Delivery, click on CloudFront.

3.  Create a new distribution
  - In the CloudFront console, click on the Create Distribution button.
  - Choose Web as the delivery method, and click Get Started.

4. Configure the origin settings
  - In the **Origin Domain Name** field, select your S3 bucket from dropdown list.
  - Leave the **Origin Path** field empty.
  - Set the **Origin ID** to a unique identifier for your S3 bucket.
  - Leave the **Restrict Bucket Access** option set to No.

5. Configure the default cache behavior settings
  - Set Viewer Protocol Policy to Redirect HTTP to HTTPS to enforce secure connections.
  - Set Allowed HTTP Methods to GET, HEAD for static websites or GET, HEAD, OPTIONS, PUT, POST PATCH, DELETE for dynamic websites.
  - Leave the Field-level Encryption Config empty.
  - Set Cached HTTP Methods to GET, HEAD for static websites or GET, HEAD, OPTIONS for dynamic websites.
  - Set Cache Based on Selected Request Headers to None.
  - Set Object Caching to Use Origin Cache Headers.
  - Set Forward Cookies to None.
  - Set Query String Forwarding and Caching to None.

6. Configure the distribution settings
  - Set **Price Class** to **Use All Edge Locations (Best Performance)** or choose a specific region based on your target audience.
  - Set **AWS WAF Web ACL** to **None.**
  - Set **Alternate Domain Names (CNAMEs)** to your custom domain name (such as www.example.com) if you have one.
  - Set **SSL Certificate** to **Default CloudFront Certificate** (*.cloudfront.net) or choose **Custom SSL Certificate** if you have a custom domain name and SSL Certificate.
  - Set Default Root Object to your website’s default page (such as index.html).
  - Set Logging to Off or configure it based on your requirements.
  - Set Enable IPv6 to Yes.
  - Set Comment to a brief description of your distribution (such as “My first CloudFront distribution”).
  - Set Distribution State to Enabled. 
    
7. Create the distribution
   - Click on the Create button at the bottom of the page.
   - Wait for the distribution to be created. This may take a few minutes

8. Update your DNS records (optional)
   - In the CloudFront console, click on your newly created distribution.
   - Copy the Domain Name value (such as d12345abcd123.cloudfront.net).
  - Go to your domain registrar’s DNS management console.
  - Create or update a CNAME record with your custom domain name (such as www.example.com) pointing to the CloudFront domain name.

9.  Test your CloudFront distribution
  - Open a web browser and navigate to your CloudFront domain name (such as https://d12345abcd123.cloudfront.net).
  - Verify that your website or application loads correctly.

10. Monitor and Optimize your distribution
  - In the CloudFront console, click on your distribution.
  - Use the Monitoring tab to view usage statistics and performance metrics.
  - Use the Behaviors tab to create additional cache behaviors for specific URL patterns or content types.
  - Use the Error Pages tab to customize error responses for your distribution.


<img width="466" height="247" alt="image" src="https://github.com/user-attachments/assets/dc3c0794-3cbc-4e67-98b8-4cf98650942d" />


<img width="600" height="311" alt="image" src="https://github.com/user-attachments/assets/87c35c72-f261-475c-87e4-2a3915fdb906" />

### Copy the Public DNS

<img width="352" height="98" alt="image" src="https://github.com/user-attachments/assets/d4145a94-3f55-442b-859e-5847637755ea" />

<img width="650" height="250" alt="image" src="https://github.com/user-attachments/assets/278ccf5a-b693-4ae1-a3ef-62e0e18f8517" />

<img width="218" height="212" alt="image" src="https://github.com/user-attachments/assets/d6c946da-0bf2-4e6c-8d64-a5de8f3bf07c" />


## Create Distribution

<img width="556" height="351" alt="image" src="https://github.com/user-attachments/assets/7524a846-e676-483a-ac4f-d5f54a08243d" />

<img width="439" height="194" alt="image" src="https://github.com/user-attachments/assets/e4847049-ec3b-44a9-a215-6570463e603b" />

<img width="475" height="305" alt="image" src="https://github.com/user-attachments/assets/abe1d513-b772-4497-bb98-0f67ffa54b50" />

<img width="568" height="224" alt="image" src="https://github.com/user-attachments/assets/88ae003a-c24c-4560-934b-76267841bc4c" />

<img width="387" height="249" alt="image" src="https://github.com/user-attachments/assets/ea6e46ed-6d93-4ae9-81ba-e74a7f76cff2" />


### Create Cache Policy

<img width="545" height="308" alt="image" src="https://github.com/user-attachments/assets/6fbd764a-3d5a-48c3-9e6d-eb942ac18eea" />

<img width="480" height="296" alt="image" src="https://github.com/user-attachments/assets/995b56d4-9c8f-4bef-9463-f679e7278e2c" />

<img width="382" height="234" alt="image" src="https://github.com/user-attachments/assets/a3865f37-a923-4f20-8457-21ad89e4908a" />



## After Successful policy creation

<img width="405" height="283" alt="image" src="https://github.com/user-attachments/assets/3dd4ea35-d762-4615-8df5-22fef2404012" />

<img width="702" height="220" alt="image" src="https://github.com/user-attachments/assets/918ea51d-a5f4-4354-bddb-2972bd7eca74" />


<img width="328" height="275" alt="image" src="https://github.com/user-attachments/assets/3866e70b-2067-4b96-a806-d45807edb910" />

<img width="522" height="180" alt="image" src="https://github.com/user-attachments/assets/6457bd31-891d-4053-9cd9-08b1ca1b48f2" />



<img width="719" height="417" alt="image" src="https://github.com/user-attachments/assets/d233e901-23a1-4954-8875-ee43e2b8e751" />

<img width="606" height="389" alt="image" src="https://github.com/user-attachments/assets/38c22f05-0ebb-41f6-a460-a5409bce6810" />



# **AWS CloudFront – Complete Notes (Timestamp-Synced)**

## **1. What is Amazon CloudFront?**

00:00 – 01:39

**Amazon CloudFront** is AWS's Content Delivery Network (CDN) service. It delivers content to users from geographically distributed Edge Locations, reducing latency and improving content delivery speed.

### **Problem CloudFront solves**

Consider:

- A website hosted on an EC2 instance in the USA.
- A user accessing the website from Jaipur, India.
- Every request travels from India to the USA and the response travels back.

This introduces network latency.

| User location      | Experience     |
| ------------------ | -------------- |
| USA                | Lower latency  |
| India              | Higher latency |
| Nepal / Bangladesh | Higher latency |

The problem is that users far away from the origin server experience slower content delivery.

## **2. How CloudFront Works**

01:39 – 04:25

[A Comprehensive Guide to Resilient Architecture in AWS - Cevo](https://images.openai.com/static-rsc-4/tu_Wbfv3ilOnnwQx5U0LcftxuqaTSTOyAjttSUr85dpRbnUBI2rM9qj73y46FVIWHEAH3-CKCghGxQqa3yk6BXIb6LLhk5VWes6zhQ7ttG8jmtPKT8ZNH9SeR9a5nFZqIWbIazhOSpcteAgedcNwVE-XFwXQ4Svnym-QmI0DKUk?purpose=inline)

[cevo.com.au](https://cevo.com.au/post/a-comprehensive-guide-to-resilient-architecture-in-aws/?utm_source=chatgpt.com)

CloudFront solves this problem using geographically distributed Edge Locations.

### **Request flow**

1. A user in Jaipur requests a webpage.
2. The request is routed to an appropriate CloudFront Edge Location.
3. CloudFront checks whether the requested content is already cached.
4. If the content exists in the cache, CloudFront returns it directly.
5. If the content is not cached, CloudFront fetches it from the Origin Server.
6. CloudFront returns the response to the user and caches the content according to its caching configuration.

### **Two important scenarios**

**Scenario 1: Cache Hit**

- Requested content already exists at the Edge Location.
- CloudFront serves it directly.
- No request to the origin is necessary.

**Scenario 2: Cache Miss**

- Requested content does not exist in the Edge Location cache.
- CloudFront requests it from the Origin Server.
- The response is delivered to the user and may be cached.

**Important terminology:**

- Origin Server: The original server hosting your application or content.
- Edge Location: A CloudFront location that caches and delivers content.
- Cache Hit: Requested content is available in the cache.
- Cache Miss: Requested content must be fetched from the origin.

## **3. What Content Can CloudFront Deliver?**

03:54 – 04:25 | 06:20 – 09:26

CloudFront supports different types of content:

| Content type    | Examples                          |
| --------------- | --------------------------------- |
| Static content  | Images, CSS, JavaScript, HTML     |
| Dynamic content | API responses, personalized pages |
| Large files     | Downloads, documents              |
| Media streaming | Videos, online classes, tutorials |

CloudFront can also accelerate video delivery by caching and delivering video segments from Edge Locations.

**Note:** Dynamic content can also be delivered through CloudFront, but caching depends on the cache policy and application requirements. Not all dynamic responses should be cached.

## **4. Large File Delivery and Streaming**

04:25 – 05:48

Consider a 1 GB file stored on an Origin Server in the USA.

A common misconception is that CloudFront must download the entire file before delivering it to the user.

This is not how normal streaming delivery works.

CloudFront can begin forwarding the response to the user as data arrives from the origin, rather than waiting for the complete file to download.

This reduces perceived waiting time.

**Key takeaway:** CloudFront supports streaming delivery of large responses.

## **5. Benefits and Use Cases**

05:48 – 09:26

### **Benefits**

- Reduced latency through geographically distributed delivery.
- Reduced repeated requests to the Origin Server through caching.
- Improved website performance.
- Better content delivery for globally distributed users.
- Support for static and dynamic content.
- Improved video and media delivery.

### **Real-world use cases**

1. E-commerce websites – Deliver product images and other assets faster.
2. Blogging websites – Deliver images, CSS and JavaScript.
3. Video platforms – Deliver video content to users globally.
4. Online learning platforms – Stream tutorials and recorded classes.
5. API acceleration – Improve delivery of API responses where appropriate.

**SEO clarification:** Faster website performance can contribute to better user experience and search performance, but CloudFront alone does not guarantee higher Google rankings.

## **6. Hands-on: Creating a CloudFront Distribution**

09:26 – 11:07

The instructor starts with an existing EC2 instance running a web server.

### **Existing architecture**

[Setting Up NGINX Web Server on AWS EC2: My HNG DevOps Stage 0 Experience | by Richard Atodo | Medium](https://images.openai.com/static-rsc-4/y22yCYDf7zGOWDcBdWjg9oE3wGyiCeZuVSTupEpPrHDzXUdRvEa7L3tPG_RiY4wXJehklEqMzdTw7O91hwo6EBQRFRX6Q5xiuypnZIWpeAem9-lpOr6I286KKY_d7UH-UgS9Cy-49YgFnAV-QnJuPG3JEj9OCCwCX51plckVcds?purpose=inline)

[medium.com](https://medium.com/%40richard.atodo/setting-up-nginx-web-server-on-aws-ec2-my-hng-devops-stage-0-experience-b6f08689c49b?utm_source=chatgpt.com)

- EC2 instance is running.
- Nginx is installed as the web server.
- The website is accessible through the EC2 public DNS.
- The browser Network tab is used to inspect HTTP response headers.

The original response is recorded for comparison after CloudFront configuration.

## **7. Configuring CloudFront Distribution**

11:07 – 15:47

[Part 2 - Serve Website via Content Distribution Network](https://images.openai.com/static-rsc-4/LxiTo7CoztQryPjxRF58aQIAFSIFIk4Vtp53o4PICECaGXsPtpvV082yYfGvG9lM8-kmL_fdPyFS__I7GINwohJ7X1E7aDREB8wanY637Qu58Ytug1TKFTRuHnCgb42mdfHgZ2lHDEP9_fKaiUEoJZyx9mnp37F0aa-SIAhYIUE?purpose=inline)

[slsdeploy.com](https://www.slsdeploy.com/blog/deploy-static-website-to-AWS/02-serve-website-via-cdn?utm_source=chatgpt.com)

A **Distribution** is the CloudFront configuration that defines how content is delivered from an origin to users.

### **7.1 Origin Domain**

The first configuration is the Origin Domain.

An origin can be:

- Amazon S3 bucket
- EC2 instance
- Application Load Balancer
- API Gateway
- Media storage services

In this demonstration, the EC2 instance's public DNS name is used.

**Important:** Enter the domain name, not the complete URL.

### **7.2 Origin Protocol Policy**

The instructor selects HTTP because the EC2 web server is serving HTTP traffic.

CloudFront supports HTTP and HTTPS communication with origins.

For production applications, HTTPS should generally be preferred.

### **7.3 Origin Path**

An optional path can be configured to point CloudFront to a specific directory on the origin.

For example:

```plaintext
Origin domain: example.com
Origin path: /files

CloudFront request:
https://distribution.cloudfront.net/dogs.txt

Origin request:
/files/dogs.txt
```

### **7.4 Custom Headers**

Custom headers can be added to requests sent from CloudFront to the Origin Server.

Example:

```plaintext
Header: X-Custom-Header
Value: secret-value
```

The application can check this header and reject requests that do not contain the expected value.

This is one possible additional layer of origin protection.

**Important:** A custom header alone is not sufficient security. It should be combined with proper origin access restrictions.

### **7.5 Cache Policy**

A Cache Policy determines how CloudFront caches objects.

Important configurations include:

| Setting     | Meaning                             |
| ----------- | ----------------------------------- |
| Minimum TTL | Minimum time an object stays cached |
| Default TTL | Default caching duration            |
| Maximum TTL | Maximum permitted caching duration  |

TTL stands for **Time To Live**.

TTL is measured in seconds.

Example:

```plaintext
Minimum TTL: 0
Default TTL: 3600
Maximum TTL: 86400
```

This represents a default caching duration of one hour, with a maximum of 24 hours.

The actual caching behavior also depends on origin cache headers and the configured policy.

### **7.6 Distribution Deployment**

15:17 – 18:04

After creating the distribution, its status initially shows Deploying.

Why?

CloudFront must propagate the distribution configuration across its global infrastructure.

**Important distinction:**

- Distribution configuration is propagated globally.
- Website content is not automatically copied to every Edge Location.
- Content is fetched and cached when users request it, subject to caching behavior.

Once deployment is complete, CloudFront provides a distribution domain name.

Example:

```plaintext
https://d123456789.cloudfront.net
```

Users can access the application through this domain.

## **8. Understanding CloudFront Response Headers**

18:04 – 19:34

The instructor compares the original EC2 response with the CloudFront response.

Two important headers:

| Header                          | Meaning                                                                 |
| ------------------------------- | ----------------------------------------------------------------------- |
| `X-Cache: Miss from cloudfront` | Content was not available in the cache and was fetched from the origin. |
| `X-Cache: Hit from cloudfront`  | Content was served from the CloudFront cache.                           |

### **Demonstration**

**First request:**

```plaintext
X-Cache: Miss from cloudfront
```

CloudFront fetches the requested content from EC2.

**Second request:**

```plaintext
X-Cache: Hit from cloudfront
```

CloudFront serves the cached content.

This demonstrates the basic caching mechanism.

## **9. Interview Question: How Do You Prevent Direct Access to Your Origin?**

Important – 19:34 onwards

The instructor ends with an important interview question.

**Question:**

You have an EC2 instance or Load Balancer with CloudFront configured in front of it. What prevents users from bypassing CloudFront and directly accessing the origin server?

### **Problem**

Even after configuring CloudFront, the EC2 instance might still have a publicly accessible IP address or DNS name.

A user could directly access:

```plaintext
http://ec2-public-dns
```

This bypasses CloudFront.

Consequences:

- CloudFront caching can be bypassed.
- Origin protection is weakened.
- Direct traffic can increase origin load.

### **Possible solutions**

**1. Restrict EC2 Security Group access**

Allow inbound HTTP/HTTPS traffic only from the AWS-managed CloudFront origin-facing prefix list, where applicable.

**2. Custom Origin Header**

Configure CloudFront to send a secret custom header to the origin.

Configure the application or reverse proxy to reject requests without the expected header.

**3. Use AWS WAF**

Attach AWS WAF to CloudFront to filter unwanted incoming requests.

**4. Use an Application Load Balancer**

Place an ALB in front of the application and restrict its access to CloudFront-originated traffic.

**Important:** For S3 origins, use Origin Access Control (OAC) to restrict access to CloudFront rather than making the bucket public.

## **10. Important AWS Exam Takeaways**

| Concept       | Remember                                   |
| ------------- | ------------------------------------------ |
| CloudFront    | AWS CDN                                    |
| Distribution  | CloudFront delivery configuration          |
| Origin        | Original source of content                 |
| Edge Location | Location used to cache and deliver content |
| Cache Hit     | Content served from cache                  |
| Cache Miss    | Content fetched from origin                |
| TTL           | How long content can remain cached         |
| Origin Path   | Optional path appended to origin requests  |
| Custom Header | Additional header sent to origin           |
| Deployment    | Distribution configuration propagation     |
| OAC           | Secure access to S3 origins                |
| AWS WAF       | Web application firewall                   |

## **11. Video Timeline – Quick Revision**

| Timestamp   | Topic                                          |
| ----------- | ---------------------------------------------- |
| 00:00–01:39 | CloudFront introduction and latency problem    |
| 01:39–04:25 | Edge Locations and caching mechanism           |
| 04:25–05:48 | Large file delivery and streaming              |
| 05:48–09:26 | Benefits and real-world use cases              |
| 09:26–11:07 | Existing EC2 and Nginx setup                   |
| 11:07–15:47 | Distribution, origin, headers and cache policy |
| 15:47–18:04 | Deployment and propagation                     |
| 18:04–19:34 | Cache Hit and Cache Miss demonstration         |
| 19:34–20:47 | Preventing direct access to the origin         |

**My recommendation for AWS Solutions Architect / DevOps Professional preparation:** Pay particular attention to caching policies, TTL, cache invalidation, origin protection, OAC, ALB integration and CloudFront with S3. These are more valuable to understand deeply than memorizing the number of Edge Locations.

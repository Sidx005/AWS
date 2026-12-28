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

# Full Stack CRUD App with multi containers

## **Chapter 14: Understanding Multi-Container Applications**

### **1. Application Architecture**

\- Application consists of **two containers**:

1. **API Container:** Node.js/Express API.
2. **Database Container:** Stores application data.

### **2. API Container**

- Uses a custom Docker image uploaded to Docker Hub.
- Runs on **port 3000**.
- Connects to the database using environment variables.
- Implements CRUD operations for notes.

### **3. Database Container**

- Uses a default database image.
- Requires environment variables:
  - Root username
  - Root password
- Uses a **Docker volume** to persist database data.
- Database credentials must match those configured in the API container.

### **4. API Endpoints**

| HTTP Method | Endpoint     | Purpose                  |
| ----------- | ------------ | ------------------------ |
| GET         | `/notes`     | Retrieve all notes       |
| GET         | `/notes/:id` | Retrieve a specific note |
| POST        | `/notes`     | Create a note            |
| PATCH       | `/notes/:id` | Update a note            |
| DELETE      | `/notes/:id` | Delete a note            |

### **5. Important Concepts**

- **Environment Variables:** Configure database connection details.
- **Volumes:** Ensure database data persists.
- **Container Networking:** API container needs the database container's IP/hostname and port to connect.
- **Mongoose:** Node.js library used to connect to MongoDB.

### **Key Takeaway for AWS ECS**

A multi-container application runs multiple containers that work together to deliver one application.

**Example architecture:**

**API Container**

Node.js / Express · Port 3000

**Database Container**

MongoDB · Persistent Volume

**Remember:** In ECS, containers belonging to the same task can communicate using `localhost` when they share the task's network namespace. The Docker Compose example's container IP approach is not necessarily how ECS networking is configured.




```yaml
version: "3"
services:
  api:
    build: .
    image: kodekloud/ecs-project2
    environment:
      - MONGO_USER=mongo
      - MONGO_PASSWORD=password
      - MONGO_IP=mongo
      - MONGO_PORT=27017
    ports:
      - "3000:3000"
  mongo:
    image: mongo
    environment:
      - MONGO_INITDB_ROOT_USERNAME=mongo
      - MONGO_INITDB_ROOT_PASSWORD=password
    volumes:
      - mongo-db:/data/db

volumes:
  mongo-db

```



# **Chapter 16: Demo – Creating a Multi-Container Application**

## **1. Create ECS Task Definition**

- Launch type: **AWS Fargate**
- OS: Linux
- Task execution role: `ecsTaskExecutionRole`
- Configure CPU and memory.
- Add two containers:

| Container | Image                        | Port  | Purpose             |
| --------- | ---------------------------- | ----- | ------------------- |
| Database  | MongoDB (Docker Hub)         | 27017 | Store notes         |
| Web API   | Custom Node.js/Express image | 3000  | Handle API requests |

## **2. Configure Environment Variables**

**MongoDB container:**

- `MONGO_INITDB_ROOT_USERNAME`
- `MONGO_INITDB_ROOT_PASSWORD`

**Web API container:**

- Database username
- Database password
- Database host: `localhost`
- Database port: `27017`

**Important:** Containers within the same ECS task using Fargate's `awsvpc` networking can communicate through `localhost`.

## **3. Configure Persistent Storage (EFS)**

- Create an **Amazon EFS (Elastic File System)**.
- Select the same VPC as the ECS cluster.
- Select the required subnets.
- Create an EFS security group.
- Allow inbound NFS traffic (TCP 2049) only from the ECS security group.
- Add EFS as a volume in the ECS task definition.
- Mount it inside MongoDB at:

```plaintext
/data/db
```

**Why EFS?** Persists database data even when containers stop or restart.

## **4. Create ECS Service**

- Launch type: Fargate.
- Select the newly created task definition.
- Service name: Notes App Service.
- Desired tasks: 1.
- Select correct VPC, subnets and ECS security group.

## **5. Configure Application Load Balancer (ALB)**

Create an internet-facing Application Load Balancer.

| Configuration  | Value           |
| -------------- | --------------- |
| Name           | notes-lb        |
| Scheme         | Internet-facing |
| IP address     | IPv4            |
| Listener       | HTTP 80         |
| Security Group | lb-sg           |

**Purpose:** Users access the application through the ALB instead of directly accessing container IP addresses.

## **6. Configure Target Group**

A target group defines which resources receive traffic from the load balancer.

| Configuration        | Value        |
| -------------------- | ------------ |
| Target type          | IP addresses |
| Protocol             | HTTP         |
| Port                 | 3000         |
| Health check path    | `/notes`     |
| Health check success | HTTP 200     |

**Health checks:**

- ALB periodically sends HTTP requests to the configured endpoint.
- HTTP 200 means healthy.
- Unsuccessful health checks mark the target unhealthy.
- Unhealthy targets don't receive normal traffic.

**Important:** ECS Fargate uses IP address targets, not EC2 instance targets.

## **7. Connect ALB to ECS Service**

- Select the ALB in ECS service configuration.
- Choose the **Web API container**, not MongoDB.
- Container port: 3000.
- ALB listener port: 80.
- Forward traffic to the target group.

**Application Architecture**

**Users / Frontend**

HTTP :80

**Application Load Balancer**

Listener :80

**ECS Fargate Task**

**Web API Container**

Node.js · Port 3000

**MongoDB Container**

Port 27017

**Amazon EFS**

Persistent database storage

## **8. Test the Application**

- Wait until ECS task reaches **RUNNING** state.
- Both containers should be running.
- Test API directly using task IP and port 3000.
- Test through ALB DNS name using port 80.

Example:

```http
GET http://<ALB-DNS>/notes
POST http://<ALB-DNS>/notes
```

POST request sends JSON containing title and body.

## **9. Security Group Configuration**

Final security configuration:

| Security Group | Inbound rule | Source               |
| -------------- | ------------ | -------------------- |
| ALB SG         | HTTP 80      | Anywhere (0.0.0.0/0) |
| ECS SG         | TCP 3000     | ALB Security Group   |
| EFS SG         | NFS 2049     | ECS Security Group   |

**Key security concept:** ECS should not accept application traffic directly from everyone. Only the load balancer should be allowed to access port 3000.

# **Chapter 17: Conclusion**

The demonstration covered deploying a multi-container application using:

- Amazon ECS
- AWS Fargate
- Docker images
- Task Definitions
- ECS Services
- Amazon EFS
- Application Load Balancer
- Target Groups
- Health Checks
- Security Groups

## **Important AWS DevOps Exam Revision**

| Topic               | What to remember                         |
| ------------------- | ---------------------------------------- |
| ECS Task Definition | Blueprint for containers                 |
| ECS Service         | Maintains desired number of tasks        |
| Fargate             | Serverless container compute             |
| EFS                 | Persistent shared file storage           |
| ALB                 | Distributes incoming application traffic |
| Target Group        | Defines destinations for traffic         |
| Health Check        | Determines target health                 |
| Security Groups     | Control inbound/outbound traffic         |

Most important takeaway

**Understand the difference between Task Definition, Task, and Service:**

1. Task Definition = Blueprint.
2. Task = Running instance of that blueprint.
3. Service = Maintains and manages the desired number of running tasks.

**One additional exam note:** The demo uses EFS for persistent storage with Fargate. Fargate also supports ephemeral task storage, but that storage isn't a replacement for persistent EFS storage.

## Creating Security Group

<img width="548" height="409" alt="image" src="https://github.com/user-attachments/assets/9cfcbc32-16b7-4cbc-a248-342e30e52c55" />

<img width="925" height="441" alt="image" src="https://github.com/user-attachments/assets/5a4e3982-1c8a-4d61-bc1d-36b6b48da3a2" />


<img width="843" height="485" alt="image" src="https://github.com/user-attachments/assets/2ebdbaa9-e649-4412-bb4e-6cfd11ea7d24" />

<img width="857" height="474" alt="image" src="https://github.com/user-attachments/assets/052c876f-b529-461d-88b2-d347f9632fa7" />


## Creating Task Definition

<img width="831" height="472" alt="image" src="https://github.com/user-attachments/assets/85170ae1-14c1-441d-9f82-e970c56e3fce" />
<img width="544" height="344" alt="image" src="https://github.com/user-attachments/assets/244566c9-682e-4296-8a12-005fd28e602e" />


<img width="773" height="428" alt="image" src="https://github.com/user-attachments/assets/79abd456-f0a2-4142-993d-738d63fec07a" />

## Container 1 (DB Container)

<img width="707" height="521" alt="image" src="https://github.com/user-attachments/assets/594c2e8c-8469-459a-8a4d-ba78af7ea2d6" />


## MONGO Port

<img width="639" height="462" alt="image" src="https://github.com/user-attachments/assets/d1a4c016-b456-4ed7-80bc-7429067bf942" />


<img width="671" height="333" alt="image" src="https://github.com/user-attachments/assets/5919e79b-4d5f-4167-af63-4ac70068e725" />


## STORAGE & LOGGING

<img width="678" height="370" alt="image" src="https://github.com/user-attachments/assets/8d907228-80ee-4261-b397-ef1d2227d2b9" />




## Container 2 (API Backend Container)

<img width="604" height="438" alt="image" src="https://github.com/user-attachments/assets/88f6e0c9-4482-45d1-8cf9-5a306a3f5299" />

<img width="681" height="424" alt="image" src="https://github.com/user-attachments/assets/22cf3ede-5b79-42fd-822e-324ce26e8394" />

<img width="679" height="395" alt="image" src="https://github.com/user-attachments/assets/3fd03819-f665-4f9c-b5a5-9d9da8f3a507" />


<img width="834" height="506" alt="image" src="https://github.com/user-attachments/assets/6038aae7-b6a0-47ac-a841-a968ff63be37" />


## Volumes

<img width="709" height="409" alt="image" src="https://github.com/user-attachments/assets/b2260d27-6921-4d1f-a662-75c18efd7013" />

<img width="616" height="399" alt="image" src="https://github.com/user-attachments/assets/a58b776b-f00d-40ad-9505-2f093dda0337" />

<img width="849" height="479" alt="image" src="https://github.com/user-attachments/assets/667873f6-058c-48fd-a1f0-32e36c3b2d1e" />

<img width="593" height="432" alt="image" src="https://github.com/user-attachments/assets/5b25fbcb-2de5-4011-8fb7-e704d62004a9" />

<img width="748" height="364" alt="image" src="https://github.com/user-attachments/assets/a75340a4-629f-4268-9eb1-74dab58e09b8" />

<img width="771" height="491" alt="image" src="https://github.com/user-attachments/assets/ad640530-b7ad-422a-a6c9-a5b76c8b299b" />

<img width="581" height="521" alt="image" src="https://github.com/user-attachments/assets/80784a9b-1ab3-46b9-9b03-08974cb6fc07" />

<img width="909" height="278" alt="image" src="https://github.com/user-attachments/assets/e1419ea8-19aa-4a0a-a382-57f25a647b96" />

<img width="714" height="524" alt="image" src="https://github.com/user-attachments/assets/86d827cb-e211-4437-9f50-76c7c7386eba" />

<img width="748" height="378" alt="image" src="https://github.com/user-attachments/assets/3e1a44ee-8eb2-4a33-9604-ce7bea3d45e6" />


<img width="579" height="432" alt="image" src="https://github.com/user-attachments/assets/f08d15db-0bb4-4cb2-9f1c-db4ba20a93b5" />

<img width="750" height="426" alt="image" src="https://github.com/user-attachments/assets/5c022f24-b672-4ecd-8aca-7385a91429e9" />


<img width="768" height="384" alt="image" src="https://github.com/user-attachments/assets/aea7f517-ad64-4a3b-8ac9-fa5c782dcb7e" />


<img width="622" height="494" alt="image" src="https://github.com/user-attachments/assets/2c8fb358-217d-499c-aa6d-d2ae29fa4126" />

<img width="684" height="415" alt="image" src="https://github.com/user-attachments/assets/b4ab006c-0126-42d9-9e51-710d423ebfeb" />



## Confiduring Load Balancer

<img width="590" height="354" alt="image" src="https://github.com/user-attachments/assets/46aebe24-190f-448a-b56d-60f0ffa4cb9f" />


<img width="641" height="428" alt="image" src="https://github.com/user-attachments/assets/7c993362-6327-437a-9f14-5e9a5fe25f4d" />

## Security Group for Load Balancer

<img width="771" height="529" alt="image" src="https://github.com/user-attachments/assets/3e21acd0-9c71-4e2f-ae60-415095fdc65d" />

<img width="877" height="353" alt="image" src="https://github.com/user-attachments/assets/173ce619-3b91-42a8-889a-9524dbd4fda8" />

<img width="763" height="364" alt="image" src="https://github.com/user-attachments/assets/2f5499af-95b0-4c4a-a55c-5fd246ea0001" />


<img width="774" height="469" alt="image" src="https://github.com/user-attachments/assets/a6915848-3a3d-4303-8748-e503f5763267" />

## Setting up the rules for LB

<img width="643" height="298" alt="image" src="https://github.com/user-attachments/assets/95c79270-d312-4c75-8117-2e79c06e4a7d" />

<img width="571" height="431" alt="image" src="https://github.com/user-attachments/assets/a10647da-0174-4b9d-b09a-395b40ade3eb" />

<img width="460" height="420" alt="image" src="https://github.com/user-attachments/assets/b840fc2a-f1dc-4870-aa84-1e4fffd8b9e5" />


<img width="617" height="439" alt="image" src="https://github.com/user-attachments/assets/8c06871f-c507-401c-87a3-04a28071ffb1" />



## Health checks

<img width="465" height="203" alt="image" src="https://github.com/user-attachments/assets/cffd7dee-666f-453f-9dd6-aac6d7ec2929" />

<img width="476" height="330" alt="image" src="https://github.com/user-attachments/assets/8b5cf982-136f-4bec-99f3-2b6540e95a3d" />

<img width="483" height="269" alt="image" src="https://github.com/user-attachments/assets/d657745c-fe7e-4faf-a232-e1cfd361f61e" />

<img width="734" height="324" alt="image" src="https://github.com/user-attachments/assets/351dba9e-948a-4e8a-92d0-26b2f5b806e5" />

<img width="583" height="417" alt="image" src="https://github.com/user-attachments/assets/18a87f50-b202-4421-99f4-3231e3f39fd9" />


**Create Load Balancer**


<img width="808" height="437" alt="image" src="https://github.com/user-attachments/assets/bd373c6f-c63c-4ba0-a186-19137bc04a34" />

<img width="574" height="498" alt="image" src="https://github.com/user-attachments/assets/31c9cdd2-4169-4b63-ad25-bb1dab1279ca" />

<img width="863" height="380" alt="image" src="https://github.com/user-attachments/assets/829e6166-5b99-431e-9da1-31f79dfbb6e2" />


<img width="830" height="538" alt="image" src="https://github.com/user-attachments/assets/e19b32a0-5f85-4586-9939-34b78a6ddc57" />



## Testing with Postman

<img width="725" height="382" alt="image" src="https://github.com/user-attachments/assets/dfea828e-e42e-4152-8977-9a1fb182be16" />

<img width="759" height="412" alt="image" src="https://github.com/user-attachments/assets/ee2bf3f5-4407-47ab-b624-0da7a8caeb96" />



<img width="689" height="509" alt="image" src="https://github.com/user-attachments/assets/c2de6829-ec29-4db3-92fb-a34291b23715" />


<img width="815" height="491" alt="image" src="https://github.com/user-attachments/assets/6c9cb109-f50c-418a-b9d8-e976fb0decb4" />

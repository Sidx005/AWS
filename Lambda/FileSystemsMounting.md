# AWS Lambda – File System Mounting & Storage Options

## 1. File System Mounting with Amazon EFS

Lambda functions can access an **Amazon EFS file system** if they are configured to run inside a VPC.

### How it works

1. Create an EFS file system.
2. Create an EFS Access Point.
3. Configure the Lambda function to run inside a VPC with connectivity to EFS.
4. Mount EFS to a local directory during Lambda initialization.

### Limitations

- Each Lambda execution environment creates a connection to EFS.
- Too many concurrent Lambda instances can reach EFS connection limits.
- Sudden traffic bursts can cause connection burst-limit issues.

## 2. Lambda Storage Options

Lambda provides four main storage options:

### A. Ephemeral Storage (`/tmp`)

- **Maximum size:** 10 GB.
- **Persistence:** Temporary; data is lost when the execution environment is destroyed.
- **Type:** File system.
- **Access:** Only the individual execution environment.
- **Modification:** Read and write supported.
- **Pricing:** 512 MB included; additional storage is charged.
- **Speed:** Fast local storage.

### B. Lambda Layers

- **Maximum:** 5 layers per function.
- **Size:** Up to 250 MB total unzipped deployment package size.
- **Persistence:** Immutable and versioned.
- **Type:** Archive containing code and dependencies.
- **Modification:** Cannot modify layer contents at runtime.
- **Pricing:** No separate charge for storing or using layers.
- **Access:** Requires appropriate permissions to publish and attach layers.
- **Sharing:** Available to multiple Lambda functions.

### C. Amazon S3

- **Size:** Scalable object storage.
- **Persistence:** Durable.
- **Type:** Object storage.
- **Modification:** Objects can be uploaded, replaced and retrieved.
- **Access:** Through S3 APIs.
- **Pricing:** Storage + requests + data transfer.
- **Permissions:** Requires appropriate IAM permissions.
- **Sharing:** Shared across Lambda functions.
- **Access:** Network-based storage.

### D. Amazon EFS

- **Size:** Elastic storage.
- **Persistence:** Durable.
- **Type:** Network file system.
- **Modification:** Read and write supported.
- **Access:** Standard file system operations.
- **Pricing:** Storage + throughput and applicable data transfer.
- **Sharing:** Shared across Lambda functions.
- **Access:** Mounted as a network file system.

## 3. Storage Comparison

| Feature | `/tmp` | Lambda Layers | S3 | EFS |
|---|---|---|---|---|
| Storage type | File system | Archive | Object | File system |
| Persistence | Temporary | Immutable | Durable | Durable |
| Dynamic data | Yes | No | Yes | Yes |
| Shared across functions | No | Yes | Yes | Yes |
| Access method | File operations | Direct access | S3 API | File operations |
| Main purpose | Temporary files | Shared dependencies | Object storage | Shared file storage |

## 4. Quick Revision – Which One to Use?

- **`/tmp`:** Temporary files and processing data within a Lambda execution environment.
- **Lambda Layers:** Reusable libraries and common code.
- **S3:** Store and retrieve objects such as files, images and datasets.
- **EFS:** Shared file-system storage that multiple Lambda functions can access.

**Remember:**
- `/tmp` = Temporary local storage.
- Layers = Reusable, immutable code.
- S3 = Shared object storage.
- EFS = Shared network file system.

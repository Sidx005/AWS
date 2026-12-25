# CloudWatch Custom Metrics

- Possibility to define and send your own custom metrics to CloudWatch
- Example: memory (RAM) usage, disk space, number of logged in users...
- Use API call **PutMetricData**
- Ability to use dimensions (attributes) to segment metrics.
  - Instance.md
  - Environment.name
- Metric Resolution (**StorageResolution** API parameter - two possible value):
  - Standard: 1 minute (60 seconds)
  - High Resolution: 1/5/10/30 second(s) - Higher cost.

- **Important:** Accepts metric data points two weeks in the past and two hours in the future (make sure to configure your EC2 instance time correctly)

<img width="497" height="302" alt="image" src="https://github.com/user-attachments/assets/7e9afaf8-27a9-4cfe-bd9c-8a0900de11cf" />

<img width="350" height="146" alt="image" src="https://github.com/user-attachments/assets/0f25ebd7-657e-4cec-b227-b0a1108c2371" />


<img width="473" height="66" alt="image" src="https://github.com/user-attachments/assets/2ee42eb1-fd58-4dec-9f52-0a7f72ae9d7a" />
<img width="642" height="234" alt="image" src="https://github.com/user-attachments/assets/f62a4ac7-1fb8-4f88-8ff9-b6e619400f19" />

<img width="510" height="313" alt="image" src="https://github.com/user-attachments/assets/047a4c54-09db-42c5-8ab8-260247e478d2" />

# AWS Services

- [AWS Services](#AWS_Services)
- [Pricing/Costs](#Pricing/Costs)
- [Support Plans](#Support_Plans)
- [Disaster Recovery Strategies](#Disaster_Recovery_Strategies)


### Compute

- **EC2**
  - Elastic Compute Cloud
  - Virtual Machine
  - scalable, durable, highly available
  - root Volume = EBS

- **Lightsail**
  - Virtual Machine
  - More cost effective compared to EC2

- **Elastic Beanstalk**
  - For PaaS use
  - For web applications and services
    - Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker

- **Lambda**
  - Serverless compute solution
  - Supports Java, Go, PowerShell, Node.js, C#, Python, or Ruby
  - PaaS & Function as a Service
  - Executes code without the need of software
  - Event-driven -> triggerable by other services
  - Runs Cloud9 in background
  - Possible to just run a program
  - No storage or infrastructure needed
  - Typically stateless

- **X-Ray**
  - Analyze and debug serverless applications
  - e.g. in Lambda

- **Fargate**
  - Serverless compute platform for containers

- **ECS**
  - Elastic Container Service
  - E.g. for Docker containers

- **ECR**
  - Elastic Container Registry

- **EKS**
  - Elastic Kubernetes Service

- **AWS Batch**
  - Runs batch jobs at any scale

- **Elastic Beanstalk**
  - PaaS
  - Deploy and Manage Applications

- **Step Functions**
  - Visualization tool for developers
  - Visualize workflow / to do steps and code

### Storage

- **S3**
  - Simple Storage Service
  - 99.999999999% durable
  - Seamlessly scalable
  - Data is stored as objects in buckets
  - No server necessary
  - Gets copied to 3 AZs with 2 copies on different datacenters
  - Single file can have up to 5 TB size
  - After changing a file it has to be reuploaded
  - Can host static web server without the need of EC2
  - Scalable, durable (11 9s)
  - Versioning possible (even deleted Objects are retrievable)
  - S3 Lifecycle
    - create rules to move files to different storage types automatically
    - alternative to lifecycle: Intelligent Tiering will check for file access automatically
  - Events like uploading a file can trigger a lambda function
  - transfer acceleration possible



  - **Storage classes**
    - Standard
    - Intelligent-Tiering
      - Moves unaccessed data after 30 days to a less frequently accessed tier
    - Standard-IA
      - IA = Infrequent Access
      - Low cost meets high performance
      - For data accessed less frequently
      - High throughput, low latency
    - One-Zone-IA
      - Like Standard-IA
      - Data only in one AZ but still copied between datacenters
    - S3 Glacier
      - Frozen data
      - Secure, durable
      - Low-cost
      - High-latency (few minutes to hours)
      - options
        - Glacier Instant Retrieval
        - Glacier Flexible Retrievel
        - S3 Glacier Deep Archive
          - Frozen data
          - Secure, durable
          - Even lower costs
          - Access once or twice a year
          - Very high latency

- **EBS**
  - Elastic Block Store
  - Expansive
  - Storage is saved in predefined blocks
  - Predefined in size
  - Only the used block gets refreshed -> faster
  - Faster than Object Storage
  - Default EC2 storage

- **EFS**
  - Elastic File System
  - Shared drive
  - Like NAS -> mountable to EC2

- **S3 Express Zone**
  - Single-digit millisecond latency

- **Storage Pricing**
  - Transfer in is free
  - Transfer out costs
  - Consider storage class types, amount of storage, number of requests, amount of data transfer

### Management and Governance

- **CLI** - Command Line Interface

- **Management Console**
  - Main dashboard
  - Managing AWS services via GUI in browser

- **SSM Systems Manager**
  - Manage connected AWS accounts and policies
  - Maintain resources
  - Can connect to machines directly
    - No SSH or IAM role necessary for machine
  - Patch manager - to automate patching
  - Run commands on multiple machines
  - SSM Agent is necessary on system to maintain
  - IAM Role for SSM Use necessary

- **Config**
  - Assess, audit, evaluate configurations of AWS resources

- **Cloudwatch**
  - Resource monitoring and logging
  - Metrics, logs (via Cloudtrail), alarms

- **CloudTrail**
  - Governance, compliance, operational auditing
  - Monitoring of user/account activity and API usage

- **CloudFormation**
  - Easier creation for infrastructure / multiple resources

- **AWS Well-Architected Framework & Tool**
  - Best practices for all areas in AWS

- **Auto-Scaling**

- **Trusted Advisor**
  - Service to monitor and advise regarding resource usage
  - Uses Well-Architected Framework

- **Organizations**
  - Manage multiple accounts
  - Apply policies
  - Root account = management account
    - Responsible for payment
  - Organizational units -> category e.g. "Sales"
    - Accounts inside units

- **Quota**
  - Shows limitations and quotas of services

- **Quicksight**
  - Business intelligence service

- **Amazon Chime**
  - Communication service like Google Meet

- **Directory Service**
  - Helps migrate directory services to cloud (like Active Directory)

- **Connect**

- **WorkMail**

- **SNS** - Simple Notification Service
  - Get email or SMS notifications on specified events

- **SQS** - Simple Queue Service
  - Queues messages for microservices, OSes, serverless Apps

### Networking

- **VPC**
  - Virtual Private Network
  - Isolated network service
  - Scalable, durable, highly available
  - main Network Environment
    - including Subnets, Route Tables, Internet Gateways, VPN, NAT Gateway, NACL, Instances, Security Groups
  - "Flow Logs" - captures network traffic (in/out)
    - Sendable to Cloudwatch/S3/Data Firehose

- **Route 53**
  - DNS
    - Domain Name Service
    - Domain registration
    - Lets you route multiple resources to one domain
    - Different routing types
      - Simple routing
      - Failover
      - Geolocation Routing
      - Weighted routing
      - IP-based routing
      - Latency routing
    - Route 53 HealthCheck
      - Checks if a webserver is reachable

- **CloudFront**
  - CDN Service
    - Content Delivery Network
  - Speeds up distribution of static and dynamic websites
    - HTML, CSS, JS, image files
  - Worldwide network using edge locations
    - Content is cached in closest edge location based on request IP location
  - More than 600 Edge Locations worldwide
    - Also called POP, Points of Presence
  - Not free
    - Data transfer between CloudFront and other AWS services free
    - Cost factors: traffic, depending on location; requests; outgoing data transfer
  - Geo-restrictions possible
  - Lambda@Edge - run code closer to app / reduce latency
  - Included
    - Blue/green deployment
    - Real-time metrics and logging

- **Global Accelerator**
  - Helps make services globally accessible

### Security

- **IAM**
  - Identity and Access Management
  - IDaaS -> Identity as a Service
  - Global & free

- **Inspector**
  - Checks whole infrastructure for vulnerabilities
  - Not usable with all OSs
  - Practical when too many resources exist for checking manually

- **Cogito**

- **Shield**
  - DDoS protection (attack to overwhelm the servers)

- **Artifact**
  - Access to AWS & ISV (third-party) security and compliance reports

- **KMS**
  - Key Management Service
  - Managed by AWS or oneself
  - Stores keys or can connect to CloudHSM

- **CloudHSM**
  - Cloud-based hardware security module
  - Create and manage keys
    - FIPS-140-2 standard
    - Can be required legally
  - Fully managed

- **Macie**
  - Data security and data privacy service using machine learning
  - For sensitive data in S3
  - Checks S3 bucket for specific sensitive information visible
  - Automated sensitive data discovery

- **GuardDuty**
  - Intelligent threat detection for accounts & workloads

- **ACM**
  - Certificate Manager
  - SSL/TLS certificate
  - AES256 encryption method

- **VPC Flow Log**
  - Logs / monitors traffic
  - Diagnoses security rules
  - Determines the direction of traffic to and from network

- **WAF**
  - Web Application Firewall

- **Security Hub**

### Infrastructure / Migration

- **AWS Snowmobile**
  - Truck brings exabyte-scale storage to the company
  - Easy/fast transfer of big data migration to cloud
  - Outdated now
  - Now you get a direct connection (without ISP) to the data server
    - Still with implemented security

- **Outpost AWS**
  - Using AWS on-premises
  - AWS sends you the necessary infrastructure
  - Get a rack on-premises
  - Possible to use hybrid solutions with Direct Connect or VPN

### Database

- **RDS**
  - Relational Database Service
  - AWS supports certain database engines
    - Might be used as DaaS
      - Oracle, MySQL, ...

- **DynamoDB**
  - NoSQL Database
  - Not relational

- **Redshift**

- **Aurora**

- **EMR**
  - Elastic MapReduce
  - Managed cluster platform
  - Simplifies running big data frameworks

### AI

- **SageMaker**
  - AWS machine learning software




# Pricing/Costs

| Service                     | Description                                                                                  | Key Features                                                            | Use Cases                                           |
|-----------------------------|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|-----------------------------------------------------|
| **AWS Cost Explorer**       | A tool to visualize, understand, and manage AWS costs and usage over time.                   | Cost and usage reports, forecasts, cost allocation tags, RI recommendations | Visualizing and analyzing cost data, budget planning |
| **AWS Budgets**             | Allows setting custom cost and usage budgets and receiving alerts when thresholds are exceeded. | Budget alerts, actual and forecasted cost tracking                      | Budget management, cost control                     |
| **AWS Cost and Usage Report (CUR)** | Provides the most detailed information about AWS costs and usage, available at hourly, daily, or monthly granularity. | Detailed billing data, customizable reports, integration with Amazon Redshift and Athena | Detailed cost analysis, custom billing solutions    |
| **AWS Billing and Cost Management** | The central place to view and manage AWS account charges and payments.                 | Invoice management, payment methods, consolidated billing, free tier tracking | Account billing, payment tracking, multi-account billing |
| **AWS Trusted Advisor**     | An online resource to help reduce cost, increase performance, and improve security by optimizing AWS environment. | Cost optimization checks, security checks, performance checks           | Cost savings, security improvement, performance enhancement |
| **AWS Compute Optimizer**   | Recommends optimal AWS resources for your workloads to reduce costs and improve performance.  | EC2, Lambda, and Auto Scaling recommendations                           | Resource optimization, cost reduction               |
| **AWS Pricing Calculator**  | Allows estimating the cost of AWS services based on expected usage.                         | Custom pricing estimates, service cost breakdowns, savings plans, TCO calculator | Cost estimation, financial planning                 |
| **AWS Service Catalog**     | Enables organizations to create and manage catalogs of IT services that are approved for use on AWS. | Service management, cost control, compliance                             | Service catalog management, cost governance         |
| **AWS Cost Anomaly Detection** | Uses machine learning to detect anomalous spend patterns on your AWS account.               | Anomaly alerts, root cause analysis                                      | Fraud detection, cost monitoring                     |




# Support Plans


![Screenshot 2024-06-18 at 09 48 57](https://github.com/Tostares/deham14/assets/92633613/3023ae13-6ae6-48ed-a957-664169ac91ce)


| Feature                      | Basic                | Developer           | Business             | Enterprise On-Ramp    | Enterprise            |
|------------------------------|----------------------|---------------------|----------------------|-----------------------|-----------------------|
| Cost                         | Free                 | $29/month           | Greater of $100 or 10% of monthly AWS usage | Greater of $5,500 or 10% of monthly AWS usage | Greater of $15,000 or 10% of monthly AWS usage |
| 24x7 Access to Cloud Support Engineers | No | Business Hours via Email | Yes | Yes | Yes |
| Response Time                | General guidance: 24 hours | General guidance: 24 hours | < 1 hour for urgent issues | < 30 minutes for urgent issues | < 15 minutes for critical issues |
| Personalized Support         | No                   | No                  | Yes                  | Yes                   | Yes                   |
| Support API                  | No                   | No                  | Yes                  | Yes                   | Yes                   |
| Trusted Advisor              | Basic Checks         | Basic Checks        | Full Set of Checks   | Full Set of Checks    | Full Set of Checks    |
| Technical Account Manager    | No                   | No                  | No                   | No                    | Yes                   |
| Architecture Support         | No                   | General Guidance    | Contextual Guidance  | Consultative Review   | Consultative Review   |
| Training                     | Self-paced labs      | Self-paced labs     | Self-paced labs + 7 core services | Self-paced labs + 15 core services | Self-paced labs + All services   |
| Case Severity / Response Time | N/A                 | General: 24 hours   | Urgent: < 1 hour     | Urgent: < 30 minutes  | Critical: < 15 minutes |

### Descriptions of Key Features

- **Cost**: Monthly cost of the support plan.
- **24x7 Access to Cloud Support Engineers**: Availability of AWS support engineers.
- **Response Time**: Time taken to respond to issues based on severity.
- **Personalized Support**: Availability of support tailored to your specific use cases.
- **Support API**: Programmatic access to support cases and Trusted Advisor checks.
- **Trusted Advisor**: Access to best practices (basic or full set of checks).
- **Technical Account Manager (TAM)**: A dedicated account manager for proactive guidance.
- **Architecture Support**: Level of support for architectural guidance.
- **Training**: Access to training and self-paced labs.
- **Case Severity / Response Time**: Specific response times based on case severity (e.g., critical issues).


# Disaster Recovery Strategies


![image](https://github.com/Tostares/deham14/assets/92633613/4624fb88-29c6-4780-bcc2-654ff0f7daa7)


- **Backup and Restore**
  - Store backups in AWS storage services (e.g., Amazon S3, Amazon S3 Glacier).
  - Use AWS Backup for centralized backup management.
  - Restore data and systems from backups in case of failure.

- **Pilot Light**
  - Maintain a minimal version of your environment always running in the cloud.
  - Keep critical core elements of your system (e.g., databases, core applications) up and running.
  - Use AWS Auto Scaling to quickly provision additional resources in case of disaster.

- **Warm Standby**
  - Run a scaled-down version of a fully functional environment.
  - Keep critical systems running at reduced capacity.
  - Quickly scale up to handle production load using AWS Auto Scaling and Elastic Load Balancing.

- **Multi-Site (Active-Active)**
  - Run full-capacity environments in two or more locations.
  - Distribute traffic across multiple sites using Amazon Route 53 for DNS routing.
  - Ensure high availability and load balancing with AWS services.

- **Automated and Orchestrated Recovery**
  - Use AWS CloudFormation and AWS Elastic Beanstalk to automate recovery processes.
  - Implement infrastructure as code for consistent and repeatable deployments.
  - Leverage AWS Systems Manager for automated configuration and management.

- **Hybrid Cloud**
  - Integrate on-premises infrastructure with AWS.
  - Use AWS Storage Gateway and AWS Direct Connect for seamless connectivity.
  - Implement data replication and backup strategies between on-premises and AWS environments.

- **Geographic Redundancy**
  - Deploy applications across multiple AWS regions.
  - Use Amazon Route 53 for global DNS load balancing and failover.
  - Ensure data replication and synchronization across regions using AWS services like Amazon RDS and Amazon DynamoDB Global Tables.

VPC
- Virtual Private Cloud
- isolated Network Service
- main Network Environment
  - including Subnets, Route Tables, Internet Gateways, VPN, NAT Gateway, NACL, Instances, Security Groups

EC2
- Elastic Compute Cloud
- Virtual Machine
- scalable, durable, highly available


S3
- Simple Storage Service
  - for applications and data
- object storage
- for hosting static website
- scalable, durable (11 9s (99.99999999999%)
- different storage classes
  - standard
  - Intelligent tiering
    - designed to optimize costs
    - works with two storages | moves unaccessed data to less frequently accessed data after 30 days
  - Standard IA
    - IA = infrequent access
    - high durability, low throughput/latency
    - for data that is accessed less frequently but requires rapid access when needed
    - lower costs
  - One-Zone IA
    - like Standard AI but only in one AZ
  - Glacier
    - frozen data
    - secure, durable
    - low cost
    - high latency
  - Glacier Deep Archive
    - frozen data
    - secure, durable
    - even lower cost
    - very high latency
    - suitable for access once or twice a year (used in finances/storing data for a long time)

EBS
- Elastic Block Store
  - block storage for use with EC2
  - expansive
  - faster than object storage

RDB
- Relational Database

Cloud Watch
- for monitoring

Route 53
- DNS (Domain Name Service)



# Connecting AWS Account to AWS CLI

get the Access Keys (in our case from the Sandbox)

`aws configure`

fill in the info:
```
AWS Access Key ID:  aws_access_key_"id=key"
AWS Secret Access Key: "aws_secret_access_key=secret_key"
Default region name: "region"
Default Output format: "json"
```

update the credentials file:

`cd .aws`

`nano credentials` 

insert:
```
[default]
aws_access_key_id=id_key
aws_secret_access_key=access_key
aws_session_token=one long token
```
check if it works
`aws s3 ls`
if no error shows it works.



# EC2 Commands

## Getting Information via CLI

Basically just AWS ec2 describe-"what you need"

`aws ec2 describe-subnets`

`aws ec2 describe-security-groups`

`aws ec2 describe-key-pairs`


## Creating EC2 Machine

format option 1:

`aws ec2 run-instances --image-id "ami-id" --count 1 --instance-type t2.micro --key-name "vockey" --security-group-ids "sg-id" --subnet-id "subnet-id" --associate-public-ip-address --query 'Instances[0].InstanceId' --output text`

format option 2 (with explanations):
```
aws ec2 run-instances \
--image-id "ami-number" \ # The Amazon Machine Image (AMI) ID to use
--count "1" \ # The number of instances to launch (in this case, 1)
--instance-type "t2.micro" \ # The instance type (t2.micro is a small, low-cost instance type)
--key-name "keypair" \ # The name of the key pair to use for SSH access
--security-group-ids _"security group" _\ # The security group ID to associate with the instance
--subnet-id "subnet-id" \ # The subnet ID in which to launch the instance
--associate-public-ip-address \ # Automatically associates a public IP address with the instance
--query "'Instances[0].InstanceId'" \ # Specifies the output to only return the instance ID
--output "text" # Specifies the output format as plain text
```



## EC2 - Start/Stop/Reboot

Starting

`aws ec2 start-instances --instance-ids`

Stopping

`aws ec2 stop-instances --instance-ids`

Rebooting

`aws ec2 reboot-instances --instance-ids`


# Creating a VPC with subnets, IGW, Route-Tables


1. Create a VPC

CIDR Block: 10.0.0.0/16)

`aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC},{Key=Environment,Value=Production}]'`


2. Create subnets

CIDR Blocks:
- 10.0.0.0/24
- 10.0.1.0/24
- 10.0.2.0/24
- 10.0.3.0/24

`aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.0.0/24 --availability-zone us-west-2a`

`aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.2.0/24 --availability-zone us-west-2a`

`aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.1.0/24 --availability-zone us-west-2b`

`aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.3.0/24 --availability-zone us-west-2b`


3. Create IGW (Internet Gateway)

`aws ec2 create-internet-gateway --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=fluffyway}]'`


4. Attach IGW to VPC

`aws ec2 attach-internet-gateway --internet-gateway-id igw-id --vpc-id vpc-id`


5. Create Route Tables

`aws ec2 create-route-table --vpc-id vpc-id`

Add a default route (0.0.0.0/0) to the internet gateway

`aws ec2 create-route --route-table-id rtb-id --destination-cidr-block 0.0.0.0/0 --gateway-id igw-id`


6. Accociate route tables to subnets

`aws ec2 associate-route-table --subnet-id subnet-id --route-table-id route-table-id`

`aws ec2 associate-route-table --subnet-id subnet-id --route-table-id rtb-id`


Creating the EC2 within the public Subnet

7. Create Security Group and Rules

`aws ec2 create-security-group --group-name sg-name --description "My security group" --vpc-id vpc-id`

`aws ec2 authorize-security-group-ingress --group-id sg-id --protocol tcp --port 22 --cidr 0.0.0.0/0`

`aws ec2 authorize-security-group-ingress --group-id sg-id --protocol tcp --port 80 --cidr 0.0.0.0/0`

8. Create EC2 with Webserver

`aws ec2 run-instances --image-id ami-id --count 1 --instance-type t2.micro --key-name vockey --security-group-ids sg-id --subnet-id subnet-id`

USER DATA
```
#!/bin/bash yum -y install httpd systemctl enable httpd systemctl start httpd echo '
Hello From Your Web Server!
' > /var/www/html/index.html
```

# AWS S3 Commands

### Bucket Operations

Create a new bucket

`aws s3 mb s3://<uniquebucketname> --region <region>`

### File Operations

Copy a file or directory to S3

`aws s3 cp <source> <destination>`

Sync contents of two directories

`aws s3 sync <source> <destination>`
- Syncs two directories. Changes will be updated


### Listing Buckets and Objects

List all buckets

`aws s3 ls`

List objects in a bucket (with human-readable size info)

`aws s3 ls <bucketname/directory/file> --human-readable --summarize`


### Object Operations

Upload an object to S3

`aws s3api put-object --bucket <bucketname> --key <keyname> --body <localfile>`

Download an object from S3

`aws s3api get-object --bucket <bucketname> --key <keyname> <localfile>`

Delete an object from S3

`aws s3api delete-object --bucket <bucketname> --key <keyname>`

Set ACL for an object to public-read

`aws s3api put-object-acl --bucket <bucketname> --key <keyname> --acl public-read`


### Additional Operations

Create a bucket in a specified region

`aws s3api create-bucket --bucket <bucketname> --region <region> --create-bucket-configuration LocationConstraint=<region>`

Set bucket to serve a static website (with index.html as index document)

`aws s3 website s3://<bucketname>/ --index-document index.html`

Copy local files to S3 bucket and set ACL to public-read

`aws s3 cp <localdir> s3://<bucketname>/ --recursive --acl public-read`

Check if files were copied successfully

`aws s3 ls <bucketname>`

Generate a time-limited pre-signed URL (with necessary credentials)

`aws s3 presign s3://<bucketname>/<objectkey> --expires-in <seconds> --no-sign-request`


### [Uploading Big Files](https://repost.aws/knowledge-center/s3-multipart-upload-cli)

`aws s3 cp large_test_file s3://DOC-EXAMPLE-BUCKET/ --metadata md5="examplemd5value1234/4Q"`

`aws s3api create-multipart-upload --bucket DOC-EXAMPLE-BUCKET --key large_test_file`


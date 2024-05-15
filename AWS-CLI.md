# Connecting AWS Account to AWS CLI

get the Access Keys (in our case from the Sandbox)

'aws configure'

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
'aws s3 ls`
if no error shows it works.

# Getting Information from CLI

Basically just AWS ec2 describe-"what you need"

`aws ec2 describe-subnets`

`aws ec2 describe-security-groups`

`aws ec2 describe-key-pairs`


# Creating EC2 Machine

format option 1:
```
aws ec2 run-instances --image-id "ami-id" --count 1 --instance-type t2.micro --key-name "vockey" --security-group-ids "sg-id" --subnet-id "subnet-id" --associate-public-ip-address --query 'Instances[0].InstanceId' --output text
```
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

# Uploading Big Files

`aws s3 cp large_test_file s3://DOC-EXAMPLE-BUCKET/ --metadata md5="examplemd5value1234/4Q"`

`aws s3api create-multipart-upload --bucket DOC-EXAMPLE-BUCKET --key large_test_file`

https://repost.aws/knowledge-center/s3-multipart-upload-cli

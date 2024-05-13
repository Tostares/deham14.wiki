aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC},{Key=Environment,Value=Production}]'


aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.0.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.2.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.1.0/24 --availability-zone us-west-2b

aws ec2 create-subnet --vpc-id vpc-id --cidr-block 10.0.3.0/24 --availability-zone us-west-2b


aws ec2 attach-internet-gateway --internet-gateway-id igw-id --vpc-id vpc-id

aws ec2 create-route-table --vpc-id vpc-id




# Attach the internet gateway to your VPC
aws ec2 attach-internet-gateway --internet-gateway-id vpc-id --vpc-id vpc-id




# Add a default route (0.0.0.0/0) to the internet gateway
aws ec2 create-route --route-table-id rtb-id --destination-cidr-block 0.0.0.0/0 --gateway-id igw-id 

aws ec2 create-route-table --vpc-id vpc-id


aws ec2 associate-route-table --subnet-id <subnet-id> --route-table-id <route-table-id>



aws ec2 associate-route-table --subnet-id subnet-id --route-table-id rtb-id


aws ec2 run-instances --image-id ami-id --count 1 --instance-type t2.micro --key-name vockey --security-group-ids sg-id --subnet-id subnet-id


aws ec2 create-security-group --group-name my-security-group --description "My security group" --vpc-id vpc-0aa5ae27b59979100

aws ec2 authorize-security-group-ingress --group-id sg-id --protocol tcp --port 22 --cidr 0.0.0.0/0




aws ec2 authorize-security-group-ingress --group-id sg-id --protocol tcp --port 80 --cidr 0.0.0.0/0


USER DATA

#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html


aws ec2 run-instances --image-id <ami-id> --count 1 --instance-type t2.micro --key-name <key-pair-name> --security-group-ids <security-group-id> --subnet-id <subnet-id>

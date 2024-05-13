aws ec2 create-subnet --vpc-id vpc-0aa5ae27b59979100--cidr-block 10.0.0.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id vpc-0aa5ae27b59979100--cidr-block 10.0.2.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id vpc-0aa5ae27b59979100 --cidr-block 10.0.1.0/24 --availability-zone us-west-2b

aws ec2 create-subnet --vpc-id vpc-0aa5ae27b59979100 --cidr-block 10.0.3.0/24 --availability-zone us-west-2b


aws ec2 attach-internet-gateway --internet-gateway-id igw-050747492bbdcde1c --vpc-id vpc-0aa5ae27b59979100

aws ec2 create-route-table --vpc-id vpc-0aa5ae27b59979100




# Attach the internet gateway to your VPC
aws ec2 attach-internet-gateway --internet-gateway-id igw-050747492bbdcde1c --vpc-id vpc-0aa5ae27b59979100




# Add a default route (0.0.0.0/0) to the internet gateway
aws ec2 create-route --route-table-id rtb-01d8010411cd9ef0a --destination-cidr-block 0.0.0.0/0 --gateway-id igw-050747492bbdcde1c 


aws ec2 create-route-table --vpc-id vpc-0aa5ae27b59979100


aws ec2 associate-route-table --subnet-id <subnet-id> --route-table-id <route-table-id>



aws ec2 associate-route-table --subnet-id subnet-0af6c1f11a998a1da --route-table-id rtb-01d8010411cd9ef0a


aws ec2 run-instances --image-id ami-023e152801ee4846a --count 1 --instance-type t2.micro --key-name vockey --security-group-ids sg-0dd30a46d33ffc9c2 --subnet-id subnet-0af6c1f11a998a1da


aws ec2 create-security-group --group-name my-security-group --description "My security group" --vpc-id vpc-0aa5ae27b59979100

aws ec2 authorize-security-group-ingress --group-id sg-0dd30a46d33ffc9c2 --protocol tcp --port 22 --cidr 0.0.0.0/0




aws ec2 authorize-security-group-ingress --group-id sg-0dd30a46d33ffc9c2 --protocol tcp --port 80 --cidr 0.0.0.0/0


USER DATA

#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html


aws ec2 run-instances --image-id <ami-id> --count 1 --instance-type t2.micro --key-name <key-pair-name> --security-group-ids <security-group-id> --subnet-id <subnet-id>

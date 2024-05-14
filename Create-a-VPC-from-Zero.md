aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC},{Key=Environment,Value=Production}]'


aws ec2 create-subnet --vpc-id _vpc-id_ --cidr-block 10.0.0.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id _vpc-id_ --cidr-block 10.0.2.0/24 --availability-zone us-west-2a

aws ec2 create-subnet --vpc-id _vpc-id_ --cidr-block 10.0.1.0/24 --availability-zone us-west-2b

aws ec2 create-subnet --vpc-id _vpc-id_ --cidr-block 10.0.3.0/24 --availability-zone us-west-2b


# create IGW (Internet Gateway)  
aws ec2 create-internet-gateway --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=fluffyway}]'


aws ec2 attach-internet-gateway --internet-gateway-id _igw-id_ --vpc-id _vpc-id_

aws ec2 create-route-table --vpc-id _vpc-id_




# Attach the internet gateway to your VPC
aws ec2 attach-internet-gateway --internet-gateway-id _igw-id_ --vpc-id _vpc-id_




# Add a default route (0.0.0.0/0) to the internet gateway
aws ec2 create-route --route-table-id rtb-id --destination-cidr-block 0.0.0.0/0 --gateway-id igw-id 

aws ec2 create-route-table --vpc-id vpc-id


aws ec2 associate-route-table --subnet-id _subnet-id_ --route-table-id _route-table-id_



aws ec2 associate-route-table --subnet-id _subnet-id_ --route-table-id _rtb-id_


aws ec2 run-instances --image-id _ami-id_ --count 1 --instance-type _t2.micro_ --key-name _vockey_ --security-group-ids _sg-id_ --subnet-id _subnet-id_


aws ec2 create-security-group --group-name _sg-name_ --description "My security group" --vpc-id _vpc-id_

aws ec2 authorize-security-group-ingress --group-id _sg-id_ --protocol tcp --port 22 --cidr 0.0.0.0/0




aws ec2 authorize-security-group-ingress --group-id _sg-id_ --protocol tcp --port 80 --cidr 0.0.0.0/0


USER DATA

#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html


aws ec2 run-instances --image-id _ami-id _--count 1 --instance-type t2.micro --key-name <key-pair-name> --security-group-ids <security-group-id> --subnet-id <subnet-id>

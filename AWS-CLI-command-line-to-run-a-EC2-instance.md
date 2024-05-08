aws ec2 run-instances --image-id _"ami-086f060214da77a16"_ --count 1 --instance-type t2.micro --key-name _"vockey"_ --security-group-ids _"sg-07d118bc514693cee"_ --subnet-id _"subnet-0c3616dad0f341f8f"_ --associate-public-ip-address --query 'Instances[0].InstanceId' --output text



aws ec2 run-instances \  
    --image-id _"ami-0a946522147cbcbcc"_ \ # The Amazon Machine Image (AMI) ID to use  
    --count _"1"_ \ # The number of instances to launch (in this case, 1)  
    --instance-type _"t2.micro"_ \ # The instance type (t2.micro is a small, low-cost instance type)  
    --key-name _"deham14"_ \ # The name of the key pair to use for SSH access  
    --security-group-ids _"sg-0148a4943a75a4cc1" _\ # The security group ID to associate with the instance  
    --subnet-id _"subnet-0a12b2288d7b1d61d"_ \ # The subnet ID in which to launch the instance  
    --associate-public-ip-address \ # Automatically associates a public IP address with the instance  
    --query _"'Instances[0].InstanceId'"_ \ # Specifies the output to only return the instance ID  
    --output _"text"_ # Specifies the output format as plain text  
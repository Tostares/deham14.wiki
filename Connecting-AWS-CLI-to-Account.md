$ aws configure

AWS Access Key ID:  aws_access_key_"id=key"  

AWS Secret Access Key: "aws_secret_access_key=secret_key"  

Default region name: "region"  

Default Output format: "json"  

$ cd .aws  

$ nano credentials   

### insert the whole thing:
 
"[default]  
aws_access_key_id=id_key  
aws_secret_access_key=access_key  
aws_session_token=one long token  

$ aws s3 ls  

if nothing shows it works, or if it shows the aws s3 buckets  

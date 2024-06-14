
[Dominics Terrafor Instructions](https://sites.google.com/view/dominicsingaraj/technology/terraform)

# How to Set it up with CLI

 - create terraform account using GitHub Account (SSO)
- create Organization in terraform
- create Workspace than choose CLI

- open terminal
- [install terraform](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)

`<packetmanager> <install-command> terraform`
- login

`terraform login`
- connect to aws Sandbox

`aws configure`

- go back to browser
- create Variables in terraform Workspace (Variable Names in all Caps)
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_SESSION_TOKEN

- go back to terminal
- go to repository you wish to use for the terraform project

`terraform init`

# Commands

```
terraform -version
terraform init 								# make actual repo terraform ready
terraform plan   							# shows plan
terraform plan -out=plan.out  				# saves output in plan.out
terraform validate   						# validates configuration
terraform show -json plan.out > plan.json	# converts plan.out to plan.json (to check in visualizer)
terraform graph   							# shows short overview of the plan`
terraform apply   							# applies changes to AWS via terraform
terraform apply -auto-approve   			# same as before without confirmation-prompt
terraform apply -auto-approve "plan.out"   	# same with plan from plan.out (if it gets too long)
```
[Terraform Plan-Visualizer](https://hieven.github.io/terraform-visual/)

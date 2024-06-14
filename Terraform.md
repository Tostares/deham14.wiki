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

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-GB style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


`terraform -version`
`terraform init   # make actual repo terraform ready
`terraform plan   # shows plan
`terraform plan -out=plan.out   # saves output in plan.out
`terraform validate   # validates configuration
`terraform show -json plan.out > plan.json   # converts plan.out to plan.json (to check in visualizer)
[Visualizer](https://hieven.github.io/terraform-visual/)
`terraform graph   # shows short overview of the plan`
`terraform apply   # applies changes to AWS via terraform
`terraform apply -auto-approve   # same as before without confirmation-prompt
`terraform apply -auto-approve "plan.out"   # same with plan from plan.out (if it gets too long)



</div>

<!--EndFragment-->
</body>

</html>




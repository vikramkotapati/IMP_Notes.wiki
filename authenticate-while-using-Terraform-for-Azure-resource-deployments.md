**Welcome to the IMP_Notes wiki!**

Three ways to authenticate while using Terraform for Azure resource deployments.

A. Using Cloud Shell - Authenticate
=============================================
1. log in to portal.azure.com
2. open a cloud shell
3. select bash
4. terraform version 
5. if the version is not the latest, you can upgrade.
6. https://www.terraform.io/downloads
(curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install terraform)
7. Multi-subscription situation, set the account
8. az account show
9. az account list --query "[?user.name=='test0@outlook.com'].{Name:name, ID:id, Default:isDefault}" --output Table


B. Authenticate Terraform to Azure usign a Service Principal
===============================================
1. az ad sp create-for-rbac --name spterraform --role Contributor
(reset: az ad sp credential reset --name "appid")
2. open $ code ~/.bashrc
3. Edit these variables:
export ARM_SUBSCRIPTION_ID="subid"
export ARM_TENANT_ID="tenentid"
export ARM_CLIENT_ID="clientid"
export ARM_CLIENT_SECRET="clientsecret"
4. . ~/.bashrc
5. Verify variables by running : printenv | grep ^ARM*
6. $(env.ARM_CLIENT_SECRET}


C. Save Azure Credentials within Terraform config file
======================================================
provider "azurerm" {
  features {}

  subscription_id   = "azure_subscription_id"
  tenant_id         = "azure_subscription_tenant_id"
  client_id         = "service_principal_appid"
  client_secret     = "service_principal_password"
}


Terraform init
+++++++++++++++

Once you entered 


intilize the working directory 
intilize the backend
intilize the provider plugins
it will create the .terraform floder working directory 
it will create .terrafrom.lock.hcl file
it will downloads all the dependcies 
it will create terraform.tfstate file 

5 step process to get started with Terraform

az Login
terraform init
terraform plan
terraform apply
terraform destroy


terraform validate 

It will validate syntax error or spelling errors 90 %

terraform fmt -- it will show format issues

terraform apply 

it will create a terraform.tfstate file and terraform.tfstate backup file

terraform state list

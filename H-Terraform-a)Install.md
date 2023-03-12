Terraform is infrastructure  as Code (IaC), meaning, use code to provision various infrastructure pieces such as EC2, mostly on the cloud

### Install terraform ( as ubuntu)

`sudo curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add - `

`sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main" `

`sudo apt-get update && sudo apt-get install terraform`

## Setup cache directory

To save space, you want to set a cache directory

Tf downloads provider plugins for each project, so may save space by setting a cache directory, either on an export basis or in the cli config file

1. If not there, create file   $HOME/.terraformrc
1. create entry `plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"`

## Providers

Terraform is for provisioning VMs. These could be from AWS, GCLoud, Azure providers

To see supported providers, [Terraform Registry](https://registry.terraform.io/browse/providers)

## AWS provider

1. Login to AWS
1. Create a IAM user to be used
1. record the IAM user permissions
1. InstallAWS cli tool

`apt-get update && apt install python3-pip && apt install awscli && pip install boto`

## Set AWS backend credentials

` export AWS_ACCESS_KEY_ID="anaccesskey"`

`export AWS_SECRET_ACCESS_KEY="asecretkey" `

`export AWS_REGION="us-west-1" `

## ALT
You can also do aws configure to configure the credentials and then include them in the provider "aws" {} as

`shared_credentials_files = ["~/.aws/credentials"]`

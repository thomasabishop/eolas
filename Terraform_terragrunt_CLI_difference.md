---
tags:
  - terraform
  - devops
created: 23/07/2026 13:43
updated: 2026-07-23T14:02
---
The Terraform CLI is for standard Terraform operations: provisioning resources in AWS and tracking state management. It is also the mechanism by which you `plan` and `apply` changes. 

Terragrunt is separate from the Terraform project and is a wrapper that is useful when managing Terraform in enterprise environments where there are multi-account and multi-environment setups. 

The main practical benefit I see at ITV is that you can use Terragrunt to define resources that are used by multiple environments without repeating yourself. This is done in `root.hcl`. 


## Frequent commands 

#### `terraform init`

Fetch all the external modules and resources specified in your configuration. Must be done before you attempt to run `plan` or `apply` 

#### `terraform validate` 

Check syntax and functional correctness. (You cannot validate without first running `init`.)


#### `terraform/terragrunt plan`

Compares remote state against local proposed changes and previews what will be changed - additions, deletions, modifications. 

#### `terraform/terragrunt apply`

Execute the changes prepared by `plan`. 

> It follows that a record of the currently deployed infrastructure must exist as state somewhere. Where is this in ITV - what comparison is undertaken. What is the general approach? 


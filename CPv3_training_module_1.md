---
tags:
  - devops
  - itv-dev-ops
created: 13/07/2026 13:38
updated: 2026-07-14T10:51
---
## Creating a service

### Completing the task

Use `./cp-init` to create `Standard Lambda`:

![](img/cp-init-lambda.png)

The Lambda repo is just a dummy Lambda called `lamby`.

Once this is saved, CP Init creates a new directory for this service and pulls in `tf-component-lambda` and configures it for the `dev` and `prd` environments.  

![](img/Screenshot%202026-07-13%20at%2013.58.09.png)

We don't need `prd` so delete this directory. 

We then initialise the Terraform state files with:

```sh
cd cpv3-module-one-task-thomas/dev/dev
aws-vault exec gp-dev-pe
terragrunt plan
```

This pulls in all the resources that `tf-component-lambda` requires. This is all specified in Terraform within the source code of `tf-component-lambda` . For instance, in addition to setting up the Lambda resource, `terragrunt` also provisions: a S3 bucket for the Lambda, Cloudwatch for the Lambda and necessary IAM permissions and roles. 


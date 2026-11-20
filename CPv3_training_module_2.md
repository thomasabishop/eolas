---
tags:
  - devops
  - itv-dev-ops
created: 14/07/2026 10:40
updated: 2026-07-16T10:05
---
## Add a component to an existing service

Key terms in CP:

| term      | meaning                                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------------------- |
| component | A piece of Terraform code that provisions a single functional unit, e.g. `tf-component-lambda`                   |
| wrapper   | A collection of individual components combined to perform composite functions, e.g. `vendor/wrappers/sqs-lambda` |
| service   | One or more components that fulfil a given business use case                                                     |

### Completing the task

Instructed to run `terragrunt plan --all` in the practise repo (`cpv3-training-modules-thomas`). 

This showed that there had been changes in the interim:

![](img/terraform-change-in-state.png)

> Error: Backend configuration changed. A change in the backend configuration has been detected, which may require migrating existing state.

Can Henry explain?

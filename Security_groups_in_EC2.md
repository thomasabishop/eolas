---
tags:
  - AWS
  - EC2
created: 22/05/2026 10:28
updated: 2026-08-06T14:34
---
A security group is basically a [firewall](Firewalls.md) that you set on a given EC2 instance. It is applied at the _instance level_ rather than the overall network (VPC). 

It is similar to using `ufw` in Linux to permit incoming requests. 

> Although it applies at the instance level, a security group and its rules are defined independently of the instance. They are a general playbook which can then be applied to multiple instances.


You first create a security group with:

```sh
aws ec2 create-security-group \
 --group-name my-security-group \
 --description "My security group" \
 --region us-east-1
```

This will create a unique group ID for the security group which you can then use to set rules for incoming and outgoing requests.

You get the group ID with:

```sh
aws ec2 describe-security-groups
```

A typical operation is to allow incoming HTTP requests on port 80 and incoming SSH requests on port 22. Here is how you would do both:

```sh
aws ec2 authorize-security-group-ingress --group-id sg-0d1adf5418d7a9863 --protocol tcp --port 80 --cidr 0.0.0.0/0
```

```
aws ec2 authorize-security-group-ingress --group-id sg-0d1adf5418d7a9863 --protocol tcp --port 22 --cidr 0.0.0.0/0
```

You can link one or more security groups to an instance at the point of creation:

```sh
aws ec2 run-instances \
--image-id xxx \
--instance-type t2.micro \
--security-group-ids sg-aaaa1111 sg-bbbb2222 \
--key-name my-key-pair \ 
```

Or for running instances:

```sh
aws ec2 modify-instance-attribute \
--instance-id xxx
--groups sg-aaaa1111 sg-bbbb2222
```
For more examples see daily [2026-05-20](daily/2026-05-20.md).


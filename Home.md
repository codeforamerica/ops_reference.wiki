Ops Working Group
=================

Clientcomm: https://github.com/codeforamerica/clientcomm-rails/tree/develop/deploy/terraform
Autoclearance: https://github.com/codeforamerica/autoclearance/tree/master/terraform
Intake playbook: https://github.com/codeforamerica/intake-playbooks
Example of how to use Linux roles: https://github.com/codeforamerica/cfa-data-playbooks

### Learnings from Session 1

* Timebox architectural discussions to 5 min and then facilitator steps in to make decision
* Discuss a system for handing off driving

### Talk about pros and cons of Ansible and Terraform

* Terraform won’t be anything more than api calls to the providers
* Anything we have to start shelling out we’ll start using ansible

Why terraform
- it's like cloudformation but works across providers
- Amazon provides a 1st party Terraform provider for AWS
- You describe the resources that you want terraform will manage transitions (creating and deleting resources) for you

### AWS 

* Start with a fresh root account for “production”.
* Start with separate root account for “dev” or “staging"

1. AWS: Create a key that has power to create and administer all of the AWS resources. This will power the backend
2. AWS: Create a bucket to hold access logs
3. AWS: Create an S3 bucket to hold the Terraform state file (this is the “backend”). Enable Versioning and encryption and access logs.
4. TF: add the backend-config file with secrets for backend 
5. TF: add varfile with secrets for AWS account
6. TF: Add resource directives for EBS application and environment.
7. TF: run `terraform apply`
8. Now we need to install code on Elastic Beanstalk
9. Added profile, IAM Role to instance, so that we could have enhanced status monitoring


### Terraform

1. Choose a backend. This stores the state for the account/environment
2. Terraform plan -var-file=./varfile -var-filez=./secrets
3. Add Elastic Beanstalk configuration
  - We can’t use a t2.micro instance because it runs out of memory when bundling


### ElasticBeanstalk

Run `eb init —profile ops-playground —region=us-east-1`
Run `eb deploy` from root


### Getting started on a new laptop:

1. Get an IAM set of access tokens from AWS 
2. Create a secrets file with tokens
3. Create a “development” file with tokens
4. brew bundle
5. `aws configure` to add AWS tokens and region
6. 

### Parking lot:
* Make sure that there is a backend for each environment/account
* EBS implicitly updates your solution stack when you reboot the system
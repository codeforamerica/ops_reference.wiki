Terraform documentation can walk you through these: https://www.terraform.io/intro/getting-started/build.html

## Key concepts

- Terraform as **configuration** describes the resources and infrastructure that runs your code. For example, within AWS, it would describe security groups, EC2 instances, etc.
- The **`terraform` CLI** is a command-line application creates a **plan** for modifying infrastructure to match the configuration that can you can then **apply** to make those changes.
- The **backend** is where you configure terraform to store a cache of your infrastructure's stage. We recommend using an S3 bucket, which you will need to set up (create bucket, create access tokens) outside of Terraform, and Terraform configuration is slightly different depending on whether the configuration is for the backend or for infrastructure. 
- A Terraform **provider** allows one to write configuration for a specific infrastructure platform (e.g. AWS, Azure, Google Cloud Engine). Provider packages are usually 1st party, ie Amazon maintains its own terraform provider packaage.
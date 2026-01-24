AWS CloudFormation Infrastructure Templates

A modular Infrastructure-as-Code (IaC) setup using AWS CloudFormation.
This repository contains reusable templates for provisioning VPC, EC2, Security Groups, and S3 Buckets with parameterization for multiple environments.

📁 Repository Structure

/CreateBucket.yaml               

/ec2-template.yaml                

/securitygroup-template.yaml     

/Vpc-template.yml                 


🚀 Features

Parameterized and reusable CloudFormation templates

Modular stacks (network, compute, storage separated)

Easy deployment through CLI or AWS Console

Production-friendly structure

Follows AWS best practices

🏗️ Templates Overview
1. VPC Template (Vpc-template.yml)

Creates:

VPC

Public Subnet

Route Table + Routes

Internet Gateway

Associations

Deploy:

aws cloudformation create-stack \
  --stack-name VPC-Stack \
  --template-body file://Vpc-template.yml \
  --parameters ParameterKey=VpcCIDR,ParameterValue=10.0.0.0/16

2. Security Group (securitygroup-template.yaml)

Configurable security group.

Creates:

SG with SSH and custom ingress rules

Deploy:

aws cloudformation create-stack \
  --stack-name SG-Stack \
  --template-body file://securitygroup-template.yaml \
  --parameters ParameterKey=VpcId,ParameterValue=vpc-xxxx

3. EC2 Template (ec2-template.yaml)

Creates:

EC2 instance

Optional EIP

Networking attachments

Deploy:

aws cloudformation create-stack \
  --stack-name EC2-Stack \
  --template-body file://ec2-template.yaml \
  --parameters ParameterKey=InstanceType,ParameterValue=t2.micro

4. S3 Bucket Template (CreateBucket.yaml)

Creates:

S3 Bucket with versioning (if enabled)

Deploy:

aws cloudformation create-stack \
  --stack-name S3Bucket-Stack \
  --template-body file://CreateBucket.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=my-sample-bucket

🔧 Recommended Deployment Order

VPC

Security Group

EC2

S3 Bucket

This ensures proper networking and dependency management.

📌 Best Practices Followed

Separation of concerns (network, compute, storage)

Parameterized environments (dev/stage/prod)

Minimal hardcoding

Logical naming and tagging



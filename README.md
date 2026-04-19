# AWS ECS Terraform Module

A reusable Terraform module to create AWS ECS 
(Elastic Container Service) infrastructure with 
Fargate launch type.

## Resources Created

- ECS Cluster
- ECS Task Definition
- ECS Service (Fargate)
- Security Group
- IAM Role for Task Execution

## Usage

```hcl
module "ecs" {
  source = "github.com/noman2111ni/terraform-aws-ecs-module"

  project_name     = "my-project"
  vpc_id           = module.vpc.vpc_id
  subnet_ids       = module.vpc.public_subnet_ids
  container_image  = module.ecr.repository_url
  container_port   = 3000
  desired_count    = 1
  aws_region       = "us-east-1"
}
```

## Inputs

| Name | Description | Type | Default |
|------|-------------|------|---------|
| project_name | Project name for tagging | string | required |
| vpc_id | VPC ID | string | required |
| subnet_ids | Subnet IDs for ECS | list | required |
| container_image | Docker image URI | string | required |
| container_port | Container port | number | 3000 |
| container_cpu | CPU units | number | 256 |
| container_memory | Memory in MB | number | 512 |
| desired_count | Number of tasks | number | 1 |
| aws_region | AWS Region | string | us-east-1 |

## Outputs

| Name | Description |
|------|-------------|
| cluster_name | ECS Cluster Name |
| cluster_arn | ECS Cluster ARN |
| service_name | ECS Service Name |
| task_definition_arn | Task Definition ARN |
| security_group_id | Security Group ID |

## Author
Noman Shabeer — DevOps Engineer
# Terraform Infrastructure as Code

## 📌 Overview

Production-ready **Terraform** configurations for infrastructure automation on AWS. This repository contains modules, best practices, and real-world examples for provisioning, managing, and scaling cloud infrastructure using Infrastructure as Code (IaC).

### Problem Solved
- Manual infrastructure provisioning is error-prone
- Infrastructure changes not tracked or documented
- Difficult to replicate environments consistently
- Hard to scale infrastructure quickly
- No version control for infrastructure changes

### Solution
- Automate infrastructure provisioning
- Track all changes in Git
- Replicate environments easily
- Scale infrastructure consistently
- Document infrastructure as code

---

## 🛠️ Tools & Technologies Used

- **Terraform**: Infrastructure as Code (v1.0+)
- **AWS**: Cloud provider (EC2, RDS, S3, VPC, IAM)
- **HCL**: HashiCorp Configuration Language
- **Git**: Version control
- **AWS CLI**: Command line interface

---

## 📂 Project Structure

```
terraform-infrastructure/
├── README.md
├── .gitignore
├── variables.tf                 # Input variables
├── outputs.tf                   # Output values
├── main.tf                      # Main configuration
├── provider.tf                  # AWS provider config
├── terraform.tfvars.example     # Example variables
│
├── modules/
│   ├── vpc/                     # VPC configuration
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ec2/                     # EC2 instances
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── rds/                     # RDS database
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── s3/                      # S3 buckets
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── environments/
│   ├── dev/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   ├── staging/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   └── production/
│       ├── terraform.tfvars
│       └── backend.tf
│
├── examples/
│   ├── basic-vpc.tf
│   ├── complete-infrastructure.tf
│   └── README.md
│
├── scripts/
│   ├── init.sh                  # Initialize Terraform
│   ├── plan.sh                  # Create plan
│   ├── apply.sh                 # Apply changes
│   └── destroy.sh               # Destroy infrastructure
│
└── docs/
    ├── SETUP.md                 # Setup instructions
    ├── BEST-PRACTICES.md        # Terraform best practices
    └── TROUBLESHOOTING.md       # Common issues & fixes
```

---

## 🚀 Getting Started

### Prerequisites
- AWS Account with credentials configured
- Terraform installed (v1.0 or higher)
- AWS CLI configured
- Git for version control

### Installation Steps

```bash
# 1. Clone repository
git clone https://github.com/shrutiraut/terraform-infrastructure.git
cd terraform-infrastructure

# 2. AWS credentials setup
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_REGION="us-east-1"

# 3. Copy example variables
cp terraform.tfvars.example terraform.tfvars

# 4. Edit variables
nano terraform.tfvars

# 5. Initialize Terraform
terraform init

# 6. Validate configuration
terraform validate

# 7. Create plan
terraform plan -out=tfplan

# 8. Apply changes
terraform apply tfplan
```

---

## 📖 How to Use

### Example 1: Deploy VPC with Subnets

**Create file**: `main.tf`
```hcl
module "vpc" {
  source = "./modules/vpc"
  
  vpc_cidr_block = "10.0.0.0/16"
  environment    = "development"
  
  subnets = {
    "public-1a"  = "10.0.1.0/24"
    "public-1b"  = "10.0.2.0/24"
    "private-1a" = "10.0.10.0/24"
    "private-1b" = "10.0.11.0/24"
  }
}
```

**Run**:
```bash
terraform plan    # Review changes
terraform apply   # Deploy infrastructure
```

---

### Example 2: Deploy EC2 Instances

**Configuration**:
```hcl
module "ec2" {
  source = "./modules/ec2"
  
  instance_type       = "t3.medium"
  instance_count      = 3
  ami_id              = "ami-0c55b159cbfafe1f0"  # Amazon Linux 2
  
  vpc_security_group_ids = [aws_security_group.web.id]
  subnet_ids             = module.vpc.private_subnet_ids
  
  tags = {
    Name        = "web-server"
    Environment = "production"
  }
}
```

---

### Example 3: Deploy RDS Database

**Configuration**:
```hcl
module "rds" {
  source = "./modules/rds"
  
  db_instance_identifier = "myapp-db"
  db_name                = "appdb"
  db_username            = "admin"
  db_password            = var.db_password  # Use variables for secrets!
  
  allocated_storage = 20
  storage_type      = "gp2"
  
  multi_az       = true
  backup_retention_period = 30
  
  tags = {
    Name = "production-database"
  }
}
```

---

## 📊 Expected Output

### After `terraform apply`:

```
aws_vpc.main: Creating...
aws_vpc.main: Creation complete after 1s

aws_subnet.public-1a: Creating...
aws_subnet.public-1b: Creating...
aws_subnet.public-1a: Creation complete after 1s
aws_subnet.public-1b: Creation complete after 1s

aws_security_group.web: Creating...
aws_security_group.web: Creation complete after 2s

aws_instance.web[0]: Creating...
aws_instance.web[1]: Creating...
aws_instance.web[2]: Creating...
aws_instance.web[0]: Creation complete after 15s
aws_instance.web[1]: Creation complete after 15s
aws_instance.web[2]: Creation complete after 15s

Apply complete! Resources: 12 added, 0 changed, 0 destroyed.

Outputs:
vpc_id = "vpc-0123456789abcdef0"
ec2_instance_ids = ["i-0123456789abcdef0", "i-0123456789abcdef1", "i-0123456789abcdef2"]
rds_endpoint = "myapp-db.c9akciq32.us-east-1.rds.amazonaws.com"
```

---

## 💡 Real-World Example: Complete Application Stack

```hcl
# Deploy entire application infrastructure

module "vpc" {
  source = "./modules/vpc"
  vpc_cidr_block = "10.0.0.0/16"
}

module "security_groups" {
  source = "./modules/security"
  vpc_id = module.vpc.vpc_id
}

module "ec2_web_servers" {
  source = "./modules/ec2"
  instance_type = "t3.medium"
  instance_count = 3
  security_group_ids = [module.security_groups.web_sg_id]
  subnet_ids = module.vpc.public_subnet_ids
}

module "rds_database" {
  source = "./modules/rds"
  db_name = "appdb"
  subnet_ids = module.vpc.private_subnet_ids
  security_group_ids = [module.security_groups.db_sg_id]
}

module "s3_assets" {
  source = "./modules/s3"
  bucket_name = "myapp-assets-${var.environment}"
  versioning = true
}

# Load Balancer
resource "aws_lb" "main" {
  name = "myapp-alb"
  internal = false
  load_balancer_type = "application"
  subnets = module.vpc.public_subnet_ids
  security_groups = [module.security_groups.alb_sg_id]
}

# Auto Scaling
resource "aws_autoscaling_group" "app" {
  availability_zones = var.availability_zones
  desired_capacity = 3
  max_size = 5
  min_size = 2
  target_group_arns = [aws_lb_target_group.app.arn]
}
```

---

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| "AWS credentials not found" | Run: `aws configure` with valid credentials |
| "Provider error" | Check region in provider.tf and AWS_REGION env var |
| "Resource already exists" | Use `terraform import` or update state manually |
| "Plan shows no changes" | Run `terraform refresh` to sync state |
| "Module not found" | Run `terraform init` to download modules |

---

## 📚 Terraform Best Practices

### DO ✅
- Use variables for reusable values
- Organize code into modules
- Use separate state files per environment
- Lock Terraform versions with `.terraform-version`
- Use remote state (S3 + DynamoDB)
- Tag all resources
- Use workspaces for multiple environments

### DON'T ❌
- Never commit terraform.tfvars with secrets
- Don't modify state files manually
- Don't mix environments in one state file
- Don't hardcode values in configurations
- Don't ignore .gitignore (exclude state files)
- Don't use same credentials for dev/prod

---

## 🔒 Security Best Practices

```hcl
# Use variables for sensitive data
variable "db_password" {
  type = string
  sensitive = true  # Masks in output
}

# Use data sources instead of hardcoding
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners = ["amazon"]
}

# Enable encryption
resource "aws_s3_bucket" "secure" {
  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm = "AES256"
      }
    }
  }
}

# Enable VPC Flow Logs
resource "aws_flow_log" "example" {
  iam_role_arn = aws_iam_role.flow_logs.arn
  log_destination = aws_cloudwatch_log_group.flow_logs.arn
  traffic_type = "ALL"
  vpc_id = aws_vpc.main.id
}
```

---

## 📋 Common Commands

```bash
# Initialize working directory
terraform init

# Validate configuration
terraform validate

# Format code
terraform fmt -recursive

# Create execution plan
terraform plan

# Apply changes
terraform apply

# Destroy resources
terraform destroy

# List resources in state
terraform state list

# Show resource details
terraform state show aws_instance.web

# Taint resource (force recreation)
terraform taint aws_instance.web

# Untaint resource
terraform untaint aws_instance.web
```

---

## 🤝 Contribution Guidelines

1. Create feature branch: `git checkout -b feature/new-module`
2. Validate Terraform: `terraform validate && terraform fmt`
3. Create PR with description
4. Code review before merge
5. Test in dev environment first

---

## 📝 Best Practices Documentation

See [BEST-PRACTICES.md](docs/BEST-PRACTICES.md) for:
- Module design patterns
- State management strategy
- Security considerations
- Performance optimization
- Disaster recovery planning

---

## 📄 License

MIT License - Use freely for personal and commercial projects

---

## 🤝 Support & Contact

Questions about Terraform? Contact:
- 📧 Email: [shrutiraut0706@gmail.com](mailto:shrutiraut0706@gmail.com)
- 🐙 GitHub: [@shrutiraut](https://github.com/shrutiraut)

---

*Created: March 2026 | Last Updated: March 30, 2026*
*Professional DevOps Infrastructure as Code using Terraform*

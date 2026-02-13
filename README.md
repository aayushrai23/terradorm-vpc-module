# Terraform AWS VPC Module

This project provisions a production-style AWS VPC using Terraform modules.

## 📦 Resources Created

- VPC
- 2 Public Subnets
- 2 Private Subnets
- Internet Gateway (IGW)
- NAT Gateway
- Public & Private Route Tables
- Route Table Associations

Public subnets connect to the internet via IGW.  
Private subnets access the internet through NAT Gateway.

---

## 🗂 Project Structure

.
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
└── modules/
└── vpc/
├── main.tf
├── variables.tf
└── outputs.tf


---

## 🚀 Usage

1. Create `terraform.tfvars`:

region = "ap-south-1"
vpc_cidr = "10.0.0.0/16"
public_subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]
private_subnet_cidrs = ["10.0.3.0/24", "10.0.4.0/24"]


2. Run Terraform:

terraform init
terraform plan
terraform apply

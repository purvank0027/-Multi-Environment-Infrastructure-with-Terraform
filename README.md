# -Multi-Environment-Infrastructure-with-Terraform
Complete VPC infrastructure built in Terraform
•⁠  ⁠Three separate environments — dev, staging, production — from same Terraform code
•⁠  ⁠Different instance sizes per environment using variables
•⁠  ⁠Remote state stored in S3 with DynamoDB locking
•⁠  ⁠Terraform workspaces managing environment separation
•⁠  ⁠GitHub Actions pipeline running terraform plan on pull request
•⁠  ⁠Terraform apply automatically on merge to main branch
•⁠  ⁠Cost estimation using Infracost in pipeline

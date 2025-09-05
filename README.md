Terraform AWS Project
This project uses Terraform to provision a single EC2 instance on AWS, along with the necessary networking components (VPC, Subnet, and Security Group). The configuration is designed to be self-contained and avoids reliance on a pre-existing default VPC, making it highly portable.

Prerequisites
Terraform CLI: Ensure you have Terraform installed and configured.

AWS CLI: Ensure you have the AWS CLI installed and configured with the necessary credentials. The Terraform provider will use the credentials from your local configuration (~/.aws/credentials) and the us-west-2 region.

File Structure
main.tf: The core configuration file that defines all AWS resources.

Deployment
To deploy the infrastructure, navigate to the project directory and run the following commands in sequence:

Initialize Terraform: This command downloads the AWS provider and initializes the working directory.

terraform init

Review the Plan: This command creates an execution plan, showing you exactly what Terraform will create, modify, or destroy. Always review this output before proceeding.

terraform plan

Apply the Configuration: This command executes the plan and provisions the resources on AWS. You will be prompted to confirm the action. Type yes and press Enter to continue.

terraform apply

Post-Deployment
After a successful terraform apply, you will have a new EC2 instance running in your specified region. You can use the terraform state commands or the AWS Management Console to inspect the created resources.

Cleanup
To destroy all resources created by this Terraform configuration, run the following command. This action is irreversible.

terraform destroy

Troubleshooting
Common Errors
Error: InvalidVpcID.NotFound
This error occurs when a hardcoded VPC ID in the configuration does not exist in the specified AWS region.

Solution: Ensure all VPC, Subnet, and Security Group references are dynamic, pointing to resources defined within the main.tf file itself. For example, use vpc_id = aws_vpc.app_vpc.id instead of a static ID.

Error: InvalidSubnetID.NotFound
This error indicates a hardcoded subnet ID is not found.

Solution: Similar to the VPC error, ensure your aws_instance resource uses a dynamic reference to the subnet, like subnet_id = aws_subnet.app_subnet.id.

If you encounter any other issues, re-run terraform plan and carefully examine the output for clues on what Terraform is attempting to do.

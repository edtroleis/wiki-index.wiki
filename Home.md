# Terraform Usage Guide

Terraform is an open-source tool for managing infrastructure as
code. This guide demonstrates how to use Terraform
and document its usage in a GitHub Wiki.

## Step 1: Install Terraform

Download and install Terraform from the
[official website](https://www.terraform.io/downloads.html) or use a package manager:

```bash
sudo apt update
sudo apt install -y terraform
```

Verify the installation:

```bash
terraform --version
```

## Step 2: Write a Terraform Configuration

Create a file named `main.tf` to define your infrastructure:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleInstance"
  }
}
```

## Step 3: Initialize Terraform

Run the following command to initialize Terraform in your project directory:

```bash
terraform init
```

## Step 4: Plan and Apply Changes

Preview the changes Terraform will make:

```bash
terraform plan
```

Apply the changes to create the infrastructure:

```bash
terraform apply
```

Confirm the prompt to proceed.

## Step 5: Document Terraform Usage in the Wiki

To document Terraform usage in the GitHub Wiki, follow these steps:

1. Clone the Wiki repository:

   ```bash
   git clone git@github.com:username/repository.wiki.git
   ```

2. Create a new Markdown file in the Wiki repository:

   ```bash
   cd repository.wiki
   nano terraform-usage.md
   ```

3. Add the Terraform configuration and commands to the file:

   ```hcl
   provider "aws" {
     region = "us-east-1"
   }

   resource "aws_instance" "example" {
     ami           = "ami-0c55b159cbfafe1f0"
     instance_type = "t2.micro"

     tags = {
       Name = "ExampleInstance"
     }
   }
   ```

   ## Commands

  ``` bash
   - Initialize Terraform: `terraform init`
   - Plan changes: `terraform plan`
   - Apply changes: `terraform apply`
   ```

## Additional Resources

- [Terraform Documentation](https://www.terraform.io/docs)
- [GitHub Wiki Documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)


## Nested Wikis

- [Node](https://github.com/edtroleis/wiki2/wiki)
- [Python](https://github.com/edtroleis/wiki1/wiki)

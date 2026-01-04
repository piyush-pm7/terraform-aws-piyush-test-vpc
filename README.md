# Terraform Custom VPC Module

This project demonstrates creating and using a custom Terraform module to provision an AWS VPC with public and private subnets.

## Project Structure

```
tf-own-module-VPC/
├── root-main.tf           # Root configuration that uses the VPC module
├── root-outputs.tf        # Root-level outputs
├── terraform.tfstate      # Terraform state file
├── terraform.tfstate.backup
└── module/
    └── vpc/
        ├── main.tf        # VPC module resources
        ├── variables.tf   # Module input variables
        ├── outputs.tf     # Module outputs
        ├── versions.tf    # Terraform and provider version constraints
        └── README.md      # Module documentation
```

## Features

- **Custom VPC Module**: Reusable module for creating VPCs with flexible subnet configurations
- **Dynamic Subnet Creation**: Support for both public and private subnets using `for_each`
- **Conditional Internet Gateway**: Automatically creates IGW only when public subnets exist
- **Route Table Management**: Automatic route table creation and association for public subnets
- **Input Validation**: Built-in CIDR block validation for VPC and subnets
- **Structured Outputs**: Well-formatted outputs with subnet IDs and availability zones

## Module Architecture

### VPC Module (`module/vpc`)

#### Resources Created

1. **VPC** (`aws_vpc.main`)
   - Configurable CIDR block
   - Custom name tag

2. **Subnets** (`aws_subnet.main`)
   - Dynamic creation based on `subnet_config` map
   - Support for multiple availability zones
   - Public/private subnet differentiation

3. **Internet Gateway** (`aws_internet_gateway.main`)
   - Created only if public subnets exist
   - Attached to the VPC

4. **Route Table** (`aws_route_table.main`)
   - Created for public subnets
   - Routes internet traffic (0.0.0.0/0) to IGW

5. **Route Table Associations** (`aws_route_table_association.main`)
   - Automatically associates public subnets with the route table

#### Module Variables

##### `vpc_config`
- **Type**: `object({ cidr_block = string, name = string })`
- **Description**: VPC CIDR block and name
- **Validation**: Validates CIDR format using `can(cidrnetmask())`

##### `subnet_config`
- **Type**: `map(object({ cidr_block = string, availability_zone = string, public = optional(bool, false) }))`
- **Description**: Map of subnet configurations
- **Validation**: Validates all subnet CIDR blocks
- **Optional Parameters**:
  - `public`: Defaults to `false` if not specified

#### Module Outputs

- **`vpc_id`**: The ID of the created VPC
- **`public_subnets`**: Map of public subnet details (subnet_id, az)
- **`private_subnets`**: Map of private subnet details (subnet_id, az)

## Usage Example

The root configuration (`root-main.tf`) demonstrates how to use the module:

```hcl
module "vpc" {
  source = "./module/vpc"
  
  vpc_config = {
    cidr_block = "10.0.0.0/16"
    name       = "my-test-vpc"
  }
  
  subnet_config = {
    public_subnet-1 = {
      cidr_block        = "10.0.0.0/24"
      availability_zone = "ap-southeast-2a"
      public            = true
    }
    
    public_subnet-2 = {
      cidr_block        = "10.0.2.0/24"
      availability_zone = "ap-southeast-2a"
      public            = true
    }
    
    private_subnet = {
      cidr_block        = "10.0.1.0/24"
      availability_zone = "ap-southeast-2b"
      # public defaults to false
    }
  }
}
```

## Prerequisites

- Terraform >= 1.0
- AWS Provider >= 6.0
- AWS credentials configured (via environment variables, AWS CLI, or IAM role)

## Getting Started

1. **Initialize Terraform**
   ```bash
   terraform init
   ```

2. **Review the execution plan**
   ```bash
   terraform plan
   ```

3. **Apply the configuration**
   ```bash
   terraform apply
   ```

4. **View outputs**
   ```bash
   terraform output
   ```

## Module Logic

### Local Variables

The module uses local variables to separate public and private subnets:

```hcl
locals {
  public_subnet = {
    for key, config in var.subnet_config : key => config if config.public
  }
  
  private_subnet = {
    for key, config in var.subnet_config : key => config if !config.public
  }
}
```

### Conditional Resource Creation

The Internet Gateway and Route Table are created conditionally using the ternary operator:

```hcl
count = length(local.public_subnet) > 0 ? 1 : 0
```

This ensures these resources are only created when public subnets are defined.

## Outputs

After applying, the following outputs are available:

- **VPC ID**: The unique identifier for the VPC
- **Public Subnets**: Map containing subnet IDs and availability zones for all public subnets
- **Private Subnets**: Map containing subnet IDs and availability zones for all private subnets

Example output structure:
```hcl
public_subnet = {
  "public_subnet-1" = {
    subnet_id = "subnet-xxxxx"
    az        = "ap-southeast-2a"
  }
}
```

## Configuration Details

- **Region**: ap-southeast-2 (Sydney)
- **VPC CIDR**: 10.0.0.0/16
- **Public Subnets**: 2 subnets in ap-southeast-2a
- **Private Subnets**: 1 subnet in ap-southeast-2b

## Key Terraform Concepts Demonstrated

1. **Module Creation**: Building reusable infrastructure components
2. **Dynamic Blocks**: Using `for_each` for dynamic resource creation
3. **Conditional Resources**: Using `count` with ternary operators
4. **Input Validation**: Validating user inputs with `validation` blocks
5. **Local Values**: Processing and transforming input data
6. **Optional Attributes**: Using `optional()` for default values
7. **Output Formatting**: Structuring outputs for better usability

## Cleanup

To destroy all resources:

```bash
terraform destroy
```

## Notes

- Private subnets do not have internet connectivity by default
- To enable internet access for private subnets, you would need to add a NAT Gateway (not included in this module)
- All subnet CIDR blocks must be within the VPC CIDR range
- Ensure the CIDR blocks don't overlap

## License

This is a learning/demonstration project for Terraform module development.

# Terraform Modular Approach for OCI Compute

## Modular Approach

In a production environment, when the same type of infrastructure needs to be deployed across multiple environments such as **Dev, Test, UAT and Prod**, I use a **modular Terraform approach.**

Instead of maintaining separate resource definitions for every environment, I maintain a **reusable Terraform module** and pass environment-specific values from the respective environment configuration.

This helps maintain **consistency, reduces code duplication and makes infrastructure easier to maintain.**

## Terraform Module Structure

A typical structure can be:

```
Terraform Project
│
├── terraform_compute_template
│   ├── main.tf
│   └── variable.tf
│
├── dev
│   └── main.tf
│
├── test
│   └── main.tf
│
├── uat
│   └── main.tf
│
└── prod
    └── main.tf
``` 

The **template module contains the common Compute configuration**, while each environment provides its own values.


## Why We Use Modules

Suppose the same Compute Instance configuration is required in:

```
•	Dev

•	Test

•	UAT

•	Prod
```

Instead of writing the complete Compute configuration separately for every environment, I maintain one reusable module.

**For example:**

```
module "dev_instance" {
  source = "../terraform_compute_template"

  env_display_name  = "dev_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "test_instance" {
  source = "../terraform_compute_template"

  env_display_name  = "test_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "uat_instance" {
  source = "../terraform_compute_template"

  env_display_name  = "uat_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}

module "prod_instance" {
  source = "../terraform_compute_template"

  env_display_name  = "prod_instance"
  env_memory_in_gbs = "16"
  env_ocpus         = "2"
}
```

The reusable module contains the common infrastructure logic, while the environment configuration provides environment-specific values.

## Reusable Compute Module

The reusable module contains the common configuration required to create the Compute Instance.\

```
terraform_compute_template/
│
├── main.tf
└── variable.tf
```

**main.tf**

Contains the Compute resource configuration.


**variable.tf**

Contains the input variables required by the module.

The environment configuration calls this module and provides the required values.

## Provisioning the Compute Instance

### 1. Configure the Environment

Navigate to the required environment directory and configure the module with the required values.

**For example:**

```
cd dev
```

Configure the module source and environment-specific parameters.

### 2. Initialize Terraform

```
terraform init
```

This initializes the Terraform working directory and downloads the required provider and module dependencies.

### 3. Review the Terraform Plan

```
terraform plan
```

I review the plan to confirm that Terraform will create or modify only the expected resources.

### 4. Apply the Configuration

```
terraform apply
```

After reviewing the plan, I apply the configuration to provision the Compute Instance.


###5. Verify the Resource

After successful provisioning, I verify the Compute Instance in OCI and confirm the expected:

```
•	Display Name

•	Shape

•	OCPUs

•	Memory

•	Compartment
```


## Terraform State

To verify which resources are currently managed by the Terraform state:

```
terraform state list
```

This is useful during troubleshooting because it helps confirm whether a particular resource is managed by the current Terraform configuration.


## Real-Time Troubleshooting

### 1. Module Not Found

**Problem**

Terraform returns an error indicating that the module cannot be found.

**What I Check**

I verify:

```
•	Module source path

•	Module directory exists

•	Required Terraform files exist

•	Current working directory
```

**For example:**

```
source = "../terraform_compute_template"
```

**Resolution**

I correct the module path or directory structure and run:

```
terraform init

again.
```

**Interview Explanation**

“If Terraform cannot find a module, I first verify the module source path and directory structure. I also make sure I am running Terraform from the correct environment directory. After correcting the path, I reinitialize Terraform.”


### 2. Required Module Variable Is Missing

**Problem**

Terraform reports that a required input variable has not been provided.

**What I Check**

I compare the variables defined in the reusable module with the values passed from the environment configuration.

For example, if the module expects:

```
variable "env_ocpus" {}

the environment configuration should provide:

env_ocpus = "1"
```

**Resolution**

I provide the missing variable and run:

```
terraform plan

again.
```

**Interview Explanation**

“If a module variable is missing, I compare the variables defined in the reusable module with the values passed from the environment. I provide the missing input and run the plan again.”


### 3. Incorrect Values Passed to the Module

**Problem**

The Terraform plan shows an unexpected Compute configuration, such as incorrect OCPUs, memory or display name.

**What I Check**

I verify the values passed from the environment configuration:

```
env_memory_in_gbs = "16"

env_ocpus         = "2"
```

**Resolution**

I correct the environment-specific values and run:

```
terraform plan

again.
```

**Interview Explanation**

“If the plan shows an unexpected configuration, I check the values passed from the environment to the reusable module. The module may be correct, but incorrect input values can result in an incorrect deployment.”


### 4. Dev Works but Test or UAT Fails

**Problem**

The same reusable module works in one environment but fails in another environment.

**What I Check**

I compare the environment-specific configuration:

```
•	Module source

•	Compartment

•	IAM permissions

•	OCPUs

•	Memory

•	Network configuration

•	Environment-specific variables
```

**Resolution**


I correct the environment-specific configuration rather than immediately modifying the common module.

**Interview Explanation**

“If the same module works in Dev but fails in Test or UAT, I first compare the environment-specific inputs and permissions. Since the common 
module is already working in another environment, I first investigate the environment-specific configuration.”


### 5. Terraform Wants to Recreate an Existing Instance

**Problem**

terraform plan shows that an existing Compute Instance will be destroyed and recreated.

**What I Check**

I review:

```
•	Which attribute has changed

•	Terraform configuration

•	Terraform state

•	Actual OCI resource configuration
```

I determine whether the replacement is expected.

**Resolution**

I do not run terraform apply until I understand why Terraform is proposing the replacement.

**Interview Explanation**

“If Terraform unexpectedly wants to recreate an existing resource, I first inspect the plan and identify which attribute is causing the replacement. I compare the configuration, state and actual resource before approving the change.”


### 6. Resource Exists in OCI but Terraform Does Not Manage It

**Problem**

A Compute Instance exists in OCI but does not appear in the current Terraform state.

**What I Check**

```
terraform state list
```

I determine whether the resource was:

```
•	Created manually

•	Created by another Terraform configuration

•	Created by another environment

•	Created outside the current Terraform state
```

**Resolution**

I first identify the resource ownership and state before attempting to create or modify it.

**Interview Explanation**

“If the resource exists in OCI but is not managed by the current Terraform state, I first identify how it was created and which Terraform configuration owns it. I don't simply recreate the resource.”


### 7. Unexpected Resources in Terraform State

**Problem**

terraform state list shows resources that are not expected in the current environment.

**What I Check**

I verify:

```
•	Current working directory

•	Environment configuration

•	State configuration

•	Module references
```

**Resolution**

I identify why those resources are associated with the current state before making any state changes.

**Interview Explanation**

“If unexpected resources appear in the Terraform state, I first verify that I am working with the correct environment and state. I avoid modifying the state until I understand the reason.”


### 8. terraform plan Shows Unexpected Changes

**Problem**

Terraform plan shows modifications that were not expected.

**What I Check**

I review:

```
•	Resource being changed

•	Attribute being changed

•	Whether replacement is required

•	Terraform configuration

•	Current Terraform state

•	Actual OCI resource configuration
```

**Resolution**

I identify the reason for the difference before running apply.

**Interview Explanation**

“If Terraform plan shows an unexpected change, I don't approve it immediately. I review the affected resource and attribute and compare the configuration, state and actual infrastructure before proceeding.”


### 9. Apply Fails After Successful Plan

**Problem**

terraform plan succeeds but terraform apply fails while creating the Compute Instance.

**What I Check**


I check the OCI error and verify:

```
•	IAM permissions

•	Compartment access

•	Availability Domain

•	Shape availability

•	Image configuration

•	Subnet configuration

•	Required network resources
```

**Resolution**

I fix the specific OCI configuration or permission issue and then review the plan again before applying.

**Interview Explanation**

“A successful plan does not guarantee that the resource will be successfully created. If apply fails, I check the actual OCI provisioning error and verify permissions, compartment, shape, image and network configuration.”


### 10. Change in Common Module Affects Multiple Environments

**Problem**

A change made to the reusable module causes changes to appear in multiple environment plans.

**What I Check**

I verify whether the module change was intentional and review the plan for each affected environment.

**Resolution**

I validate the impact in lower environments first and review the production plan carefully before applying the change.

**Interview Explanation**

“Because multiple environments consume the same reusable module, a common module change can affect multiple environments. Therefore, I review each environment's plan before applying the change, especially for production.”


## Safe Deployment Flow

```
Environment Configuration
          ↓
Reusable Module
          ↓
terraform init
          ↓
terraform plan
          ↓
Review Changes
          ↓
terraform apply
          ↓
Verify OCI Resource
          ↓
terraform state list
```

**For multiple environments:**

```
              Reusable Module
             /       |       \
           Dev      UAT      Prod
            ↓        ↓        ↓
          Plan     Plan     Plan
            ↓        ↓        ↓
         Review   Review   Review
            ↓        ↓        ↓
          Apply    Apply    Apply
```


## Modular vs Non-Modular Approach


**Area** | **Non-Modular** | **Modular**
-- | -- | --
Code Reuse | Low | High
Code Duplication | High | Minimal
Maintenance | Difficult | Easier
Scalability | Limited | Better
Multiple Environments | Separate resource code | Reusable module + environment inputs



## Interview Questions

**Why do you use Terraform modules?**

“We use modules to create reusable infrastructure components. Instead of maintaining the same Compute configuration separately for Dev, Test, UAT and Prod, we maintain a common module and pass environment-specific values. This reduces duplication and keeps the infrastructure configuration consistent.”

**What is the difference between a module and an environment configuration?**

“The module contains the reusable infrastructure logic, while the environment configuration provides the values required for that particular environment.”

**If Dev is working but Prod is failing, what will you check?**

“I first compare the environment-specific inputs, compartment, IAM permissions, network configuration and resource requirements. Since the same module works in Dev, I would first investigate the Prod-specific configuration rather than changing the common module.”

**What happens if you change the reusable module?**

“The change can affect every environment using that module. Therefore, I review the Terraform plan for each affected environment before applying the change.”

**How do you verify whether Terraform manages a resource?**

“I use terraform state list and check whether the resource is present in the current Terraform state.”

**Why is modular Terraform better for multiple environments?**

“It avoids duplicating the same infrastructure code. We maintain the common configuration in one reusable module and provide environment-specific inputs. This improves consistency, maintainability and scalability.”


## Interview Scenario

### Interviewer: You have the same Compute Instance requirement for Dev, Test, UAT and Prod. How would you design it in Terraform?

“I would create a reusable Compute module containing the common resource configuration. Then I would have separate environment configurations for 
Dev, Test, UAT and Prod. Each environment would call the same module but provide its own values such as display name, OCPUs, memory, compartment and other environment-specific parameters. This avoids code duplication and keeps the infrastructure consistent across environments.”

### Interviewer: You changed the Compute module and suddenly Prod also shows changes in Terraform plan. Why?

“Because Prod is consuming the same reusable module. A change in the common module can affect every environment using that module. I would review the Prod plan carefully to understand the impact and validate the change before applying it.”

### Interviewer: Terraform says the module cannot be found. What will you do?

“I will first check the module source path and directory structure. Then I will verify that I am running Terraform from the correct environment directory. After correcting the module path, I will run terraform init again and then validate with terraform plan.”

## Interview-Ready Explanation

“In our environment, when we have similar infrastructure requirements across Dev, Test, UAT and Prod, we use a modular Terraform approach. We maintain the common Compute configuration in a reusable module and keep environment-specific configurations separately. Each environment calls the same module and passes values such as display name, OCPUs, memory and other required parameters.

Before deployment, I run terraform init and then terraform plan to review the expected changes. Once the plan is validated, I run terraform apply and verify the resource in OCI. I also use terraform state list to verify which resources are managed by the current Terraform state.

From a troubleshooting perspective, if one environment fails while another works, I first compare the environment-specific inputs, permissions and resource configuration instead of immediately changing the common module. If a module change affects multiple environments, I review each environment's plan before applying the change, especially for production.”


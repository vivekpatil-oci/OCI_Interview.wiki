# Advanced Modular Approach to Create OCI Compute Instances

## Overview
In a production environment, when multiple Compute Instances need to be created with similar infrastructure configuration, I use an **Advanced Modular Terraform approach.**

The common Compute configuration is maintained in a **reusable Terraform module**, while the environment-specific configuration provides the instance values. Using for_each allows multiple Compute Instances to be created from the same module without duplicating the module block.

## Terraform Structure

```
instance_codes/
│
├── terraform_compute_template/
│   ├── main.tf
│   └── variable.tf
│
└── dev/
    ├── provider.tf
    ├── instance.tf
    ├── variables.tf
    └── terraform.tfvars
```

The **terraform_compute_template** contains the reusable Compute configuration.

The **dev** folder acts as the root module and contains the provider configuration and environment-specific inputs.


## Phase 1 – Create the Reusable Compute Module

### 1. Create the Template Folder

Create: **terraform_compute_template**

Inside the folder, create:

```
main.tf

variable.tf
```

The module contains the common configuration required to provision an OCI Compute Instance.


### 2. Configure the Compute Module Variables

In variable.tf, define the input variables required by the Compute configuration.

The variables are used by main.tf so that the same module can be reused with different values.

### 3. Configure the Compute Resource

In main.tf, define the:

```
oci_core_instance resource.
```

Reference the variables using:

```
var.<variable_name>
```

This allows the Compute configuration to dynamically use the values supplied by the environment configuration.


## Phase 2 – Configure the Dev Environment

### 1. Create the Dev Folder

Create: **dev**

This folder contains the root configuration for the Dev environment.



### 2. Configure the OCI Provider

Create: **provider.tf** inside the dev folder.

Configure the OCI provider with the required authentication details:

```
•	Tenancy OCID

•	User OCID

•	Fingerprint

•	Private Key Path

•	Region
```

The provider configuration should remain in the root module when using the Advanced Modular Approach.


### 3. Create instance.tf

Create: **instance.tf** inside the dev folder.

Reference the reusable Compute module using a module block.

**Example:**

```
module dev_instance {
  source            = /home/patilvivek/instance_codes/terraform_compute_template
  for_each          = var.inst_var

  env_display_name  = each.value.dev_display_name
  env_memory_in_gbs = each.value.dev_memory_in_gbs
  env_ocpus         = each.value.dev_ocpus
}
```


**Important Configuration**

**for_each** reads the instance configuration from inst_var and creates one Compute Instance for each entry.

```
for_each = var.inst_var
```

The values are accessed using:

```
each.value.<attribute>
```

### 4. Configure terraform.tfvars

Create: **terraform.tfvars**

This file contains the environment-specific values instead of hardcoding them inside the Terraform resource configuration.

**Example:**

```
inst_var = {
  instance1 = {
    dev_display_name  = dev_instance
    dev_memory_in_gbs = 12
    dev_ocpus         = 1
  }

  instance2 = {
    dev_display_name  = dev2_instance
    dev_memory_in_gbs = 24
    dev_ocpus         = 2
  }
}
```

This allows multiple instances to be defined through a single variable.

### 5. Define the Variable Structure

Create: **variables.tf**

Define inst_var as a map of objects:

```
variable inst_var {
  type = map(object({
    dev_display_name  = string
    dev_memory_in_gbs = string
    dev_ocpus         = string
  }))
}
```

This ensures that every instance entry follows the expected structure.

### 6. Remove provider.tf from the Reusable Module

Before using for_each, remove:

```
provider.tf
```

**from:**

```
terraform_compute_template
```

The OCI provider configuration should exist only in the **root module**, which in this case is the dev folder.

This is important because a module containing its own provider configuration becomes a **legacy module**, which prevents meta-arguments such as:

```
for_each

count

depends_on
```

from being used with that module.

## Provision the Compute Instances

### 7. Initialize Terraform

Open the terminal from the dev directory:

```
terraform init
```

This initializes the Terraform working directory and downloads the required provider plugins.


### 8. Review the Execution Plan

Run:

```
terraform plan
```

Review the plan carefully.

Because **for_each** is being used, Terraform should show a separate Compute Instance for each entry defined in **inst_var.**

**For example:**

```
instance1

instance2
```

### 9. Provision the Compute Instances

Run:

```
terraform apply
```

Review the proposed changes and confirm:

```
yes
```

Terraform provisions the Compute Instances using the reusable module.

## Verify the Compute Instances

After the apply operation completes successfully:

**OCI Console → Compute → Instances**

Verify:

```
•	Display Name

•	Shape

•	OCPUs

•	Memory

•	Compartment

•	Number of instances created
```

The number of Compute Instances should correspond to the number of entries defined in **inst_var.**


## Real-Time Troubleshooting

### 1. Error: Module Contains an Embedded Provider Configuration

**Problem**

Terraform reports that the module is incompatible with for_each, count, or depends_on.

**What I Check**

I check whether the reusable module contains:

```
provider.tf
```

with an OCI provider block.

**Resolution**

I remove the provider configuration from:

```
terraform_compute_template
```

and keep the provider configuration only in the root dev module.

Then I run:

```
terraform init

again.
```

**Interview Explanation**

If a module cannot be used with for_each, I first check whether it contains its own provider configuration. If it does, I remove the provider block from the child module and keep the provider configuration in the root module. This converts it into a reusable module that supports Terraform meta-arguments.


### 2. terraform init Fails After Changing the Module

**Problem**

Terraform fails during initialization after modifying the module structure.

**What I Check**

I verify:

```
•	Module source path

•	Module directory

•	Provider configuration

•	Current working directory

•	Terraform initialization state
```


**Resolution**

After correcting the configuration, I run:

```
terraform init
```

again and verify that the module and provider initialize successfully.

**Interview Explanation**

After changing the module structure, I verify the module source and provider configuration first. Once the configuration is correct, I reinitialize Terraform before running the plan.


### 3. for_each Creates an Unexpected Number of Instances

**Problem**

Terraform plans to create more or fewer instances than expected.


**What I Check**

I check:

```
inst_var

inside terraform.tfvars.
```

I verify:

```
•	Number of map entries

•	Instance keys

•	Attribute values

•	Variable structure
```

**For example:**

```
inst_var = {
  instance1 = { ... }
  instance2 = { ... }
}
```

represents two module instances.

**Resolution**

I correct the inst_var configuration and run:

```
terraform plan

again.
```

**Interview Explanation**

When using for_each, the number of module instances depends on the entries in the map. If the count is unexpected, I first check the input map and verify that each entry represents the intended instance.


### 4. Required Variable or Attribute Is Missing

**Problem**

Terraform reports that a required variable or object attribute is missing.

**What I Check**

I compare:

```
variables.tf
      ↓
terraform.tfvars
      ↓
instance.tf
      ↓
terraform_compute_template
```

I verify that the attribute names match exactly.

**For example:**

```
dev_display_name

dev_memory_in_gbs

dev_ocpus
```

**Resolution**


I add or correct the missing attribute and run:

```
terraform plan

again.
```

**Interview Explanation**

For a variable-related error, I trace the value from the variable declaration to terraform.tfvars, then to the module block and finally to the 
reusable module. This helps identify where the value is missing or incorrectly referenced.


### 5. Incorrect each.value Reference

**Problem**

Terraform reports an error related to:

```
each.value
```

**What I Check**

I verify that:

```
for_each = var.inst_var
```

is defined and that the attributes being referenced actually exist inside each object.

**Example:**

```
env_display_name = each.value.dev_display_name
```

**Resolution**

I correct the attribute reference to match the object structure in terraform.tfvars.

**Interview Explanation**


When using for_each, I verify that the object structure in the variable matches the attributes referenced through each.value. A mismatch between the variable structure and the module block can cause the plan to fail.


### 6. Terraform Creates an Unexpected Instance Configuration

**Problem**

The Compute Instance is created with unexpected OCPUs, memory or display name.

**What I Check**

I trace the value flow:

```
terraform.tfvars
      ↓
variables.tf
      ↓
each.value
      ↓
module input
      ↓
var.<variable_name>
      ↓
oci_core_instance
```

**Resolution**

I identify where the incorrect value was introduced and correct the corresponding configuration.

**Interview Explanation**

In a modular configuration, I trace the value from terraform.tfvars through the variable declaration and module input until it reaches the Compute 
resource. This helps identify whether the issue is in the environment values or the module configuration.


### 7. One Instance Fails While Others Are Created

**Problem**

When multiple instances are created using for_each, one instance fails while other instances are created successfully.

**What I Check**

I identify the specific instance key shown in the Terraform error and check its input values.

**For example:**

```
instance1

instance2
```

I compare the failing instance's:

```
•	Display name

•	OCPUs

•	Memory

•	Other configured values
```

**Resolution**

I correct the configuration for the affected instance and review the Terraform plan again.

**Interview Explanation**

With for_each, each configuration entry is represented separately. If one instance fails, I identify the specific instance key and check its input 
values instead of assuming that the entire module is incorrect.


### 8. Compute Creation Fails During terraform apply

**Problem**

terraform plan succeeds but Compute Instance creation fails during apply.

**What I Check**

I check the OCI error and verify the resource-specific configuration and required OCI permissions.

I also verify the instance's environment-specific configuration.

**Resolution**

I correct the actual OCI or configuration issue, run:

```
terraform plan
```

again, and then proceed with apply.

**Interview Explanation**

If the plan succeeds but apply fails, I check the actual OCI provisioning error. I identify the specific instance that failed, verify its configuration and permissions, correct the root cause and then validate the plan again.


### 9. Terraform Wants to Recreate an Existing Instance

**Problem**

Terraform plans to destroy and recreate an existing Compute Instance.

**What I Check**

I review:

```
•	Instance key used by for_each

•	Terraform configuration

•	Changed attributes

•	Terraform state

•	Current OCI resource
```

With **for_each**, changing a key can cause Terraform to treat the resource as a different instance.

**Resolution**

I do not immediately apply the change. I first understand why Terraform is proposing the replacement.

**Interview Explanation**



When using for_each, I pay particular attention to the instance keys because they identify the individual module instances. If a key changes, Terraform can interpret it as a different resource. I review the plan before making any change.



### 10. Module Source Path Is Incorrect

**Problem**

Terraform cannot load the reusable Compute module.

**What I Check**

I verify:

```
source = /home/<path of template>
```

I confirm:

```
•	The folder exists

•	The path is correct

•	main.tf exists

•	variable.tf exists

```

**Resolution**

I correct the module source path and run:

```
terraform init
```

again.

**Interview Explanation**

If Terraform cannot load the module, I first verify the module source path and the module directory structure. After correcting it, I reinitialize 
Terraform.

## Safe Deployment Flow

```
Reusable Compute Module
          ↓
Root / Dev Configuration
          ↓
terraform.tfvars
          ↓
for_each
          ↓
terraform init
          ↓
terraform plan
          ↓
Review Each Instance
          ↓
terraform apply
          ↓
Verify OCI Instances
```


## Why This Advanced Modular Approach Is Useful

**Reusability**

The same Compute module can be reused for multiple instances and environments.

**Reduced Duplication**

I do not need to create a separate module block with duplicated resource configuration for every Compute Instance.

**Environment Separation**

Environment-specific values remain outside the reusable module.

**Multiple Instance Creation**

**for_each** allows multiple Compute Instances to be created from a single module block.

**Easier Maintenance**

Common Compute configuration can be maintained centrally in the reusable module.


## Interview Questions

**Why are you using for_each with the module?**


We use for_each when we need to create multiple similar Compute Instances from the same reusable module. Each entry in the input map represents 
one instance and provides its environment-specific values.

**What is the role of terraform.tfvars here?**

It stores environment-specific input values separately from the Terraform configuration. This allows us to change instance-specific values without modifying the reusable module.

**Why did you remove provider.tf from the module?**

Because we are using the module with for_each. A child module containing its own provider configuration becomes a legacy module and cannot be used with meta-arguments such as for_each, count and depends_on. So the provider configuration is kept in the root module.

**How does for_each create multiple instances?**

for_each iterates over the inst_var map. Each map entry becomes one module instance, and each.value provides the configuration values for that particular instance.

**Where are the common Compute configurations maintained?**

They are maintained in the reusable terraform_compute_template module. The environment-specific values are provided from the root configuration.

**If one instance fails but others are created, how will you troubleshoot?**

I identify the specific instance key from the Terraform error and check its input values and OCI resource configuration. I then correct the issue and review the plan again.

## Interview Scenario

### Interviewer: You need to create 10 Compute Instances with different OCPU and memory configurations. How would you design it?

I would create one reusable Compute module and use for_each in the root module. I would define the 10 instance configurations in a map variable, preferably through terraform.tfvars. Each map entry would contain the instance-specific values such as display name, OCPUs and memory. Terraform would then create one module instance for each map entry.

### Interviewer: Why not create 10 separate module blocks?

That would introduce unnecessary duplication. With for_each, I can use one module block and provide the instance-specific values through a structured map. This makes the configuration easier to maintain and scale.

### Interviewer: Your module works normally, but it fails when you add for_each. What will you check?

I would check whether the reusable module contains an embedded provider configuration. If it does, I would move the provider configuration to the root module, remove it from the child module, reinitialize Terraform and run the plan again.

### Interviewer: How do you make sure a change does not unexpectedly affect existing instances?

I review the Terraform plan carefully, especially the resource addresses generated by for_each. I verify whether Terraform is creating, updating or replacing individual instances before approving the apply.

## Interview-Ready Explanation


In our environment, when we need to provision multiple Compute Instances with different configurations, I use an Advanced Modular Terraform approach. I maintain the common Compute configuration in a reusable module and keep the environment-specific values in the root configuration.

I use for_each with a map variable so that each map entry represents one Compute Instance. The instance-specific values such as display name, OCPUs and memory are stored in terraform.tfvars, and the module receives those values through each.value.

Because we are using for_each, the provider configuration is kept in the root module and removed from the reusable module. Otherwise Terraform treats the child module as a legacy module and does not allow meta-arguments such as for_each.

Before provisioning, I run terraform init, review the output of terraform plan, and then run terraform apply. If there is a failure, I identify the specific module instance or configuration responsible, check the input values and OCI error, correct the root cause and review the plan again before applying.


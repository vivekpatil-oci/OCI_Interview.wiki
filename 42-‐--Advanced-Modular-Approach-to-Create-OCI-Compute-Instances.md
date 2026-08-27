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


## Interview questions & Scenario

### Q1. What is the Advanced Modular Approach in Terraform?

**Answer:**

In a production environment, when multiple Compute Instances need to be created with similar infrastructure configuration, I use an **Advanced 
Modular Terraform approach**.

The common Compute configuration is maintained in a **reusable Terraform module**, while the environment-specific configuration provides the 
instance-specific values.

I use **for_each** to create multiple Compute Instances from the same module without duplicating the module block.

### Q2. What is the Terraform structure for the Advanced Modular Approach?

**Answer:**

A typical structure is:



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

The **dev folder** acts as the root module and contains the provider configuration and environment-specific inputs.



### Q3. What is the role of the reusable Compute module?

**Answer:**

The reusable module contains the **common configuration required to provision an OCI Compute Instance**.

It contains:

**main.tf → Compute resource configuration**

**variable.tf → Module input variables**

The module receives different values from the environment configuration, allowing it to be reused for multiple Compute Instances.



### Q4. Why do you use for_each with the Compute module?

**Answer:**

I use for_each when I need to create **multiple similar Compute Instances from the same reusable module**.

The instance configurations are stored in a map, and each map entry represents one Compute Instance.

For example:

```
for_each = var.inst_var
```

Terraform creates one module instance for each entry in inst_var.



### Q5. How does for_each create multiple Compute Instances?

**Answer:**

for_each iterates over the **inst_var map**.

For example:

```
inst_var
├── instance1
└── instance2
```

Each entry becomes one module instance.

The values are accessed using:

```
each.value.<attribute>
```

So if there are two entries in the map, Terraform plans two module instances and therefore two Compute Instances.



### Q6. What is the role of terraform.tfvars in this approach?

**Answer:**

terraform.tfvars stores the **environment-specific instance values** instead of hardcoding them inside the resource configuration.

For example, it can contain:

**Instance Name → Memory → OCPUs**

This allows multiple Compute Instances to be defined through a **single structured variable**.



### Q7. What type of variable is used for inst_var?

**Answer:**

inst_var is defined as a **map of objects**.

```
Conceptually:
variable "inst_var" {
  type = map(object({
    dev_display_name  = string
    dev_memory_in_gbs = string
    dev_ocpus         = string
  }))
}
```

This ensures that every instance entry follows the expected structure.

### Q8. Where do you keep the OCI provider configuration?

**Answer:**

In the Advanced Modular Approach, I keep the **OCI provider configuration in the root module**.

In this example, the root module is the **dev folder**.

The provider configuration contains:

**Tenancy OCID → User OCID → Fingerprint → Private Key Path → Region**





### Q9. Why did you remove provider.tf from the reusable module?

**Answer:**

Because I am using the reusable module with Terraform meta-arguments such as:

**for_each → count → depends_on**

A child module that contains its own provider configuration becomes a **legacy module**, and such a module cannot be used with these meta-
arguments.

Therefore, I remove provider.tf from the reusable module and keep the provider configuration only in the **root module**.


### Q10. What is your provisioning workflow for multiple Compute Instances?

**Answer:**

For provisioning multiple Compute Instances using the Advanced Modular Approach, I follow a **structured workflow** where the common Compute 
configuration is maintained in a reusable module and the instance-specific values are provided from the root configuration.

The overall flow is:

**Reusable Compute Module → Root/Dev Configuration → terraform.tfvars → for_each → terraform init → terraform plan → Review Each Instance → 
terraform apply → Verify OCI Instances**

First, I initialize Terraform from the **Dev/root directory**:

```
terraform init
```

This initializes the working directory and downloads the required provider and module dependencies.

Then I run:

```
terraform plan
````

I carefully review the plan. Since I am using **for_each**, I verify that Terraform is showing the **expected number of Compute Instances**, based 
on the entries defined in inst_var.

For example, if inst_var contains:

**instance1 → instance2**

Terraform should plan to create two module instances.

After validating the plan, I run:

```
terraform apply
```

Finally, I verify the created Compute Instances in OCI and confirm that the **number of instances and their configuration** match the expected values.

The key point is that I **review the plan before applying**, especially when for_each is creating multiple instances, to ensure Terraform is going 
to create exactly what I expect. 


### Q11. What do you verify after terraform apply?

**Answer:**

I verify the Compute Instances from:

**OCI Console → Compute → Instances**

I check:

**Display Name → Shape → OCPUs → Memory → Compartment → Number of Instances**

The number of instances created should correspond to the number of entries defined in **inst_var**.


### Q12. What would you check if the module is incompatible with for_each?

**Answer:**

I would first check whether the reusable module contains an embedded **provider.tf** with an OCI provider configuration.

If it does, I would remove the provider configuration from the **reusable child module** and keep the provider configuration only in the **root 
module**.

Then I would run:

```
terraform init

again 
```

and verify the module initialization.

The reason is that a child module containing its own provider configuration is treated as a **legacy module**, which cannot be used with meta-
arguments such as:

**for_each → count → depends_on**

By moving the provider configuration to the root module, the reusable module can be used with these meta-arguments. 


### Q13. terraform init fails after changing the module structure. What would you check?

**Answer:**

If terraform init fails after changing the module structure, I would first verify the **module and provider configuration**, because changes in 
the module structure can affect how Terraform locates and initializes the module.

I would check:

**Module Source Path → Module Directory → Provider Configuration → Current Working Directory → Terraform Initialization State**

First, I would confirm that the **module source path is correct** and that the required module files are present.

Then I would verify that the **provider configuration is in the correct location**, especially after moving the provider configuration from the 
reusable module to the root module.

I would also confirm that I am running Terraform from the **correct root/environment directory**.

After correcting the configuration, I would run:

```
terraform init

again 
```

and verify that both the **module and OCI provider initialize successfully**.

The key point is that after changing the module structure, I would **validate the module path and provider configuration first, then reinitialize 
Terraform before running terraform plan**. 





### Q14. for_each creates an unexpected number of instances. What would you check?

**Answer:**

If for_each creates more or fewer Compute Instances than expected, I would first check the **inst_var configuration inside terraform.tfvars**, 
because the number of for_each instances depends on the entries in that map.

I would verify:

**Number of Map Entries → Instance Keys → Attribute Values → Variable Structure**

For example:

```
inst_var = {
  instance1 = { ... }
  instance2 = { ... }
}
```

This represents **two module instances**, so Terraform should plan to create two Compute Instances.

I would also verify that the **variable structure in variables.tf matches the structure provided in terraform.tfvars**.

If I find an incorrect or extra map entry, I would correct the inst_var configuration and run:

```
terraform plan

again.
```

I would verify the plan before proceeding with terraform apply. 



### Q15. A required variable or attribute is missing. What would you check?

**Answer:**


If Terraform reports that a required variable or object attribute is missing, I would trace the value through the complete configuration to 
identify where the value is missing.

I would verify:

**variables.tf → terraform.tfvars → instance.tf → terraform_compute_template**

First, I would check the variable definition in variables.tf and confirm that the required attribute is provided in terraform.tfvars.

Then I would verify that the same attribute is correctly referenced in the **module block** in instance.tf and finally mapped to the corresponding 
variable inside the reusable Compute module.

For example, I would verify that the attribute names match exactly:

**dev_display_name → dev_memory_in_gbs → dev_ocpus**

If any attribute is missing or incorrectly named, I would correct it and run:

```
terraform plan

again.
```

This value-tracing approach helps me identify **exactly where the variable or attribute is missing or incorrectly referenced**. 


### Q16. What would you check if each.value gives an error?

**Answer:**

I would verify that:

**for_each = var.inst_var**

is correctly defined and that the referenced attributes exist inside each object.

For example:

```
env_display_name = each.value.dev_display_name
```

I would compare the **each.value** reference with the object structure defined in **terraform.tfvars** and **variables.tf.**


### Q17. Terraform creates an instance with unexpected OCPUs, memory, or display name. What would you check?

**Answer:**

If the Compute Instance is created with unexpected **OCPUs, memory, or display name**, I would trace the value through the complete Terraform 
configuration to identify where the incorrect value was introduced.

I would follow:

**terraform.tfvars → variables.tf → each.value → Module Input → var.<variable_name> → oci_core_instance**

First, I would verify the **environment-specific values** defined in terraform.tfvars.

Then I would check whether those values are correctly represented in the variable structure and passed through each.value to the module.

Finally, I would verify that the reusable module is using the correct var.<variable_name> values in the **oci_core_instance resource**.

Once I identify where the incorrect value was introduced, I would correct the corresponding configuration and run:

```
terraform plan

again 
```

to verify that the expected OCPUs, memory, and display name are shown before applying the changes.

This value-tracing approach helps me identify whether the issue is in the **environment input, variable structure, module input, or Compute 
resource configuration**. 



### Q18. One instance fails while other instances are created successfully. How would you troubleshoot it?

**Answer:**

With for_each, each instance has its own instance key.

I would identify the specific key shown in the Terraform error and check its configuration:

**Instance Key → Display Name → OCPUs → Memory → Other Configured Values**

I would correct the affected instance configuration and review the Terraform plan again.

I would not assume that the entire reusable module is incorrect just because one instance failed.



### Q19. Terraform plan succeeds but Compute creation fails during apply. What would you check?

**Answer:**

If terraform plan succeeds but the Compute Instance creation fails during terraform apply, I would focus on the **actual OCI provisioning error**, 
because the configuration has already passed the planning stage.

First, I would identify the **specific instance that failed** and review the error returned by OCI.

Then I would verify:

**Instance Configuration → OCI Permissions → Resource Requirements → Environment-Specific Values**

I would check whether the failed instance has any incorrect configuration or whether the Terraform execution identity has the required 
permissions. I would also verify that the requested **resource requirements** are supported and that the environment-specific values are correct.

After identifying and correcting the root cause, I would run:

```
terraform plan

again 
```

and carefully review the proposed changes.

Only after confirming that the plan is correct would I proceed with:

```
terraform apply
```

The important point is that I would **not blindly rerun apply**. I would first identify the specific OCI provisioning failure, correct the root cause, and validate the plan again. 


### Q20. Terraform wants to recreate an existing Compute Instance. What would you check?



**Answer:**

If Terraform plans to **destroy and recreate an existing Compute Instance**, I would **not immediately apply the change**. First, I would 
understand why Terraform considers the existing resource different from the desired configuration.

I would review:

**Instance Key → Terraform Configuration → Changed Attributes → Terraform State → Current OCI Resource**

With **for_each**, the instance key is important because it identifies an individual module instance. If the key changes, Terraform can interpret 
it as a **different resource**, which can result in the existing instance being replaced.

I would also review the changed attributes and compare the **Terraform configuration, Terraform state, and current OCI resource** to determine 
whether the replacement is expected.

If the replacement is unexpected, I would correct the underlying configuration or key issue and run:

```
terraform plan

again.
```

I would proceed with terraform apply **only after understanding and validating the reason for the replacement**.

The key point is: **never approve an unexpected destroy-and-recreate operation without first understanding why Terraform is proposing it.** 



### Q21. Terraform cannot load the reusable Compute module. What would you check?


**Answer:**


If Terraform cannot load the reusable Compute module, I would first verify the **module source path and module directory structure**.

I would check:

**Module Source Path → Folder Exists → Correct Path → main.tf → variable.tf**

For example:

```
source = "/home/<path of template>"
```

I would confirm that the specified folder exists, the path is correct, and the reusable module contains the required Terraform files such as 
**main.tf and variable.tf**.

If the source path or module directory structure is incorrect, I would correct it and then run:

```
terraform init

again.
```

This helps me identify whether the issue is caused by an **incorrect module source path, missing module directory, or missing Terraform files**. 


### Q22. What is your general troubleshooting flow for Advanced Modular Terraform issues?

**Answer:**

I follow a structured, **layer-by-layer troubleshooting approach**:

**Identify Failure → Read Exact Error → Check Module Source → Check Root Configuration → Check terraform.tfvars → Check for_each → Check Variables 
→ Check each.value → Check Terraform State → Check OCI Configuration → Correct Issue → Run Plan Again → Review → Apply → Verify Resource**

First, I identify **where the failure is occurring** and read the exact Terraform error. Then I check the relevant layer based on the error.

For example, I verify the **module source and root configuration**, then check the values in terraform.tfvars, the for_each map, and whether the 
each.value references match the defined object structure.

If the configuration is correct, I check the **Terraform state and OCI resource configuration** to determine whether the issue is related to the 
existing resource or its current state.

After identifying the root cause, I correct the issue and run:

```
terraform plan

again 
```

I review the plan carefully before proceeding with:

```
terraform apply
```

Finally, I verify the Compute Instance in OCI.

The key point is that I first determine whether the issue is related to the **reusable module, environment-specific configuration, for_each 
structure, Terraform state, or OCI resource configuration**. This allows me to troubleshoot the specific failing module instance without 
unnecessarily changing the common reusable module. 



### Q23. You need to create 10 Compute Instances with different OCPU and memory configurations. How would you design it?

**Answer:**

I would create **one reusable Compute module** and use for_each in the root module.

I would define the 10 instance configurations in a **map variable**, preferably through terraform.tfvars.

Each map entry would contain instance-specific values such as:

**Display Name → OCPUs → Memory**

Terraform would then create **one module instance for each map entry**.



### Q24. Why not create 10 separate module blocks?

**Answer:**

Creating 10 separate module blocks would introduce **unnecessary duplication**.

With for_each, I can use one module block and provide the instance-specific values through a structured map.

This makes the configuration **easier to maintain and scale**.



### Q25. Your module works normally, but it fails when you add for_each. What will you check?

**Answer:**

I would first check whether the reusable module contains an **embedded provider configuration**.

If it does, I would:

**Remove Provider from Child Module → Keep Provider in Root Module → terraform init → terraform plan**

This is required because a child module with its own provider configuration is treated as a **legacy module** and cannot be used with for_each.



### Q26. How do you make sure a change does not unexpectedly affect existing instances?

**Answer:**

I review the Terraform plan carefully, especially the **resource addresses generated by for_each**.

I verify whether Terraform is planning to:

**Create → Update → Replace → Destroy**

any individual instance before approving the apply.

This is particularly important because the for_each key identifies each module instance.



### Q27. Explain the Advanced Modular Approach in a 3interview?

**Answer:**

“In our environment, when we need to provision multiple Compute Instances with different configurations, I use an **Advanced Modular Terraform 
approach**.

I maintain the common Compute configuration in a **reusable module** and keep the environment-specific values in the root configuration.

I use for_each with a map variable so that each map entry represents one Compute Instance. The instance-specific values such as **display name, 
OCPUs, and memory** are stored in terraform.tfvars, and the module receives those values through each.value.

Because we are using for_each, the provider configuration is kept in the **root module** and removed from the reusable module. Otherwise, 
Terraform treats the child module as a legacy module and does not allow meta-arguments such as for_each.

Before provisioning, I run terraform init, review terraform plan, and then run terraform apply.

If there is a failure, I identify the **specific module instance or configuration responsible**, check the input values and OCI error, correct the 
root cause, and review the plan again before applying.”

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

This approach allows multiple Compute Instances to be created from a **single reusable module while keeping environment-specific values outside the common module**.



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


## Interview Question & Scenario

### Q1. What is the Modular Approach in Terraform?

**Answer:**

In a production environment, when the same type of infrastructure needs to be deployed across multiple environments such as **Dev, Test, UAT, and 
Prod**, I use a **modular Terraform approach**.

Instead of maintaining separate resource definitions for every environment, I maintain a **reusable Terraform module** and pass environment-
specific values from the respective environment configuration.

This helps maintain **consistency, reduce code duplication, and make infrastructure easier to maintain**.



### Q2. What is the difference between a Terraform Module and Environment Configuration?

**Answer:**

The **Terraform module** contains the common and reusable infrastructure logic.

The **environment configuration** calls the module and provides environment-specific values such as:

```
Display Name → OCPUs → Memory → Compartment → Other Environment-Specific Parameters
```

So:

```
Reusable Module → Common Infrastructure Logic

Environment Configuration → Environment-Specific Values
```

### Q3. Why do you use Terraform Modules?

**Answer:**

I use modules to create **reusable infrastructure components**.

Instead of maintaining the same Compute configuration separately for **Dev, Test, UAT, and Prod**, I maintain one common module and pass 
environment-specific values.

This helps reduce **code duplication**, maintain **consistency**, and improve **maintainability and scalability**.

### Q4. What would a typical Terraform modular structure look like?

**Answer:**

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

### Q5. How do you call a reusable Compute module from an environment?

**Answer:**

The environment configuration references the reusable module using the source path and passes the required environment-specific values.

For example:

```
module "dev_instance" {
  source = "../terraform_compute_template"

  env_display_name  = "dev_instance"
  env_memory_in_gbs = "12"
  env_ocpus         = "1"
}
```

The same module can then be called from Test, UAT, and Prod with their respective values.


### Q6. What does the reusable Compute module contain?

**Answer:**

The reusable Compute module contains the **common configuration required to create the Compute Instance**.

Typically:

```
terraform_compute_template/
│
├── main.tf
└── variable.tf
```

**main.tf →** Contains the Compute resource configuration.

**variable.tf →** Contains the input variables required by the module.

The environment configuration calls the module and provides the required values.

### Q7. How would you provision a Compute Instance using the modular approach?

**Answer:**

I would follow this workflow:

```
Environment Configuration → Reusable Module → terraform init → terraform plan → Review Changes → terraform apply → Verify OCI Resource
```

First, I configure the required environment and module values.

Then I run:

```
terraform init
```

to initialize Terraform and download the required provider and module dependencies.

Next:

```
terraform plan
```

I review the plan to ensure only the expected resources will be created or modified.

After validation:

```
terraform apply
```

Finally, I verify the Compute Instance in OCI.



### Q8. What do you verify after provisioning the Compute Instance?

**Answer:**

After successful provisioning, I verify the Compute Instance in OCI and confirm:

**Display Name → Shape → OCPUs → Memory → Compartment**

This confirms that the deployed resource matches the expected environment configuration.


### Q9. How do you verify whether Terraform manages a resource?

**Answer:**

I use:

```
terraform state list
```

This shows the resources currently managed by the Terraform state and helps me confirm whether a particular resource is managed by the current 
Terraform configuration.

### Q10. Terraform says the module cannot be found. What would you check?

**Answer:**

I would verify:

**Module Source Path → Module Directory → Required Terraform Files → Current Working Directory**

For example:

```
source = "../terraform_compute_template"
```
I would confirm that the path is correct and that the module directory exists.

After correcting the path or directory structure, I would run:

```
terraform init

again.
```

### Q11. A required module variable is missing. What would you check?

**Answer:**

I would compare the **variables defined in the reusable module** with the **values passed from the environment configuration**.

For example, if the module expects:

```
variable "env_ocpus" {}

the environment configuration should provide:

env_ocpus = "1"
```

I would provide the missing variable and run:

```
terraform plan

again.
```

### Q12. Terraform plan shows incorrect OCPUs, memory, or display name. What would you check?

**Answer:**

I would first verify the **environment-specific values passed to the reusable module**.

For example:

```
env_memory_in_gbs = "16"

env_ocpus         = "2"
```

The common module may be correct, but incorrect input values from the environment can result in an incorrect Compute configuration.

I would correct the environment-specific values and run terraform plan again.


### Q13. Dev works but Test or UAT fails. How would you troubleshoot it?

**Answer:**

Since the same reusable module is already working in another environment, I would first compare the **environment-specific configuration**.

I would check:


**Module Source → Compartment → IAM Permissions → OCPUs → Memory → Network Configuration → Environment-Specific Variables**


I would correct the environment-specific configuration rather than immediately modifying the common module.



### Q14. Terraform wants to recreate an existing Compute Instance. What would you check?

**Answer:**

I would not immediately run terraform apply.

I would review:

```
Changed Attribute → Terraform Configuration → Terraform State → Actual OCI Resource Configuration
```

I would determine whether the replacement is expected.

If it is unexpected, I would identify why Terraform is proposing the replacement before approving the change.


### Q15. A Compute Instance exists in OCI but Terraform does not manage it. What would you do?

**Answer:**

I would first check:

```
terraform state list
```

Then I would determine whether the resource was:


**Created Manually → Created by Another Terraform Configuration → Created by Another Environment → Created Outside the Current Terraform State**

I would identify the **resource ownership and Terraform state** before attempting to create or modify the resource.

### Q16. terraform state list shows unexpected resources. What would you check?

**Answer:**

I would verify:


**Current Working Directory → Environment Configuration → State Configuration → Module References**



I would first understand why those resources are associated with the current state.

I would **avoid modifying the Terraform state until I understand the reason** for the unexpected resources.

### Q17. Terraform plan shows unexpected changes. What would you check?

**Answer:**

If terraform plan shows unexpected changes, I would **not approve or apply the plan immediately**. First, I would understand why Terraform is 
proposing those changes.

I would review:


**Resource Being Changed → Attribute Being Changed → Replacement Requirement → Terraform Configuration → Terraform State → Actual OCI Resource**


I would compare the **Terraform configuration, current state, and actual OCI resource configuration** to identify what is causing the difference.

I would also determine whether Terraform is proposing a normal **update** or a **resource replacement**, because an unexpected replacement needs 
to be investigated carefully before applying.


Once I understand the reason for the proposed change and confirm that it is expected, I would proceed with terraform apply.
This approach helps prevent **unintended modifications or replacement of existing OCI resources**. 


### Q19. What happens if you change the common reusable module?

**Answer:**

Because multiple environments use the same reusable module, a change in the common module can affect **multiple environments**.

Therefore, I would review the Terraform plan for each affected environment before applying the change.

For production, I would validate the impact particularly carefully before applying.


### Q20. If Dev is working but Prod is failing, what would you check?

**Answer:**

Since the same reusable module works in Dev, I would first compare the **Prod-specific configuration**.

I would check:

**Compartment → IAM Permissions → Network Configuration → Resource Requirements → Environment-Specific Inputs**

I would investigate the Prod-specific configuration before modifying the common module.

### Q21. You changed the Compute module and Prod suddenly shows changes in the plan. Why?

**Answer:**

Because Prod is consuming the **same reusable module**.

A change in the common module can affect every environment that uses that module.

I would review the Prod plan carefully, understand the proposed changes, and validate the impact before applying them.



### Q22. What is your general troubleshooting flow for Terraform Modular Approach issues?

**Answer:**

I follow a structured, **layer-by-layer troubleshooting approach**:


**Identify Failure → Read Exact Error → Check Environment Configuration → Check Module Source → Check Variables → Check Terraform State → Check IAM/Resource Configuration → Correct Issue → Run Plan Again → Review → Apply → Verify Resource**


First, I identify **where the failure is occurring** and read the exact error message. Then I determine whether the issue is related to the **common reusable module, environment-specific configuration, Terraform state, or OCI resource configuration**.

If the issue is environment-specific, I first correct the **environment configuration** rather than changing the common module unnecessarily. Once 
the issue is corrected, I run terraform plan again and review the proposed changes before applying.

Finally, after terraform apply, I verify the OCI resource and confirm that the deployment matches the expected configuration.

The key point is: **I identify the root cause first and then make the minimum required change**, rather than unnecessarily modifying a common module that may be used by multiple environments. 

### Q23. Why is modular Terraform better for multiple environments?

**Answer:**

Modular Terraform avoids duplicating the same infrastructure code for every environment.

I maintain the **common infrastructure configuration in one reusable module** and provide environment-specific inputs from Dev, Test, UAT, and 
Prod.

This improves **code reuse, consistency, maintainability, and scalability**.


### Q24. Explain your Terraform Modular Approach in interview?

**Answer:**

“In our environment, when we have similar infrastructure requirements across **Dev, Test, UAT, and Prod**, we use a modular Terraform approach.
We maintain the common Compute configuration in a **reusable module** and keep environment-specific configurations separately. Each environment calls the same module and passes values such as **display name, OCPUs, memory, compartment, and other required parameters**.

Before deployment, I run terraform init and then terraform plan to review the expected changes. Once the plan is validated, I run terraform apply 
and verify the resource in OCI.

From a troubleshooting perspective, if one environment fails while another works, I first compare the **environment-specific inputs, permissions, 
and resource config**uration instead of immediately changing the common module.”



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

For multiple environments:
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

This approach keeps the infrastructure configuration **reusable and consistent while allowing each environment to provide its own values**.


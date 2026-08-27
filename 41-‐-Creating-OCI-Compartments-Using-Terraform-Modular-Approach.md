# Creating OCI Compartments Using Terraform Modular Approach

## Modular Approach

In a production environment, when we need to create similar OCI resources with consistent configuration, I use a **reusable Terraform module.**

For compartments, the common compartment resource configuration is maintained inside a reusable module, while the environment or application-specific configuration provides values such as:

```
•	Parent Compartment OCID

•	Compartment Name

•	Description

•	Delete Option
```

This avoids duplicating the same Terraform resource definition whenever additional compartments are required.

**Terraform Structure**

```
terraform_project/
│
├── terraform_compartment_template/
│   ├── main.tf
│   └── variable.tf
│
└── compartment/
    ├── provider.tf
    └── amazon.tf
```

The **template module** contains the reusable compartment logic.

The **compartment configuration** calls the module and provides the required values.

In a modular design, I keep the OCI provider configuration in the root/environment configuration rather than embedding a provider block inside the reusable module. This keeps the module reusable across different environments.


## Part 1 – Create the Reusable Compartment Module

### 1. Create the Module Folder

Create: **terraform_compartment_template**

This folder contains the reusable Terraform configuration used for creating OCI compartments.


### 2. Create variable.tf

Define the inputs required by the compartment module:

```
variable parent_compartment_ocid {
  type        = string
  description = OCID of the parent compartment
}

variable compartment_name {
  type        = string
  description = Name of the compartment
}

variable compartment_description {
  type        = string
  description = Description of the compartment
}

variable enable_delete {
  type        = bool
  description = Whether the compartment can be deleted
}
```

These variables make the module reusable because the same module can receive different values for different compartments.


### 3. Create main.tf

Define the OCI Identity Compartment resource and reference the module variables using:

```
var.<variable_name>
```

The resource uses the supplied **parent compartment OCID, name, description and delete option.**


## Part 2 – Create the Application Compartment

### 1. Create the Environment Folder

Create: **compartment**

This folder contains the configuration that consumes the reusable compartment module.


### 2. Configure the OCI Provider

Configure the OCI provider in the environment/root configuration with the required authentication details.

Example:

```
provider oci {
  auth             = APIKey
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}
```

The API private key should be stored securely and should **not be committed to source control.**


### 3. Create the Module Configuration

Create amazon.tf and call the reusable module:

```
module amazon_compartment {
  source = ../terraform_compartment_template

  parent_compartment_ocid = var.parent_compartment_ocid
  compartment_name        = amazon_compartment
  compartment_description = Compartment for Amazon application resources
  enable_delete           = true
}
```

The module configuration provides the **module source, parent compartment OCID, compartment name, description and delete option.**


## Provision the Compartment

### 4. Initialize Terraform

From the compartment directory:

```
terraform init
```

This initializes the Terraform working directory and downloads the required providers and modules.


### 5. Review the Plan

```
terraform plan
```

I review the plan and verify that Terraform is going to create the expected compartment with the correct parent and configuration.


### 6. Create the Compartment

```
terraform apply
```

Review the proposed changes and confirm with:

```
Yes
```

Terraform then creates the compartment using the reusable module.


### 7. Verify the Compartment

From OCI Console, navigate to: **Identity & Security → Compartments**

Verify that the compartment has been created under the expected parent compartment.


### 8. Verify Terraform State

Run:



```
terraform state list
```

This confirms that the compartment resource is being managed by the current Terraform state.


##Creating Multiple Child Compartments Using the Same Module

Once the parent compartment is created, the same reusable module can be used to create multiple child compartments.

**For example:**

```
module compute_and_storage_compartment {
  source = ../terraform_compartment_template

  parent_compartment_ocid = var.amazon_compartment_ocid
  compartment_name        = amazon_compute_and_storage
  compartment_description = Compartment for compute and storage resources
  enable_delete           = true
}

module network_compartment {
  source = ../terraform_compartment_template

  parent_compartment_ocid = var.amazon_compartment_ocid
  compartment_name        = amazon_network
  compartment_description = Compartment for network resources
  enable_delete           = true
}
```

The **reusable module remains unchanged**; only the input values are changed for each child compartment.


## Interview Questions & Scenario

### Q1. What is the Modular Approach for creating OCI Compartments using Terraform?

**Answer:**

In a production environment, when we need to create similar OCI resources with consistent configuration, I use a **reusable Terraform module**.

For compartments, the common compartment resource configuration is maintained inside a reusable module, while the environment or application-
specific configuration provides values such as:

**Parent Compartment OCID → Compartment Name → Description → Delete Option**

This avoids duplicating the same Terraform resource definition whenever additional compartments are required.



### Q2. What is the Terraform structure for the compartment modular approach?

**Answer:**

A typical structure is:

```
terraform_project/
│
├── terraform_compartment_template/
│   ├── main.tf
│   └── variable.tf
│
└── compartment/
    ├── provider.tf
    └── amazon.tf
```

The **template module** contains the reusable compartment logic, while the **compartment configuration** calls the module and provides the 
required values.


### Q3. Why do you keep the OCI provider outside the reusable module?

**Answer:**

I keep the OCI provider configuration in the **root/environment configuration** rather than embedding a provider block inside the reusable module.

This keeps the module **reusable across different environments** and separates provider configuration from the common compartment logic.



### Q4. What inputs would you pass to a compartment module?

**Answer:**

The main inputs are:

**Parent Compartment OCID → Compartment Name → Description → Delete Option**

These variables allow the same module to create different compartments by passing different values.



### Q5. What is the purpose of variable.tf in the compartment module?

**Answer:**

variable.tf defines the **input variables required by the reusable compartment module**.

For example:

**parent_compartment_ocid → compartment_name → compartment_description → enable_delete**

These variables make the module reusable because different compartments can provide different input values.



### Q6. What is the purpose of main.tf in the reusable module?

**Answer:**

main.tf contains the **OCI Identity Compartment resource configuration**.

The resource uses the module variables to receive values such as the **parent compartment OCID, compartment name, description, and delete 
option**.



### Q7. How would you create an OCI Compartment using the reusable Terraform module?

**Answer:**

I would follow:

**Reusable Module → Environment Configuration → terraform init → terraform plan → Review → terraform apply → Verify Compartment → terraform state 
list**

First, I configure the **module** and **environment-specific values.**

Then:

```
terraform init
```

to **initialize Terraform** and download the **required providers** and **modules.**

Next:

```
terraform plan
```

I review the **plan** to confirm that the expected compartment will be created with the correct parent and configuration.

After validation:

```
terraform apply
```

Finally, I verify the compartment in OCI and confirm that Terraform manages it.


### Q8. What would you verify after creating the compartment?

**Answer:**

I would verify the compartment from:

**OCI Console → Identity & Security → Compartments**

I would confirm that the compartment was created under the **expected parent compartment**.

Then I would run:

```
terraform state list
```

to confirm that the compartment is being managed by the current Terraform state.



### Q9. How would you create multiple child compartments using the same module?

**Answer:**

I would reuse the **same compartment module** and create separate module blocks with different input values.


For example:

**Parent Compartment → Compute and Storage Compartment**

**Parent Compartment → Network Compartment**

The reusable module remains unchanged; only the **input values**, such as parent OCID, name, and description, are changed for each child 
compartment.

### Q10. What is the advantage of using the same module for multiple child compartments?

**Answer:**

The main advantage is **code reuse and consistency**.

Instead of creating separate Terraform resource definitions for every child compartment, I reuse the same module and provide different input 
values.

This reduces **code duplication** and provides a consistent way to create similar compartments.



### Q11. What would you check if Terraform cannot find the compartment module?

**Answer:**

If Terraform cannot find the compartment module, I would first verify the **module source path and directory structure**, because Terraform must 
be able to locate the module from the current working directory.

I would check:

**Module Source Path → Folder Name → Directory Structure → Current Working Directory → Required .tf Files**

For example:

```
source = "../terraform_compartment_template"
```

I would verify that the specified folder exists at the expected location, contains the required Terraform files, and that I am running Terraform 
from the correct environment directory.

If I find an incorrect path or directory structure, I would correct it and then run:

```
terraform init

again
```
to reinitialize the module.

This helps me determine whether the issue is caused by an **incorrect module path, folder structure, working directory, or missing Terraform 
files**. 



### Q12. What would you check if the Parent Compartment OCID is invalid?

**Answer:**

I would verify:

**Parent Compartment OCID → Parent Compartment Exists → Execution Identity Access → Correct Tenancy**

I would confirm that the OCID belongs to the correct tenancy and that the Terraform execution identity has access to the parent compartment.

After correcting the issue, I would run:

```
terraform plan

again.
```

### Q13. Terraform authentication succeeds but compartment creation gives an authorization error. What would you check?

**Answer:**

If authentication succeeds but the operation is denied, I would treat it as an **IAM authorization issue**.

I would verify:

**Terraform Execution Identity → Target Parent Compartment → IAM Policies → Permission to Manage Compartments**

I would correct the required IAM policy or permissions and then rerun the plan and apply.



### Q14. What would you check if the compartment name already exists?

**Answer:**

I would first verify the OCI Console to confirm whether the compartment already exists under the same parent.

Then I would check:

```
terraform state list
```

to determine whether Terraform already manages it.

If it exists outside the current Terraform state, I would first determine **resource ownership** rather than blindly creating another compartment.


### Q15. Terraform plan shows unexpected changes to an existing compartment. What would you check?

**Answer:**

I would not immediately run terraform apply.

I would review:

**Compartment Name → Parent Compartment → Description → Delete Option → Terraform State → Current OCI Configuration**

I would identify the exact attribute causing the proposed change and compare the **Terraform configuration, Terraform state, and actual OCI 
resource** before approving the change.


### Q16. Terraform plan succeeds but compartment creation fails during apply. What would you check?

**Answer:**

I would check the **actual OCI error** and verify:

**IAM Permissions → Parent Compartment → Compartment Configuration → Tenancy Access → Provider Authentication**

I would correct the underlying OCI or Terraform configuration issue, run terraform plan again, and then apply after reviewing the expected 
changes.

### Q17. The compartment exists in OCI but does not appear in Terraform state. What would you do?

**Answer:**

I would first run:

```
terraform state list
```

Then I would determine whether the compartment was:

**Created Manually → Created by Another Terraform Configuration → Created Using Another State → Created by the Current Configuration but Not 
Recorded Correctly**

I would identify the **resource ownership and state** before making any state or infrastructure changes.




### Q18. Terraform authentication fails while creating the compartment. What would you check?

**Answer:**

For API Key authentication, I would verify:

**Tenancy OCID → User OCID → Fingerprint → Private Key Path → Private Key Availability → Region → Public/Private Key Pair**

I would correct the provider authentication configuration and then run:

```
terraform plan

again.
```

### Q19. Parent compartment is created successfully, but child compartment creation fails. What would you check?

**Answer:**

I would verify:

**Parent Compartment OCID → Parent Compartment Exists → IAM Permissions → Child Compartment Name → Module Source Path**

I would first confirm that the correct **parent compartment OCID** is being passed to the module.

Then I would check IAM permissions and the child compartment configuration before running the plan again.



### Q20. What is your general troubleshooting flow for Terraform compartment provisioning issues?

**Answer:**

I follow a structured approach:

**Identify Failure → Read Exact Error → Check Module Source → Check Parent Compartment → Check Variables → Check IAM Permissions → Check Terraform 
State → Check Compartment Configuration → Correct Issue → Run Plan Again → Review → Apply → Verify Resource**

The important point is that I first identify **where the failure is occurring** instead of blindly rerunning Terraform.


If the issue is related to the parent hierarchy, I focus on the **Parent Compartment OCID**. If it is an authorization issue, I check **IAM permissions**. If the resource already exists, I check **Terraform state and resource ownership**.

### Q21. You need separate compartments for Network, Compute, and Storage. How would you approach it?

**Answer:**

I would create a **reusable compartment module** containing the common OCI compartment resource configuration.

Then I would call the same module multiple times and provide different:

**Parent Compartment OCID → Compartment Name → Description → Delete Option**

This gives me a **consistent and reusable structure** without duplicating the compartment resource configuration.



### Q22. The parent compartment exists, but Terraform cannot create the child compartment. What will you check?

**Answer:**

I would first verify the **Parent Compartment OCID** passed to the module.

Then I would check:

**Parent Compartment Access → IAM Permissions → Child Compartment Name → Exact OCI Error**

I would correct the root cause and run the plan again before applying.



### Q23. Terraform plan is successful but apply fails. What will you do?

**Answer:**

I would review the **Apply error** and identify whether the failure is related to:

**IAM Authorization → Parent Compartment Access → Resource Configuration → Provider Authentication**

After correcting the root cause, I would run terraform plan again and verify the expected changes before applying.



### Q24. How would you delete a specific Terraform-managed compartment?

**Answer:**

If the resource address is known, a targeted destroy can be used carefully:

```
terraform destroy -target=<resource_address>
```

First, I would identify the resource address using:

```
terraform state list
```

Then I would verify the destroy plan before confirming.

In a production environment, I would use targeted operations carefully because **Terraform state and resource dependencies** must be considered 
before deleting a specific resource.



### Q25. Explain your Terraform Modular Approach for OCI Compartments in a interview?

**Answer:**

“In our OCI environment, when we need to create multiple application or environment-specific compartments, I use a **reusable Terraform module**.

The common compartment resource configuration is maintained inside the module, while the environment configuration provides values such as the 
**parent compartment OCID, compartment name, description, and delete option**.

For provisioning, I first run terraform init, then terraform plan to verify the parent compartment and expected configuration. After validation, I 
run terraform apply.

Once the compartment is created, I verify it from the OCI Console and use terraform state list to confirm that Terraform is managing the resource.
From a troubleshooting perspective, I first check the **exact OCI error**. For authorization issues, I check IAM policies and the execution identity. For hierarchy-related issues, I verify the parent compartment OCID. If a compartment already exists, I check whether it is already managed by Terraform before making any changes.

For child compartments, I reuse the same module and change only the required input values.”



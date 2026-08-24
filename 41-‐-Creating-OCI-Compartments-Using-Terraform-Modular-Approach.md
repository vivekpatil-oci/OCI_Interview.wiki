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


## Real-Time Troubleshooting

### 1. Module Not Found

**Problem**

Terraform returns an error that the module cannot be found.

**What I Check**

I verify:

```
•	source path

•	Folder name

•	Directory structure

•	Current working directory

•	Whether the module contains the required .tf files
```

Example:

```
source = ../terraform_compartment_template
```

**Resolution**

I correct the module path and run:

```
terraform init

again.
```

**Interview Explanation**

If Terraform cannot find the compartment module, I first verify the module source path and directory structure. I also confirm that I am executing Terraform from the correct environment directory. After correcting the path, I run terraform init again.


### 2. Invalid Parent Compartment OCID

**Problem**

Terraform fails while creating the compartment because the specified parent compartment is invalid or cannot be accessed.

**What I Check**

I verify:

```
•	Parent Compartment OCID

•	Whether the compartment exists

•	Whether the executing identity has access to that compartment

•	Whether the OCID belongs to the correct tenancy
```

**Resolution**


I correct the parent compartment OCID or required permissions and run:

```
terraform plan

again.
```


**Interview Explanation**

For a compartment creation failure, I first verify the parent compartment OCID and confirm that the Terraform execution identity has permission to create compartments under that parent.

### 3. Authorization Error

**Problem**

Terraform authenticates successfully but receives an authorization error while creating the compartment.

**What I Check**

I verify:

```
•	Terraform execution identity

•	Target parent compartment

•	IAM policies

•	Permission to manage compartments
```

**Resolution**

I provide or correct the required IAM policy and then rerun the plan and apply.

**Interview Explanation**

If authentication succeeds but compartment creation fails with an authorization error, I treat it as an IAM issue. I verify the execution identity, parent compartment and required permissions.


### 4. Compartment Name Already Exists

**Problem**

Terraform fails because a compartment with the same name already exists under the parent compartment.

**What I Check**

I verify the OCI Console and check whether the requested compartment already exists.

I also check:

```
terraform state list
```

to determine whether Terraform already manages it.

**Resolution**

If it is an existing resource managed outside the current state, I first determine its ownership instead of blindly creating another compartment.

**Interview Explanation**

If the compartment already exists, I first determine whether it is already managed by the current Terraform state or was created outside 
Terraform. I don't blindly recreate an existing resource.


### 5. terraform plan Shows Unexpected Compartment Changes

**Problem**

The plan shows that Terraform wants to modify or recreate an existing compartment unexpectedly.

**What I Check**

I review:

```
•	Compartment name

•	Parent compartment

•	Description

•	Delete option

•	Terraform state

•	Current OCI configuration
```

**Resolution**

I identify the reason for the proposed change before running apply.

**Interview Explanation**

If Terraform shows an unexpected compartment change, I review the exact attribute being changed and compare the Terraform configuration, state and 
actual OCI resource before approving the change.


### 6. terraform apply Fails After Successful Plan

**Problem**

The plan succeeds but compartment creation fails during apply.

**What I Check**

I check the actual OCI error and verify:

```
•	IAM permissions

•	Parent compartment

•	Compartment configuration

•	Tenancy access

•	Provider authentication
```

**Resolution**

I correct the underlying OCI or Terraform configuration issue, run terraform plan again and then apply.

**Interview Explanation**

A successful plan only validates the Terraform configuration and expected changes. If apply fails, I check the actual OCI provisioning error and 
focus on the specific permission or resource configuration issue.


### 7. Terraform State Does Not Show the Compartment

**Problem**

The compartment exists in OCI but does not appear in:

```
terraform state list
```

**What I Check**

I determine whether it was:

```
•	Created manually

•	Created by another Terraform configuration

•	Created using another state

•	Created by the current configuration but not recorded correctly
```

**Interview Explanation**

If the compartment exists in OCI but is not present in the current Terraform state, I first identify which configuration or process created it. I 
verify ownership before making any state or infrastructure changes.


### 8. Private Key / Authentication Error

**Problem**

Terraform cannot authenticate with OCI.

**What I Check**

I verify:

```
•	Tenancy OCID

•	User OCID

•	Fingerprint

•	Private key path

•	Private key availability

•	Region

•	Public/private key pair
```

**Resolution**

I correct the provider authentication configuration and rerun:

```
terraform plan
```

**Interview Explanation**

For an OCI authentication failure, I verify the provider configuration, especially the tenancy OCID, user OCID, fingerprint, private key path and 
region. I also verify that the configured key matches the API key registered for the user.


### 9. Child Compartment Creation Fails

**Problem**

The parent compartment is created successfully, but child compartment creation fails.

**What I Check**

I verify:

```
•	Parent compartment OCID passed to the module

•	Parent compartment exists

•	IAM permissions

•	Child compartment name

•	Module source path
```

**Resolution**

I correct the parent OCID or required permission and run the plan again.

**Interview Explanation**

For child compartment creation, I first verify that the parent compartment OCID being passed to the module is correct. Then I check IAM permissions and the child compartment configuration.


## Safe Deployment Flow

```
Reusable Compartment Module
          ↓
Environment Configuration
          ↓
terraform init
          ↓
terraform plan
          ↓
Review Parent OCID & Configuration
          ↓
terraform apply
          ↓
Verify OCI Compartment
          ↓
terraform state list
```

**For child compartments:**

```
Parent Compartment
        ↓
Reusable Module
   ↙           ↘
Compute       Network
Compartment   Compartment
```

## Targeted Deletion

If a specific Terraform-managed compartment needs to be removed and the resource address is known, a targeted destroy can be used carefully:

```
terraform destroy -target=<resource_address>
```

**First identify the resource address using:**

```
terraform state list
```

Then verify the destroy plan before confirming.

In a production environment, I use targeted operations carefully because Terraform state and resource dependencies must be considered before deleting a specific resource.

## Interview Questions

**Why do you use a Terraform module for compartments?**

We use a reusable module so that the same compartment creation logic can be used for multiple application or environment compartments. Only the 
parent OCID, name, description and other required values change.

**What inputs would you pass to a compartment module?**

The main inputs are the parent compartment OCID, compartment name, description and delete option.

**How would you create multiple child compartments?**

I would reuse the same compartment module and create separate module blocks with the same module source but different input values, especially the parent compartment OCID and compartment name.

**If child compartment creation fails but the module works for another compartment, what would you check?**

I would first check the child-specific inputs, especially the parent compartment OCID, compartment name and IAM permissions. I would not immediately modify the reusable module.

**How do you verify whether Terraform manages a compartment?**

I use terraform state list and verify whether the compartment resource is present in the current Terraform state.

**What is the advantage of using a reusable module?**

It avoids code duplication and provides a consistent way to create similar infrastructure resources. If we need to enhance the common configuration, we can update the module instead of maintaining separate resource definitions.


## Interview Scenario

### Interviewer: You need to create separate compartments for Network, Compute and Storage. How would you approach it?

I would create a reusable compartment module containing the common OCI compartment resource configuration. Then I would call the same module multiple times and pass different compartment names, descriptions and the appropriate parent compartment OCID. This gives us a consistent and reusable structure.

### Interviewer: The parent compartment exists, but Terraform cannot create the child compartment. What will you check?

I would first verify the parent compartment OCID passed to the module. Then I would check whether the Terraform execution identity has permission to create compartments under that parent. I would also verify the child compartment name and review the exact OCI error.

### Interviewer: Terraform plan is successful but apply fails. What will you do?

I would review the apply error and identify whether it is related to IAM authorization, parent compartment access or the resource configuration. After correcting the root cause, I would run the plan again and verify the expected changes before applying.

## Interview-Ready Explanation

In our OCI environment, when we need to create multiple application or environment-specific compartments, I use a reusable Terraform module. The common compartment resource configuration is maintained inside the module, and the environment configuration passes values such as the parent compartment OCID, compartment name, description and delete option.

For provisioning, I first run terraform init, then terraform plan to verify the parent compartment and expected configuration, and after validation I run terraform apply. Once the compartment is created, I verify it from the OCI Console and use terraform state list to confirm that Terraform is managing the resource.

From a troubleshooting perspective, if compartment creation fails, I first check the exact OCI error. For authorization issues I check IAM policies and the execution identity. For hierarchy-related issues I verify the parent compartment OCID. If a compartment already exists, I check whether it is already managed by Terraform before making any changes. For child compartments, I reuse the same module and only change the required input values.


# Provisioning OCI Compute Instances Using Terraform and Resource Manager

## Terraform in OCI

**Terraform** is an **Infrastructure as Code (IaC)** tool used to define, provision, and manage OCI infrastructure through configuration files instead of creating resources manually from the OCI Console.

In OCI, Terraform can be used to manage resources such as **Compute Instances, VCNs, Subnets, Block Volumes, Load Balancers**, and other OCI services.

The standard Terraform workflow is:

```
Terraform Configuration
        ↓
terraform init
        ↓
terraform plan
        ↓
terraform apply
        ↓
Infrastructure Created/Updated
```

For resource removal:

```
terraform destroy
```

## Provisioning a Compute Instance Using Terraform CLI

A practical approach is to create the required Compute Instance configuration, save it as a **Resource Manager Stack**, download the generated 

Terraform configuration, and then manage the infrastructure using Terraform CLI.

### 1. Save the Compute Configuration as a Stack

From the OCI Console, start creating the required **Compute Instance** and complete the required configuration.

On the Review page, select **Save as Stack** instead of Create.

This saves the configuration as a **Resource Manager Stack** that can be managed using Terraform.


### 2. Configure the Resource Manager Stack

On the Create Stack page, verify:

```
•	Stack Name

•	Compartment

•	Terraform Version
```

Then review the Terraform variables and retain or modify the required values.

On the Review page, verify the configuration. If the resource should be provisioned immediately, **Run apply** can be selected before creating the 
stack.


### 3. Download the Terraform Configuration

After the stack is created, open the **Stack details** page and download the **Terraform configuration.**

The downloaded configuration can then be managed from the local development environment.

## Configure Terraform Authentication**

When Terraform is executed from a local machine, the OCI provider can authenticate using an **API signing key.**

### 4. Generate OCI API Signing Key

From the OCI Console: **Profile → User Settings → Tokens and Keys → Add API Key**

Generate an API key pair or provide an existing public key.


The private key must be stored securely. OCI provides the configuration details required for the Terraform provider, including:

```
•	User OCID

•	Tenancy OCID

•	Fingerprint

•	Region
```

### 5. Configure the Private Key

Store the private key in the required secure location.

Example:

```
~/.oci/oci_api_key.pem
```

The Terraform provider references this private key when authenticating to OCI.

The private key should **not be committed to source control or shared with other users.**


### 6. Configure the OCI Provider

Configure the OCI provider with the required authentication details:

```
provider oci {
  auth             = APIKey
  tenancy_ocid     = ocid1.tenancy.oc1....
  user_ocid        = ocid1.user.oc1....
  fingerprint      = xx:xx:xx:xx:xx:xx:xx:xx
  private_key_path = ~/.oci/oci_api_key.pem
  region           = us-phoenix-1
}
```

The **region** should match the OCI region where the resources are being provisioned.


## Terraform CLI Execution

### 7. Initialize Terraform

Navigate to the Terraform configuration directory:

```
cd <terraform-folder-path>
```

Initialize Terraform:

```
terraform init
```

This initializes the working directory and downloads the required provider plugins.


### 8. Review the Terraform Plan

Before making infrastructure changes, review the execution plan:

```
terraform plan
```

This allows me to verify which resources Terraform intends to create or modify before applying the configuration.

### 9. Apply the Configuration

After validating the plan:

```
terraform apply
```

Review the proposed changes and confirm with:

```
Yes
```

Terraform then provisions the resources defined in the configuration.

### 10. Verify the Compute Instance

After a successful terraform apply, verify from the OCI Console that the **Compute Instance** has been provisioned successfully.


### 11. Remove Terraform-Managed Resources

When the resources are no longer required:

```
terraform destroy
```

Review the resources that will be removed and confirm the operation.

After completion, verify from the OCI Console that the resources have been deleted.


## Terraform Authentication Methods in OCI

The OCI Terraform provider supports different authentication approaches depending on where Terraform is executed.

**API Key**

Used when Terraform runs from a **local machine, laptop, development environment, or external system.**

It uses the user's OCI API signing key together with the required OCIDs, fingerprint, private key path, and region.

**Instance Principal**

Used when Terraform runs from an **OCI Compute Instance.**

The instance authenticates using its OCI identity. Access is controlled through a **Dynamic Group and IAM policies**, avoiding the need to store 
an API key on the instance.

**Security Token**

Used for **temporary, session-based authentication** rather than a permanent API key.

**Resource Principal**

Used when automation is running **inside an OCI service** and needs to access other OCI resources. Access is controlled through IAM policies.

**OKE Workload Identity**

Used when a workload running inside **OKE** needs to access OCI resources using workload identity rather than API keys.


## Provisioning Through OCI Resource Manager

Instead of running Terraform directly from a local machine, the same Terraform configuration can be managed through **OCI Resource Manager.**

### 1. Save the Configuration as a Stack

Create the required Compute Instance configuration in the OCI Console and select **Save as Stack** on the Review page.

### 2. Verify the Stack

Open: **Developer Services → Resource Manager → Stacks**

Verify that the stack is available and its status is **Active.**

### 3. Run a Plan Job

Open the stack and run a **Plan** job.

The Plan job evaluates the Terraform configuration and shows the resources that will be created without provisioning them.

### 4. Review the Plan

Review the Plan job output and verify that the expected resources and configuration are correct before proceeding.


### 5. Run the Apply Job

After reviewing the plan, run **Apply** from the stack.

The Apply job provisions the resources defined in the Terraform configuration.

### 6. Verify the Apply Job

Open the Jobs section and verify that the Apply job status is **Succeeded.**

Then verify the Compute Instance from the OCI Console.



## Resource Manager Destroy

When the resources need to be removed, open the stack and run a **Destroy** job.

A Plan before Destroy is **optional**. It can be used when we want to review the resources that will be deleted before starting the Destroy 
operation.

After the Destroy job completes, verify:

```
•	Destroy job status is Succeeded

•	Compute Instance is deleted

•	Related resources managed by the stack are deleted as expected
```


## Real-Time Terraform Approach

In a real environment, I follow this flow before making infrastructure changes:

```
Terraform Configuration
        ↓
Authentication
        ↓
terraform init
        ↓
terraform plan
        ↓
Review Changes
        ↓
terraform apply
        ↓
Verify Resources
```

When using **Resource Manager**, the equivalent flow is:

```
Stack
  ↓
Plan Job
  ↓
Review Plan
  ↓
Apply Job
  ↓
Verify Job Status
  ↓
Verify OCI Resources
```

The important practice is to **review the plan before provisioning or modifying infrastructure.**




### Practical Troubleshooting Flow

For Terraform provisioning issues, I follow this sequence:

```
Identify Failure Stage
        ↓
init / plan / apply
        ↓
Read Exact Error
        ↓
Check Configuration
        ↓
Check Authentication
        ↓
Check IAM Permissions
        ↓
Check Resource Configuration
        ↓
Correct the Issue
        ↓
Run Plan Again
        ↓
Apply After Validation
        ↓
Verify OCI Resource
```

**For Resource Manager:**

```
Stack
 ↓
Plan Job
 ↓
Review Job Output
 ↓
Apply Job
 ↓
Review Apply Output
 ↓
Verify OCI Resource
```

## Important Interview Point

A strong Terraform troubleshooting approach is **not to immediately rerun the failed command.**

**I first identify:**

```
Where did it fail?

Why did it fail?

Which resource or configuration caused the failure?

What is the impact of fixing it?
```

Then I make the required change, run terraform plan again, review the result, and only then proceed with apply.

## Interview Questions & Scenario

### Q1. What is Terraform?

**Answer:**

Terraform is an **Infrastructure as Code (IaC)** tool used to define, provision, and manage OCI infrastructure through configuration files instead of creating resources manually from the OCI Console.

In OCI, Terraform can manage resources such as:

```
Compute Instances → VCNs → Subnets → Block Volumes → Load Balancers
```


The standard workflow is:

```
Terraform Configuration → terraform init → terraform plan → terraform apply → Infrastructure Created/Updated
```




### Q2. How do you provision an OCI Compute Instance using Terraform?

**Answer:**

I define the Compute configuration in Terraform, configure the OCI provider authentication, and then follow the standard workflow:

```
Terraform Configuration → terraform init → terraform plan → terraform apply → Verify Compute Instance
```

I always review the Terraform plan before applying the changes.



### Q3. What is the difference between Terraform CLI and OCI Resource Manager?

**Answer:**

With **Terraform CLI**, Terraform is executed from an environment such as a local machine, development environment, or CI/CD system.

With **OCI Resource Manager**, Terraform configurations are managed and executed inside OCI as **Stacks and Jobs**.

The Resource Manager flow is:

```
Stack → Plan Job → Review Plan → Apply Job → Verify Job Status → Verify OCI Resources
```

### Q4. What is the Terraform workflow you follow before provisioning infrastructure?

**Answer:**

I follow:

```
Terraform Configuration → Authentication → terraform init → terraform plan → Review Changes → terraform apply → Verify Resources
```

The important practice is to **review the plan before provisioning or modifying infrastructure**.



### Q5. What happens during terraform init?

**Answer:**

terraform init initializes the Terraform working directory and downloads the required **provider plugins** based on the Terraform configuration.

I run it before executing the plan or apply operation.


### Q6. Why do you run terraform plan before terraform apply?

**Answer:**

terraform plan allows me to review the changes Terraform intends to make **before actually modifying the infrastructure**.

It helps me identify unintended **resource creation, modification, or deletion** before applying the configuration.


### Q7. What happens during terraform apply?

**Answer:**

terraform apply executes the approved Terraform configuration and provisions or modifies the resources defined in the configuration.

After completion, I verify that the required resources have been created successfully in OCI.

### Q8. How do you remove Terraform-managed resources?

**Answer:**

When the resources are no longer required, I use:

```
terraform destroy
```

I review the resources that will be removed and confirm the operation. After completion, I verify from the OCI Console that the resources were deleted as expected.


### Q9. What authentication do you use when Terraform runs from a local machine?

**Answer:**

For a local environment, I can use **API Key authentication**.

The OCI provider uses:

```
Tenancy OCID → User OCID → Fingerprint → Private Key Path → Region
```

The private key must be stored securely and should **not be committed to source control or shared with other users**.



### Q10. What are the authentication methods supported for OCI Terraform?

**Answer:**

Depending on where Terraform is executed, the document covers:

```
API Key → Instance Principal → Security Token → Resource Principal → OKE Workload Identity
```

The appropriate method depends on the execution environment and authentication requirement.



### Q11. How would you avoid storing API keys when Terraform runs from an OCI Compute Instance?

**Answer:**

I would use **Instance Principal** authentication.

The Compute Instance can be placed in a **Dynamic Group**, and the required IAM policies can be assigned to that Dynamic Group.

Terraform can then authenticate using the **instance identity**, avoiding the need to store an API key on the instance.



### Q12. How do you provision a Compute Instance using OCI Resource Manager?

**Answer:**

I would:

```
Create Compute Configuration → Save as Stack → Verify Stack → Run Plan Job → Review Plan → Run Apply Job → Verify Apply Job → Verify Compute Instance
```


The Plan job evaluates the Terraform configuration without provisioning the resources, while the Apply job provisions the resources.



### Q13. What is a Resource Manager Stack?

**Answer:**

A Resource Manager Stack is where the Terraform configuration is managed within OCI.

The Stack can be used to perform **Plan and Apply jobs** for provisioning and managing OCI infrastructure.



### Q14. What would you verify after a Resource Manager Apply job?

**Answer:**

I would verify:

```
Apply Job Status = Succeeded → Compute Instance → Related Resources
```

Then I would confirm from the OCI Console that the expected resources were provisioned successfully.

### Q15. What would you check if terraform init fails?

**Answer:**

If terraform init fails, I would first check the **exact error message** because it tells me which part of the initialization process is failing.

Then I would verify:

```
Terraform Configuration → OCI Provider Configuration → Provider Availability → Terraform Version → Provider/Plugin Initialization
```

I would check whether the Terraform configuration and OCI provider configuration are correct, whether the required provider is available, and 
whether the Terraform version is compatible with the configuration.

If the issue is related to the **local Terraform working directory or provider initialization**, I would correct the underlying issue and run:

```
terraform init

again.
```

I would proceed to terraform plan **only after terraform init completes successfully**.

This approach helps me identify whether the init failure is related to **configuration, provider setup, version compatibility, or provider/plugin initialization**. 

### Q16. Terraform authentication is failing. What would you check?

**Answer:**

If Terraform authentication is failing, I would first verify the **OCI provider authentication configuration**.

For **API Key authentication**, I would check:

```
Tenancy OCID → User OCID → Fingerprint → Private Key Path → Region → API Signing Key
```

I would verify that all these values are correct and that the **private key file exists at the configured path**.


I would also verify that the **public key registered with the OCI user corresponds to the private key referenced by Terraform**.

Once I identify and correct the authentication issue, I would rerun the Terraform operation, preferably starting with:

```
terraform plan
```

This helps me confirm that Terraform can successfully authenticate with OCI before proceeding with infrastructure changes. 

### Q17. terraform init succeeds but terraform plan fails. What would you check?

**Answer:**

If terraform init succeeds but terraform plan fails, it means the Terraform working directory and provider initialization have completed 
successfully. I would therefore focus on the **configuration, variables, authentication, permissions, and resource dependencies** involved in the 
planning stage.

I would first check the **exact Terraform error message** and then verify:

```
Terraform Configuration → Required Variables → Resource Configuration → Provider Authentication → IAM Permissions → Resource Dependencies
```

I would identify the specific configuration or permission issue causing the plan to fail, correct it, and then run:

```
terraform plan

again.
```

I would proceed toward terraform apply only after the plan completes successfully and shows the **expected infrastructure changes**.

This approach helps me isolate whether the plan failure is caused by **Terraform configuration, missing variables, authentication, IAM 
permissions, or resource dependencies**. 



### Q18. terraform plan succeeds but terraform apply fails. How would you troubleshoot it?

**Answer:**

If terraform plan succeeds but terraform apply fails, I know that the Terraform configuration has passed the **planning stage**, so I would focus 
on the **actual resource provisioning failure**.

I would first check the **exact error message** and identify which resource failed.

Then I would verify:

```
IAM Authorization → Compartment Access → Resource Configuration → Network Configuration → Resource Dependencies → Region/Availability Requirements
```

I would correct the underlying OCI configuration or permission issue, then **review the Terraform plan again** to make sure the expected changes 
are still correct.

After validation, I would run:

```
terraform apply
```

I would **not blindly rerun apply without understanding the failure**, because the issue could be related to permissions, resource configuration, 
dependencies, or OCI-specific provisioning requirements.

This approach helps me identify the **exact provisioning failure, correct its root cause, and safely retry the deployment**. 

### Q19. What would you check if Terraform has insufficient permissions?

**Answer:**

I would verify:

```
Terraform Execution Identity → Target Compartment → Required IAM Policies → Resource Permissions
```

I would confirm which user or identity is executing Terraform and whether it has permission to manage the required resource in the target compartment.


### Q20. Terraform is working but resources are being created in the wrong region. What would you check?

**Answer:**

I would verify the **region configured in the OCI provider**.

The provider region must match the OCI region where the infrastructure is expected to be provisioned or managed.

A valid authentication configuration can still operate against an unintended region, so I always verify the provider region before provisioning.



### Q21. What would you check if a Resource Manager Plan job fails?

**Answer:**

I would review the Plan job output and verify:

```
Stack Configuration → Terraform Variables → Provider Configuration → IAM Permissions → Terraform Configuration → Plan Job Logs
```

I would identify the exact failure, correct the configuration or permission issue, and run the Plan job again before proceeding to Apply.



### Q22. The Resource Manager Plan job succeeds but Apply fails. What would you check?

**Answer:**


Since the Plan job succeeded, I would focus on the actual provisioning failure.

I would check:

```
Apply Job Output → Failed Resource → IAM Permissions → Resource Configuration → Dependencies → Compartment → Network Configuration → OCI Error
```

After correcting the underlying issue, I would validate the Stack state and then retry the deployment.


### Q23. Terraform wants to create a resource that already exists. What would you do?

**Answer:**

If Terraform wants to create a resource that already exists, I would **not immediately run terraform apply**.

First, I would determine how the existing resource was created:

```
Manually from OCI Console → Another Terraform Configuration → Another Resource Manager Stack → Current Configuration but Not Correctly Represented in Terraform State
```

Then I would verify the **resource ownership and Terraform state** to understand whether the resource is already managed by Terraform.

Only after understanding the existing resource and its state would I decide the appropriate **configuration or state action**.

The important point is that I would **not blindly apply the configuration**, because it may result in an unexpected duplicate or resource 
conflict. 


### Q24. Terraform plan shows unexpected changes. What would you check?

**Answer:**

If terraform plan shows changes that I was not expecting, I would **not approve or apply the plan immediately**.

I would review the proposed change in detail:

```
Resource Being Changed → Attribute Being Changed → Update or Replacement → Terraform Configuration → Actual OCI Resource → Terraform State
```

I would determine **why Terraform is proposing the change** and whether it is an expected update or whether Terraform is planning to replace the 
resource.

Only after understanding the reason for the change would I proceed with terraform apply.

This helps prevent **unintended modification or replacement of production resources**. 


### Q25. Terraform reports a private key error. What would you check?

**Answer:**

If Terraform reports a private key error, I would verify the complete **API Key authentication configuration**.

I would check:

```
Private Key Exists → Correct private_key_path → File Accessible → Public/Private Key Match → Required File Permissions
```

First, I would confirm that the private key exists at the configured path and that Terraform can access it.

Then I would verify that the **private key corresponds to the public key registered with the OCI user**.

I would also check whether the private key has the required file permissions.

Once the issue is corrected, I would rerun the Terraform operation to verify that authentication is working correctly. 



### Q26. Resource Manager Stack exists but infrastructure is not being provisioned. What would you check?

**Answer:**

I would verify:

```
Stack Status → Terraform Configuration → Stack Variables → Plan Job Output → Apply Job Output → OCI Resource Status
```

I would review the Plan and Apply job outputs to determine whether the issue is related to **configuration, permissions, or the OCI resource 
itself**.

### Q27. What is your general troubleshooting flow for Terraform provisioning issues?

**Answer:**


I follow a structured, stage-by-stage troubleshooting approach.

First, I identify where the failure occurred and read the exact error message. Then I check the relevant layer:

Failure Stage → Exact Error → Configuration → Authentication → IAM Permissions → Resource Configuration → Dependencies

Once I identify the root cause, I correct the issue and run **terraform plan again** to validate the expected changes.

Only after reviewing the successful plan would I proceed with **terraform apply**, and finally I verify the provisioned OCI resources.

The complete flow is:

```
Identify Failure Stage → Read Exact Error → Check Configuration → Check Authentication → Check IAM Permissions → Check Resource Configuration → Correct Issue → Run Plan Again → Apply After Validation → Verify OCI Resource
```

The important point is that I **first determine where and why the failure occurred instead of simply rerunning the failed command**. 



### Q28. What is your troubleshooting approach when Terraform apply fails?

**Answer:**

If terraform apply fails, I first check the **exact error message** and identify the **resource that failed**.

Then I verify the relevant areas:

```
Apply Failure → Exact Error → Failed Resource → IAM / Configuration / Dependencies
```

I correct the underlying issue and then run **terraform plan again** to verify that the expected changes are still correct.

After reviewing the plan, I proceed with:

```
terraform apply → Verify Resource
```

I always understand the failure and its root cause **before retrying the operation**. I would not blindly rerun apply. 


### Q29. explain your Terraform experience interview?

**Answer:**

I use Terraform for **consistent and repeatable OCI infrastructure provisioning**.

For a Compute Instance, I maintain the Terraform configuration, configure the OCI provider with the appropriate authentication method, run 
terraform init, review the changes using terraform plan, and then run terraform apply.

After provisioning, I verify the Compute Instance and related resources in OCI.

When infrastructure needs to be managed through OCI, I use **Resource Manager**, where the Terraform configuration is maintained as a Stack and managed through **Plan and Apply jobs**.

### Q30. Your Terraform plan is successful, but Apply fails while creating a Compute Instance. What will you do?

**Answer:**

First, I would check the **exact error returned during the Apply operation** and identify the failed resource.

Then I would verify whether the issue is related to:

```
IAM Permission → Compartment Access → Network Configuration → Resource Configuration → Dependencies → OCI-Specific Error
```

I would correct the underlying issue rather than blindly rerunning Apply.


After making the correction, I would run **terraform plan again**, verify that the expected changes are shown, and then proceed with terraform apply.

### Q31. Your Resource Manager Plan job is successful, but Apply is failing. How will you troubleshoot?

**Answer:**

Since the Plan job is successful, I know the configuration has passed the **planning stage**.

I would focus on the actual provisioning failure by checking:

```
Apply Job Output → Failed Resource → IAM Permissions → Resource Configuration → Dependencies → OCI Error
```

After correcting the issue, I would validate the Stack again and rerun the Apply job.


### Q32. Terraform says authentication failed. What will you check?

**Answer:**

I would first check the OCI provider authentication configuration.

For API Key authentication, I would verify:

```
Tenancy OCID → User OCID → Fingerprint → Private Key Path → Region
```

I would also verify that the **public key registered in OCI matches the private key being used by Terraform**.

After correcting the authentication issue, I would rerun the Terraform plan.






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


## Interview Questions

**How do you provision an OCI Compute Instance using Terraform?**

I define the Compute configuration in Terraform, configure the OCI provider authentication, run terraform init, review the changes using terraform 
plan, and then use terraform apply to provision the instance. After the apply completes, I verify the resource in OCI.

**What is the difference between Terraform CLI and Resource Manager?**

With **Terraform CLI**, Terraform is executed from an environment such as a local machine or CI/CD system.

With **OCI Resource Manager**, Terraform configurations are managed and executed as **stacks and jobs within OCI.**

**Why do you run terraform plan before terraform apply?**

terraform plan allows me to review the changes Terraform intends to make before actually modifying the infrastructure. This helps identify unintended resource creation, modification, or deletion before applying the configuration.

**What authentication do you use when Terraform runs from a local machine?**

For a local environment, **API Key authentication** can be used. The OCI provider uses the tenancy OCID, user OCID, fingerprint, private key path, and region.

**How would you avoid storing API keys when Terraform runs from an OCI Compute Instance?**

I would use **Instance Principal** authentication. The Compute Instance can be placed in a Dynamic Group and the required IAM policies can be assigned to that Dynamic Group. Terraform can then authenticate using the instance identity.

**What happens during terraform init?**

Terraform initializes the working directory and downloads the required provider plugins based on the configuration.

**What happens during terraform apply?**

Terraform uses the configuration and approved execution plan to create or modify the infrastructure in OCI.

**Can you use Resource Manager without running Terraform locally?**

Yes. Terraform configuration can be managed and executed through **OCI Resource Manager**, where Plan and Apply operations are performed as Resource Manager jobs.

## Interview-Ready Explanation

In our OCI environment, we use Terraform for consistent and repeatable infrastructure provisioning. For example, when provisioning a Compute 
Instance, I define or maintain the Terraform configuration and configure the OCI provider with the appropriate authentication method. I first run terraform init, then terraform plan to review the changes, and after validation I run terraform apply. Once the provisioning is completed, I verify the resource in OCI.
When Terraform needs to be managed through OCI, we can use Resource Manager. The Terraform configuration is maintained as a Stack, then we run a Plan job, review the output, and run an Apply job. This provides a controlled way to provision and manage infrastructure through OCI.


## Terraform and Resource Manager Troubleshooting

### 1. terraform init Fails

**Problem**

When I run:

```
terraform init
```

Terraform fails during initialization.

**What I Check**

I first check the error message and verify:

```
•	Terraform configuration syntax

•	OCI provider configuration

•	Provider availability

•	Terraform version

•	Provider/plugin initialization
```

If the issue is related to the local Terraform working directory or provider initialization, I reinitialize the Terraform environment after correcting the configuration.

**Interview Explanation**

“If terraform init fails, I first check the exact error because init failures are generally related to Terraform configuration, provider initialization, version compatibility or the local Terraform working directory. I correct the underlying issue and run init again before proceeding to plan.”

### 2. OCI Authentication Failure

**Problem**

Terraform cannot authenticate with OCI and terraform plan or terraform apply fails with an authentication or authorization-related error.

**What I Check**

For **API Key authentication**, I verify:

```
•	tenancy_ocid

•	user_ocid

•	fingerprint

•	private_key_path

•	OCI region

•	API signing key configuration
```

The provider configuration must contain the correct authentication details.

I also verify that the API key configured in OCI corresponds to the private key being referenced by Terraform.

**Resolution**

I correct the provider configuration or API key details and run the Terraform command again.

**Interview Explanation**

“If Terraform cannot authenticate with OCI, I first check the OCI provider configuration. I verify the tenancy OCID, user OCID, fingerprint, private key path and region. I also verify that the public key uploaded to OCI corresponds to the private key referenced by Terraform. Once authentication is corrected, I rerun the plan.”


### 3. terraform plan Fails

**Problem**

terraform init succeeds, but:

```
terraform plan

fails.
```

**What I Check**

I check the Terraform error and verify:

```
•	Terraform configuration

•	Required variables

•	Resource configuration

•	Provider authentication

•	IAM permissions

•	Resource dependencies
```

**Resolution**


I correct the specific configuration or permission issue identified in the error and run:

```
terraform plan

again.
```

**Interview Explanation**

“If init succeeds but plan fails, I focus on the configuration and validation stage. I check the Terraform error, variables, provider 
authentication, IAM permissions and resource dependencies. I correct the issue and rerun the plan until I get the expected execution plan.”


### 4. terraform apply Fails

**Problem**

The plan is successful, but resource creation fails during:

```
terraform apply
```

**What I Check**

I check the resource-specific error and verify:

```
•	IAM authorization

•	Compartment access

•	Resource configuration

•	Required network configuration

•	Resource dependencies

•	Region and availability requirements
```

**Resolution**

I fix the underlying OCI configuration or permission issue and rerun the Terraform operation.

I do not blindly rerun apply without understanding the failure.

**Interview Explanation**

“If the plan succeeds but apply fails, I check the specific resource error returned by OCI. I verify IAM permissions, compartment access, resource configuration and dependencies. After correcting the issue, I review the plan again and then proceed with the apply.”


### 5. Insufficient Permissions

**Problem**

Terraform reaches OCI successfully but receives an authorization or permission error while creating a resource.

**What I Check**

I verify:

```
•	Which user or identity is executing Terraform

•	Which compartment the resource is being created in

•	Required IAM policies

•	Whether the identity has permission to manage the required resource
```

**Resolution**

I coordinate with the IAM/Cloud administration team if required and ensure the required policy is available for the Terraform execution identity.


**Interview Explanation**

“If authentication is successful but Terraform receives an authorization error, I differentiate authentication from authorization. I verify the 
execution identity, target compartment and required IAM policies. Once the required permission is provided, I rerun the plan and apply.”



### 6. Wrong Region Configuration

**Problem**

Terraform is authenticated successfully, but the resource is being created in the wrong region or the expected resource cannot be found.

**What I Check**

I verify the region configured in the OCI provider.

**For example:**

```
region = "us-phoenix-1"
```

The provider region must match the OCI region where the infrastructure is expected to be managed.

**Interview Explanation**

“If Terraform is working against the wrong OCI region, I first verify the provider region. A valid authentication configuration can still operate against an unintended region, so I always verify the region before provisioning.”


### 7. Resource Manager Plan Job Fails

**Problem**


A Stack is created in OCI Resource Manager, but the **Plan job fails.**

**What I Check**

I check:

```
•	Stack configuration

•	Terraform variables

•	Provider configuration

•	IAM permissions

•	Terraform configuration

•	Plan job logs
```

The Resource Manager Plan job is used to evaluate the Terraform configuration and show the resources that would be created without actually 
provisioning them.

**Resolution**

I identify the failure from the Plan job output, correct the configuration or permission issue, and run the Plan job again.

**Interview Explanation**

“If a Resource Manager Plan job fails, I first review the job output and identify whether the issue is related to Terraform configuration, 
variables, authentication or IAM permissions. After correcting the issue, I rerun the Plan job before proceeding to Apply.”


### 8. Resource Manager Apply Job Fails

**Problem**

The Plan job succeeds, but the **Apply job fails.**

**What I Check**

I check the Apply job output and identify the resource that failed.

Then I verify:

```
•	IAM permissions

•	Resource configuration

•	Dependencies

•	Compartment

•	Network configuration

•	Any OCI-specific error returned by the failed resource
```

**Resolution**

I correct the underlying issue and then review the stack state and job output before attempting another Apply.

**Interview Explanation**

“If the Plan succeeds but Apply fails, I know the Terraform configuration has passed the planning stage, so I focus on the actual resource 
provisioning error. I check the Apply job logs, identify the failed resource, verify permissions and resource dependencies, correct the issue and then retry the deployment.”


### 9. Terraform Wants to Create a Resource That Already Exists

**Problem**

A Compute Instance or another OCI resource already exists, but Terraform attempts to create it again.

**What I Check**

I first determine whether the existing resource was created:

```
•	Manually from OCI Console

•	By another Terraform configuration

•	By another stack

•	By the current Terraform configuration but not correctly represented in state
```

**Resolution**

I do not immediately run apply.

I first determine the ownership and Terraform state of the existing resource and then decide the appropriate state/configuration action.

**Interview Explanation**

“If Terraform tries to create a resource that already exists, I first check whether the resource is already managed by the current Terraform state. I don't blindly apply the configuration because that could create an unexpected duplicate or cause a conflict. I identify the resource ownership and state before proceeding.”


### 10. Terraform Plan Shows Unexpected Changes

**Problem**

terraform plan shows that Terraform wants to modify or recreate a resource even though I was not expecting that change.

**What I Check**

I review the plan carefully and check:

```
•	Which resource is changing

•	Which attribute is changing

•	Whether the change forces resource replacement

•	Whether the Terraform configuration was modified

•	Whether the actual OCI resource configuration differs from the Terraform state/configuration
```

**Resolution**

I identify why Terraform is proposing the change before running apply.

**Interview Explanation**

“If Terraform plan shows an unexpected change, I don't approve it immediately. I review which resource and attribute are changing and determine whether the change is an update or replacement. I compare the Terraform configuration with the current infrastructure and state before proceeding.”


### 11. Private Key Error

**Problem**

Terraform cannot authenticate because it cannot access or use the configured private key.

**What I Check**

I verify:

```
•	Private key file exists

•	private_key_path is correct

•	File path is accessible to the Terraform process

•	The key corresponds to the public key registered in OCI

•	The key file has the required permissions
```

The OCI provider uses the configured private key path for APIKey authentication.

**Interview Explanation**

“If Terraform reports a private key issue, I verify that the key file exists at the configured path and that the provider is referencing the 
correct key. I also verify that the corresponding public key is registered for the OCI user.”



### 12. Resource Manager Stack Is Not Working as Expected

**Problem**

The Stack exists, but the expected infrastructure is not being provisioned.

**What I Check**

I verify:

```
1.	Stack status

2.	Terraform configuration

3.	Stack variables

4.	Plan job output

5.	Apply job output

6.	OCI resource status
```

The Stack configuration and variables should be reviewed before provisioning.

**Interview Explanation**

“If a Resource Manager stack is not provisioning the expected resources, I first check the stack configuration and variables. Then I review the 
Plan and Apply job outputs to identify whether the issue is in Terraform configuration, permissions or the OCI resource itself.”


### 13. Practical Troubleshooting Flow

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

## Interview Scenario

**Question:**

“Your Terraform plan is successful, but Terraform apply fails while creating a Compute Instance. What will you do?”

**Answer:**

“First, I will check the exact error returned during the apply operation and identify whether the failure is related to IAM permission, compartment access, network configuration, resource configuration or another OCI-specific issue. I will check the failed resource and its dependencies rather than rerunning apply blindly. After correcting the issue, I will run terraform plan again to verify the expected changes and then proceed with terraform apply.”


**Question:**

“Your Resource Manager Plan job is successful, but Apply is failing. How will you troubleshoot?”

**Answer:**

“Since the Plan job is successful, I know the configuration passed the planning stage. I will focus on the actual provisioning failure. I will open the Apply job output, identify the resource that failed and check the corresponding IAM permissions, resource configuration, dependencies and OCI error message. After correcting the issue, I will validate the stack again and rerun the Apply job.”



**Question:**

“Terraform says authentication failed. What will you check?”

**Answer:**

“I will first check the OCI provider authentication configuration. For APIKey authentication, I will verify the tenancy OCID, user OCID, fingerprint, private key path and region. I will also verify that the public key registered in OCI corresponds to the private key being used by Terraform. After correcting the authentication issue, I will rerun the Terraform plan.”



# Creating OCI VCN with Subnet, Security List and Route Table Using Terraform

## Objective

In an OCI environment, I use Terraform to provision a **VCN along with a Private Subnet, Security List and Route Table.**
The configuration is designed using a **reusable Terraform network module**, so the same network configuration can be reused for different environments with different CIDR blocks and security rules.

## Terraform Structure

```
terraform_network/
│
├── terraform_network_template/
│   ├── main.tf
│   └── variable.tf
│
└── network/
    ├── provider.tf
    ├── network.tf
    ├── variables.tf
    └── terraform.tfvars
```

The **terraform_network_template** contains the reusable network resources.

The network directory is the root configuration that provides environment-specific values to the module.


### 1. Create the VCN Configuration

The VCN is configured with:

```
•	VCN name

•	CIDR block

•	DNS label

•	IPv6 configuration

•	Compartment
```

Example:

```
resource oci_core_vcn this {
  compartment_id = var.compartment_ocid
  cidr_blocks    = [var.vcn_cidr]
  display_name   = var.vcn_name
  dns_label      = var.dns_label
}
```

The VCN CIDR is passed as a variable so that the same module can be reused with different network ranges.

### 2. Create the Security List

The Security List is configured inside the reusable network module.

The Security List contains the required **ingress and egress rules.**

The rules are maintained as variables instead of hardcoding every rule directly in the resource.


### 3. Configure Dynamic Security List Rules

For multiple security rules, I use dynamic configuration.

Example:

```
dynamic ingress_security_rules {
  for_each = var.ingress_rules

  content {
    protocol    = ingress_security_rules.value.protocol
    source      = ingress_security_rules.value.source
    description = ingress_security_rules.value.description
  }
}
```

This allows the same module to support different security rules without modifying the module itself.


### 4. Create the Route Table

The Route Table is created as part of the network configuration.

Example:

```
resource oci_core_route_table this {
  compartment_id = var.compartment_ocid
  vcn_id         = oci_core_vcn.this.id
  display_name   = var.route_table_name
}
```

The route configuration is kept as an input so that routes can be added according to the environment requirement.


### 5. Create the Private Subnet

The subnet is created inside the VCN using the required CIDR.

The subnet is associated with:

```
•	VCN

•	Route Table

•	Security List
```

Example:

```
resource oci_core_subnet this {
  for_each = var.subnets

  compartment_id = var.compartment_ocid
  vcn_id         = oci_core_vcn.this.id
  cidr_block     = each.value.cidr_block
  display_name   = each.value.display_name

  route_table_id = oci_core_route_table.this.id
}
```

The use of for_each allows additional subnets to be added through configuration without duplicating the subnet resource.


### 6. Configure Network Variables

The root module receives environment-specific configuration through variables.

Typical values include:

```
compartment_ocid

vcn_name

vcn_cidr

dns_label


route_table_name

ingress_rules

egress_rules

subnets
```

The actual values are maintained in **terraform.tfvars**, keeping environment-specific configuration separate from the reusable module.

### 7. Initialize Terraform

From the network directory:

```
terraform init
```

This initializes the Terraform working directory and downloads the required provider and module dependencies.


### 8. Review the Terraform Plan

Run:

```
terraform plan
```

I verify that Terraform is going to create the expected:

```
•	VCN

•	Security List

•	Route Table

•	Private Subnet
```

I also verify the CIDR blocks and security rules before proceeding.


### 9. Apply the Configuration

Run:

```
terraform apply
```

Review the proposed changes and confirm:

```
yes
```

Terraform then provisions the configured network resources.

### 10. Verify in OCI Console

After successful deployment, I verify: **Networking → Virtual Cloud Networks**


I check:

```
•	VCN

•	CIDR block

•	Subnet

•	Subnet CIDR

•	Route Table association

•	Security List association

•	Security rules
```

The subnet should be associated with the intended Route Table and Security List.


## Real-Time Troubleshooting

### 1. VCN Creation Fails

**What I Check**

```
•	Compartment OCID

•	VCN CIDR

•	VCN name

•	Terraform provider configuration

•	IAM permissions
```

**Resolution**

I correct the invalid configuration or permission issue and run:

```
terraform plan
```

again before applying.

**Interview Explanation**

If VCN creation fails, I first check the OCI error and verify the compartment, CIDR, provider authentication and IAM permissions. After correcting 
the root cause, I run the plan again and validate the expected changes.


### 2. Subnet Creation Fails

**What I Check**

```
•	Subnet CIDR

•	VCN CIDR

•	Whether the subnet CIDR falls within the VCN CIDR

•	Compartment

•	Route Table

•	Security List configuration
```

**Possible Root Cause**

An incorrect or overlapping subnet CIDR.

**Resolution**

I correct the subnet configuration and run:

```
terraform plan

again.
```

**Interview Explanation**

For a subnet creation failure, I first verify the subnet CIDR against the VCN CIDR and then check the associated Route Table, Security List and compartment configuration.


### 3. Subnet Cannot Reach the Required Destination

**What I Check**

```
I verify the subnet's:

Subnet
   ↓
Route Table
   ↓
Next Hop
```

I check whether the required route exists and whether the subnet is associated with the correct Route Table.

**Interview Explanation**

For subnet connectivity issues, I first verify the subnet's Route Table association and then check whether the required destination route and next 
hop are configured correctly.


### 4. Security Rule Is Not Working

**Problem**

Traffic to the subnet is being blocked.

**What I Check**

```
•	Ingress rule

•	Source CIDR

•	Protocol

•	Destination port

•	Security List association

•	Whether the expected rule is present in OCI
```

For outbound traffic, I also check the egress rules.

**Interview Explanation**

For a security rule issue, I verify the source CIDR, protocol and destination port and confirm that the Security List is actually associated with 
the affected subnet.


### 5. Route Table Is Not Taking Effect

**Problem**

The route exists but traffic is not following the expected path.

**What I Check**

```
1.	Correct Route Table

2.	Route rule

3.	Destination CIDR

4.	Next-hop target

5.	Subnet association
```

**Possible Root Cause**

The subnet may be associated with a different Route Table than the one being modified.

**Resolution**

I associate the subnet with the correct Route Table or correct the route configuration.

**Interview Explanation**

If a route is not taking effect, I first verify which Route Table is actually associated with the subnet. Then I validate the destination CIDR and next-hop configuration.

### 6. Security List Rules Are Not Created as Expected

**Problem**

Terraform does not create the expected number of security rules.

**What I Check**

I verify the variable containing the security rules and the dynamic block configuration.

I trace the configuration:

```
terraform.tfvars
        ↓
variables.tf
        ↓
dynamic rule
        ↓
Security List
```

**Resolution**

I correct the input structure or attribute names and run:

```
terraform plan

again.
```

### 7. Terraform Shows Unexpected Changes

**Problem**

terraform plan shows modifications that were not expected.

**What I Check**

I compare:

```
•	Terraform configuration

•	terraform.tfvars

•	Terraform state

•	Current OCI configuration
```

I identify exactly which resource or attribute Terraform wants to change before approving the apply.

**Interview Explanation**

I never approve an unexpected Terraform plan directly. I first compare the configuration, state and actual OCI resource to understand why Terraform is proposing the change.


### 8. for_each Creates Unexpected Subnets

**Problem**

Terraform creates more or fewer subnets than expected.

**What I Check**

I verify the subnets map in the input variables.

Each entry represents one subnet configuration.

Example:

```
subnets = {
  subnet1 = {
    cidr_block   = 10.0.1.0/25
    display_name = private-subnet
  }
}
```

**Interview Explanation**

Because the subnet resource uses **for_each,** each entry in the subnet map represents one subnet. If the number is unexpected, I first check the 
input map and its entries.


### 9. Terraform Apply Fails After Successful Plan

**What I Check**

I review the actual OCI error and identify whether the issue is related to:

```
•	IAM

•	CIDR configuration

•	Resource dependency

•	Security configuration

•	Route configuration
```

I correct the root cause and run:

```
terraform plan
```

again before applying.

**Interview Explanation**

A successful plan does not guarantee that OCI provisioning will succeed. If apply fails, I use the actual OCI error to identify the resource-level 
issue, correct it and validate the plan again.


## Production Troubleshooting Flow

```
Network Connectivity Issue
          ↓
Check Affected Subnet
          ↓
Verify Route Table Association
          ↓
Verify Route Rule
          ↓
Verify Security List Association
          ↓
Check Ingress / Egress Rules
          ↓
Check VCN / Subnet CIDRs
          ↓
Correct Configuration
          ↓
terraform plan
          ↓
terraform apply
          ↓
Verify Connectivity
```


## Interview Questions

**Why did you use a reusable network module?**

To maintain a common network configuration and reuse it across environments. Environment-specific values such as CIDRs, subnet configuration and security rules are passed as variables.

**Why use for_each for subnets?**

It allows us to create multiple subnets from a single resource definition. Each entry in the subnet map represents one subnet.

**Why use dynamic blocks for Security List rules?**

Because security rules can vary between environments. Using dynamic configuration allows us to pass different rule sets without modifying the reusable module.

**How do you troubleshoot a subnet connectivity issue?**

I first verify the subnet's Route Table association, then check the required route and next hop. After that I verify the Security List association 
and ingress or egress rules.

**What do you verify before terraform apply?**


I review the plan, verify the VCN and subnet CIDRs, route configuration, security rules and resource associations. Only after confirming the expected changes do I proceed with apply.


## Interview Scenarios

### Scenario 1: Subnet Cannot Communicate With Another Network

**Interviewer:** You created the subnet but the application cannot communicate with another network. What will you check?

First I check which Route Table is associated with the subnet. Then I verify whether the required destination route and next hop are present. 
After that I check the Security List association and the required ingress and egress rules.


### Scenario 2: Route Exists but Traffic Is Still Failing

**Interviewer:** The route exists but traffic is still failing. What will you check?

I verify that the route is in the Route Table actually associated with the subnet. Then I check the destination CIDR, next hop and security rules. If the basic configuration looks correct, I continue with detailed connectivity troubleshooting.

### Scenario 3: Why Use a Modular Network Configuration?

**Interviewer:** Why keep the network configuration modular?

It avoids duplicating VCN, subnet, Route Table and Security List resource definitions. We can reuse the same network module and provide different environment-specific values through variables.

## Interview-Ready Explanation

In our OCI environment, I use Terraform with a reusable network module to provision the VCN and its associated networking components such as 
Security List, Route Table and Private Subnet. The common resource configuration is maintained in the network module, while environment-specific values such as VCN CIDR, subnet CIDR and security rules are passed through variables.

For multiple subnet configurations, I use for_each, and for variable security rules I use dynamic configuration. Before deployment, I run terraform init and terraform plan and carefully verify the CIDR ranges, route configuration, security rules and resource associations. After that 
I run terraform apply and verify the resources from the OCI Console.

For troubleshooting, if a subnet cannot communicate with a destination, I first check the subnet's Route Table association, then the destination route and next hop, followed by Security List association and ingress or egress rules. If Terraform itself shows an unexpected change, I compare the Terraform configuration, state and actual OCI resources before making any change.


# Subnet Migration in OCI

## What is Subnet Migration?

**Subnet Migration** means moving a Compute Instance from one subnet to another subnet within the **same VCN.**


OCI does not allow directly changing the subnet of an existing **primary VNIC**. The source file describes two approaches:

```
•	Secondary VNIC method – Recommended 

•	Recreate the instance – Downtime method 
```

## Why Do We Perform Subnet Migration?

•	**Network Segmentation** – Move workloads from public to private subnet. 

•	**IP Address Reorganization** – Move workloads when the current subnet has insufficient IP capacity. 

•	**Security Compliance** – Move workloads to a subnet with stricter Security Lists or NSGs. 

•	**Environment Separation** – Separate Production, UAT, and Development workloads. 

•	**Application Migration** – Move an application to a new network architecture without changing the VCN. 

### Prerequisites

**OCI Access**

```
•	OCI Console access 

•	Required IAM permissions 
```

**Instance**

```
•	Instance should be Running 

•	SSH/RDP access should be available 

•	Boot Volume Backup or Instance Backup should be available 
```

**Network**

```
•	Source and destination subnets already created 

•	Both subnets should be in the same VCN for the VNIC method 

•	Destination subnet should have available IP addresses 

•	Route Tables configured 

•	Security Lists configured 

•	NSGs configured if applicable 
```

**Application**

```
•	Application owner approval for production 

•	Maintenance window if downtime is expected 

•	Application dependencies documented 
```


### Pre-Checks

**Before migration, I verify:**

```
Instance State → Running

Hostname → Correct

Current Private IP → Recorded

Backup → Available

Source and Destination Subnet → Same VCN

Destination IP Capacity → Available

Route Table → Verified

Security List / NSG → Verified

SSH/RDP → Working

Application Ports → Working
```

I also check dependencies such as **Load Balancer backend configuration, DNS records, monitoring alerts, and application dependencies.** 

## Method 1 – Secondary VNIC

This is the **recommended method** in the provided material. 

### Step 1

Go to: **OCI Console → Compute → Instances → Select Instance**

### Step 2

Go to: **Attached VNICs → Create VNIC**

### Step 3

**Select:**

```
Destination Subnet

Private IP Assignment

NSG, if required
```

Click **Create VNIC.** 

### Step 4

**Login to the instance and verify the new interface:**

```
ip addr

or

ifconfig
```

### Step 5

Update the required **application or network configuration** to use the new IP address.

### Step 6

**Validate connectivity:**

```
ping <target-ip>

telnet <target-ip> <port>

curl http://<target-ip>
```

### Step 7


After successful validation, **detach/delete the old VNIC.**

Traffic will then use the **new subnet/VNIC.**

## Method 2 – Recreate Instance

This method involves **downtime.**

### Step 1

Stop the instance.

### Step 2

Detach the **Boot Volume.**

### Step 3

Launch a **new instance.**

### Step 4

**Select:**

```
Existing Boot Volume

New Subnet
```

### Step 5

Start the new instance.

### Step 6

**Validate:**

```
Network Connectivity

Application Functionality

User Access 
```

**Working Flow**

```
Existing Instance
↓
Pre-Checks
↓
Create Secondary VNIC in Target Subnet
↓
Verify New IP / Interface
↓
Update Application or Network Configuration
↓
Test Connectivity
↓
Validate Application
↓
Remove Old VNIC
↓
Traffic Uses New Subnet
```

## Post-Checks

**Verify the new IP:**

```
ip addr
```

**Verify routing:**

```
ip route
```

**Test connectivity:**

```
ping <destination-ip>

telnet <destination-ip> <port>

curl http://<application>
```

**In OCI, verify:**

```
•	Route Table Association 

•	Security List Rules 

•	NSG Rules 

•	VNIC Attachment 

•	Public IP, if required 
```

**For the application, verify:**

```
•	Application service 

•	User access 

•	Load Balancer health checks 

•	Monitoring alerts 
```


## Interview Questions & Scenario 

### Q1. What is Subnet Migration in OCI?

**Answer:**

Subnet Migration means moving a **Compute Instance from one subnet to another subnet within the same VCN**.
OCI does not allow directly changing the subnet of an existing **primary VNIC**, so a different approach is required.


### Q2. Why do we perform Subnet Migration?

**Answer:**

**Common reasons include:**

•	**Network Segmentation** – Move workloads from public to private subnet.

•	**IP Address Reorganization** – Move workloads when the current subnet has insufficient IP capacity.

•	**Security Compliance** – Move workloads to a subnet with stricter Security Lists or NSGs.

•	**Environment Separation** – Separate Production, UAT, and Development workloads.

•	**Application Migration** – Move an application to a new network architecture without changing the VCN.

### Q3. What are the methods available for Subnet Migration?

**Answer:**

The two approaches are:

```
1. Secondary VNIC Method → Recommended

2. Recreate Instance → Downtime Method
```

The Secondary VNIC method is recommended in the provided approach because it avoids the downtime associated with recreating the instance.

### Q4. What are the important prerequisites for Subnet Migration?

**Answer:**

Before starting Subnet Migration, I would verify that I have the required **OCI access and IAM permissions**, the instance is in the required 
state, and a **backup is available**.

I would also verify that the **source and destination subnets are already created**, both subnets are in the **same VCN** for the VNIC migration method, and the destination subnet has sufficient **available IP capacity**.

Then I would verify the network configuration: **Route Table → Security List → NSG**

Finally, I would check the **application dependencies**, including any required approvals and maintenance considerations for production workloads.

The overall prerequisite flow is:

```
OCI Access → Instance State → Backup → Source/Destination Subnets → IP Capacity → Route Table → Security List → NSG → Application Dependencies
```

### Q5. What pre-checks would you perform before Subnet Migration?

**Answer:**

Before starting the migration, I would verify the **instance state, hostname, current private IP, and backup availability**.

Then I would confirm that the **source and destination subnets are in the same VCN** and that the destination subnet has sufficient **available IP 
capacity**.

I would also verify the existing **Route Table, Security List/NSG, SSH/RDP connectivity, and application ports**.

Finally, I would check application dependencies such as **Load Balancer backend configuration, DNS records, monitoring alerts, and other 
application dependencies**.

The pre-check flow is:

```
Instance State → Hostname → Current Private IP → Backup → Same VCN → Destination IP Capacity → Route Table → Security List/NSG → SSH/RDP → Application Ports → Application Dependencies
```

This ensures that the **instance, network, connectivity, and application dependencies are validated before starting the migration**. 


### Q6. How would you perform Subnet Migration using the Secondary VNIC method?

**Answer:**

I would use the **Secondary VNIC method**, which is the recommended approach in the document.

First, I would select the **existing Compute Instance** and create a **Secondary VNIC**. While creating the VNIC, I would select the **destination 
subnet**, assign the required private IP, and configure the **NSG** if required.

After creating the VNIC, I would log in to the instance and verify the **new network interface and IP address**. Then I would update the required 
**application or network configuration** to use the new IP.

Next, I would validate the new connectivity using appropriate tests such as **Ping, Telnet, or Curl**, and verify that the application is working 
correctly.


Only after successful validation would I **detach/delete the old VNIC**, so that traffic uses the new subnet/VNIC.

The complete flow is:

```
Existing Instance → Create Secondary VNIC → Destination Subnet → Private IP → NSG → Verify New Interface → Update Application/Network Configuration → Test Connectivity → Validate Application → Remove Old VNIC
```

### Q7. How would you verify the new VNIC after creating it?

**Answer:**

I would log in to the instance and verify the new interface using:

```
ip addr

or:

ifconfig
```

Then I would verify the new IP address and update the required application or network configuration.


### Q8. How would you validate connectivity after Subnet Migration?

**Answer:**

I would test:

```
ping <target-ip>

telnet <target-ip> <port>

curl http://<target-ip>
```

**I would also verify the Route Table, Security List, NSG, VNIC attachment, and Public IP if required.**

### Q9. Why is the Secondary VNIC method recommended for Subnet Migration?

**Answer:**

The Secondary VNIC method allows me to attach a VNIC from the **destination subnet** to the existing instance.

I can validate the new network path and application before removing the old VNIC. This provides a controlled migration approach without using the 
instance recreation method that involves downtime.

### Q10. What is the difference between Secondary VNIC migration and Instance Recreation?

**Answer:**

**Secondary VNIC Method →** Recommended approach where a new VNIC is created in the destination subnet and validated before removing the old VNIC.

**Instance Recreation →** Stop the instance, detach the Boot Volume, launch a new instance using the existing Boot Volume and select the new 
subnet. This method involves downtime.

### Q11. What happens to the existing network configuration during Subnet Migration?

**Answer:**

The new VNIC has its own **network configuration**, including the destination subnet and required IP/NSG configuration.

I would separately verify the **Route Table, Security List, NSG, VNIC attachment, and IP configuration** before removing the old VNIC.

### Q12. Scenario: Public Subnet to Private Subnet

**Question:**

A production application is currently running in a Public Subnet, but security requirements state that it must be moved to a Private Subnet. How 
would you handle it?

**Answer:**

I would first perform the required **pre-checks and backup**.

Since OCI does not allow directly changing the subnet of the existing primary VNIC, I would use the **Secondary VNIC method**.

I would create a VNIC in the target private subnet, configure the required **Route Table, Security List, and NSG**, validate connectivity and 
application functionality, and then remove the old VNIC after successful validation.



### Q13. Scenario: Subnet IP Exhaustion

**Question:**

The current subnet is running out of available IP addresses and the workload needs to move to another subnet. What would you do?

**Answer:**

I would first verify that the destination subnet has sufficient **IP capacity**.

Then I would configure the new VNIC in the target subnet, validate the **network connectivity and application**, and remove the old VNIC only 
after successful validation.



### Q14. Scenario: New VNIC Cannot Be Created

**Question:**

You are trying to create a new VNIC in the destination subnet, but the operation fails. What would you check?

**Answer:**

I would troubleshoot the VNIC creation issue by checking the **destination subnet configuration, available IP capacity, IAM permissions, and NSG 
configuration**.

I would verify:

```
Destination Subnet → Available IP Capacity → IAM Permissions → NSG Configuration
```

After verifying these areas and correcting any issue found, I would retry the VNIC creation.



### Q15. Scenario: New IP Is Assigned but Application Is Not Working

**Question:**

The new VNIC and IP are successfully assigned, but the application is not working. How would you troubleshoot it?

**Answer:**

I would first verify whether the application is correctly **bound to or configured for the new IP address**.

Then I would check the complete connectivity and application path:

```
Application Binding → Network Configuration → Route Table → Security List → NSG → Application Ports
```

I would verify that the application is using the **new IP**, the required route is available, the **Security List/NSG rules** allow the required 
traffic, and the required **application port** is accessible.

This helps me identify whether the issue is with the **application binding, network configuration, security rules, or application port**. 



### Q16. Scenario: Connectivity Fails After Migration

**Question:**

The new VNIC was created successfully, but connectivity fails after the migration. What would you check?

**Answer:**

I would verify the complete network configuration of the new VNIC and identify where the connectivity path is failing.

I would check:

```
New VNIC → IP Address → Route Table Association → Security List → NSG
```

I would verify that the new VNIC is correctly attached, the expected IP address is assigned, the correct Route Table is associated, and the 
required **Security List and NSG rules** are configured.

I would identify and correct the network configuration that is preventing connectivity **before removing or changing the old VNIC**.



### Q17. Scenario: Instance Has Connectivity but Application Is Unreachable

**Question:**

The instance has network connectivity after migration, but the application is still unreachable. What would you check?

**Answer:**

If the instance has network connectivity but the application is unreachable, I would move my troubleshooting from the **network layer to the 
application layer**.

I would verify whether the application is using the **new IP address** and whether the application service is running.

Then I would check application dependencies such as:

Application → New IP → Application Service → Load Balancer → DNS

I would verify that the required **Load Balancer backend configuration and DNS records** have been updated for the new IP.

This helps identify whether the issue is related to the **application service, new IP configuration, Load Balancer, or DNS dependency**. 


### Q18. Scenario: Load Balancer Health Check Fails

**Question:**

After Subnet Migration, the Load Balancer health check is failing. What would you check?

**Answer:**

I would verify the complete path between the **Load Balancer and the migrated backend instance**.

I would check:

Load Balancer Backend Configuration → New IP/VNIC → Required Port → Security List/NSG → Application Service

First, I would confirm that the Load Balancer backend is pointing to the **new IP/VNIC**. Then I would verify that the required application port 
is allowed through the **Security List/NSG** and that the application service is running and accepting connections.

This helps me identify whether the health check failure is related to the **backend configuration, network access, or application service**. 


### Q19. Can you directly change the subnet of an existing primary VNIC?


**Answer:**

No. OCI does not allow directly changing the subnet of an existing **primary VNIC**.

For migration, I would use the **Secondary VNIC method** or the **Instance Recreation method** depending on the requirement.

### Q20. Does Subnet Migration change the VCN?


**Answer:**

No. In the VNIC migration method, the source and destination subnets are within the same VCN. The objective is to move the workload from one 
subnet to another without changing the VCN.

### Q21. What should you verify before deleting the old VNIC?

**Answer:**

Before deleting the old VNIC, I would first make sure that the **new VNIC and its network path are fully validated**.

I would verify:

New VNIC → New IP → Connectivity → Application → Load Balancer → DNS → Monitoring

I would confirm that the application is working through the **new VNIC/IP**, Load Balancer and DNS dependencies are functioning correctly, and 
there are no unexpected monitoring issues.

Only after successful end-to-end validation would I remove the old VNIC. 

### Q22. What are the important post-checks after Subnet Migration?

**Answer:**

After completing the Subnet Migration, I would perform post-checks to confirm that the **new network configuration and application are working correctly**.

I would verify the **new IP address, routing, connectivity, Route Table association, Security List, NSG, VNIC attachment, and Public IP if 
required**.

Then I would validate the application layer, including **application functionality, Load Balancer health checks, and monitoring alerts**.

The post-check flow is:

```
New IP → Routing → Connectivity → Route Table → Security List → NSG → VNIC → Public IP, if required → Application → Load Balancer Health → Monitoring
```

These checks confirm that both the **network and application are functioning correctly after the migration**. 


### Q23. Explain Subnet Migration in interview?

**Answer:**

Subnet Migration means moving a Compute Instance from one subnet to another subnet within the **same VCN**.

Since OCI does not allow directly changing the subnet of an existing primary VNIC, I would prefer the **Secondary VNIC method**. I would first 
perform the required pre-checks and backup, create a VNIC in the destination subnet, verify the new IP and interface, configure the required 
networking and application settings, test connectivity, validate the application, and then remove the old VNIC.

The key point is to **validate the new path before removing the old VNIC**.




**Quick Revision**



**Subnet Migration →** Move workload to another subnet

**Same VCN →** VNIC Migration Method

**Recommended →** Secondary VNIC

**Downtime Method →** Recreate Instance

**Destination Subnet →** Available IP Required

**Network Checks →** Route Table + Security List + NSG

**Validation →** IP + Route + Connectivity + Application

**Final Step →** Remove Old VNIC after successful validation





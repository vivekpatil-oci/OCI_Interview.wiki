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

## Real-Time Scenario – Public to Private Subnet

### Scenario

A production application is currently running in a **Public Subnet**, but security requirements state that it must be moved to a **Private Subnet.**

**Interview Answer**

I would first perform the required **pre-checks and backup**. Since OCI does not allow directly changing the primary VNIC's subnet, I would use a **secondary VNIC in the target private subnet.** I would configure the required **route table, Security List and NSG**, validate connectivity and application functionality, and then remove the old VNIC after successful validation.

## Real-Time Scenario – Subnet IP Exhaustion

### Scenario

The current subnet is running out of available IP addresses and the workload needs to move to another subnet.

**Interview Answer**

I would verify the destination subnet has sufficient **IP capacity**, configure the new VNIC in the target subnet, validate the application and network connectivity, and then remove the old VNIC after successful validation.

## Troubleshooting

**New VNIC Cannot Be Created**

I check the destination subnet, available IP capacity, required IAM permissions, and NSG configuration.

**New IP is Assigned but Application is Not Working**

I check the application binding, network configuration, route table, Security List, NSG, and required application ports.

**Connectivity Fails After Migration**

I verify the new VNIC, IP address, route table association, Security List, and NSG.

**Instance Has Connectivity but Application is Unreachable**

I check whether the application is using the new IP, whether the service is running, and whether Load Balancer/DNS dependencies have been updated.

**Load Balancer Health Check Fails**

I verify the backend configuration, new IP/VNIC, required port, Security List/NSG rules, and application service.

## Important Interview Point

**The most important point is:**

OCI does not allow directly changing the subnet of an existing primary VNIC.

For migration, the source material recommends the **Secondary VNIC method**, while recreating the instance using the existing Boot Volume is the 
**downtime method.** 

**Quick Revision**



**Subnet Migration →** Move workload to another subnet

**Same VCN →** VNIC Migration Method

**Recommended →** Secondary VNIC

**Downtime Method →** Recreate Instance

**Destination Subnet →** Available IP Required

**Network Checks →** Route Table + Security List + NSG

**Validation →** IP + Route + Connectivity + Application

**Final Step →** Remove Old VNIC after successful validation





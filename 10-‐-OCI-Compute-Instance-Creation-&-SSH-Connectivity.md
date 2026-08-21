# Lab  – OCI Compute Instance Creation & SSH Connectivity

## 1. What is an OCI Compute Instance?

An **OCI Compute Instance** is a virtual compute resource used to run applications and workloads in Oracle Cloud Infrastructure.

A **Compute Instance** consists of compute resources such as **CPU and memory, an operating system image, networking through a VNIC, and storage 
through a boot volume.**

An instance can be deployed in either a **public or private subnet** depending on the application and security requirements.

## 2. Important Instance Components

**Image**

An **image** contains the **operating system** and **initial software configuration** used to create the instance.

**Examples:**

•	Oracle Linux

•	Ubuntu

•	Other supported operating systems

**Shape**

A **shape** defines the compute resources assigned to the instance, such as:

•	OCPU

•	Memory

The shape should be selected according to the workload requirement.

**Availability Domain*

An **Availability Domain** is an isolated data-center location within an OCI region.

The instance is placed in an Availability Domain during creation.

**VNIC**

A **Virtual Network Interface Card** connects the compute instance to the VCN.

The VNIC receives:

•	Private IP

•	Optional Public IP

•	Subnet association

•	Security configuration

**Boot Volume**

The **boot volume** contains the operating system and is used to boot the instance.

**SSH Key Pair**

Linux instances use SSH key-based authentication.

The public key is associated with the instance, while the private key is used by the administrator to authenticate.



## 3. Capacity Types

OCI provides different capacity options depending on workload requirements.

**On-Demand Capacity**


**Standard compute capacity** used for normal workloads.

The instance continues to run as long as the required resources are available and the instance is not stopped or terminated.

**Preemptible Capacity**

**Preemptible capacity** is intended for workloads that can tolerate interruption.

OCI can reclaim the capacity when required.


**Suitable examples:**

•	Testing

•	Batch processing


•	Temporary workloads


**Capacity Reservation**

**Capacity reservation** is used when compute capacity needs to be reserved in advance.

It helps ensure that capacity is available when instances need to be launched.

**Dedicated Host**

A **dedicated host** provides a physical host dedicated to the customer's compute workloads.

It can be used for specific security, compliance, or licensing requirements.

**Compute Cluster**

**Compute clusters** are designed for workloads requiring high-performance, low-latency communication between compute instances.

They are typically used for specialized high-performance workloads.



## 4. Public Subnet vs Private Subnet

**Public Subnet**

A **public subnet** can be used for resources that need public internet connectivity.

For an instance to be reachable from the internet, the complete network path must be configured.

**Typical requirements include:**

•	Public IP

•	Route to Internet Gateway

•	Appropriate Security List/NSG rules

•	OS-level configuration

**Private Subnet**

A **private subnet** is used for resources that should not be directly exposed to the internet.

**Typical examples:**

•	Application servers

•	Database servers

•	Internal services

Administrative access can be provided through a controlled mechanism such as a bastion host or private connectivity.



## 5. Instance Creation – Practical Steps

### Step 1: Open Compute Instances

1.	Log in to the OCI Cloud Console.

2.	Open the **Navigation Menu.**

3.	Select **Compute → Instances.**

4.	Click **Create Instance.**




### Step 2: Configure Basic Information

1.	Enter the **Instance Name.**

**Example:**

My-First-VM

2.	Select the required **Compartment.**

3.	Select the required **Availability Domain.**



### Step 3: Configure Capacity

1.	Open the **Advanced Options** section if required.

2.	Select the required **Capacity Type.**

3.	For a normal workload, select **On-demand capacity.**



### Step 4: Select Image

1.	Under **Image and Shape**, click **Change Image.**

2.	Select the required operating system.

3.	Select the required image version.

4.	Click **Select Image.**

**Example:**

Oracle Linux


### Step 5: Select Shape

1.	Click **Change Shape.**

2.	Select the required shape.

3.	Verify the OCPU and memory configuration.

4.	Click **Select Shape.**



### Step 6: Configure Networking

1.	Select the required **VCN.**

2.	Select the required **Subnet.**

3.	Select the required subnet type according to the design.

4.	If public access is required, select **Assign a public IPv4 address.**

5.	Verify the networking configuration.



### Step 7: Configure SSH Keys

1.	Go to the **SSH Keys** section.

2.	Select **Generate a key pair for me.**

3.	Click **Save Private Key.**

4.	Save the private key securely.

5.	Save the public key if required.

**Important:** Do not upload or commit the private key to GitHub or any other public repository.



### Step 8: Configure Boot Volume

1.	Go to the **Boot Volume** section.

2.	Select **Specify a custom boot volume size and performance setting** if required.

3.	Enter the required boot volume size.

4.	Verify the configuration.



### Step 9: Create Instance

1.	Review the configuration.

2.	Click **Create.**

3.	Wait for the instance provisioning process to complete.

4.	Verify that the instance state changes from **PROVISIONING** to **RUNNING.**



## 6. Instance Validation

After the instance reaches **RUNNING** state:

1.	Open the instance details page.

2.	Verify the instance state.

3.	Open the **Attached VNICs** section.

4.	Verify the VNIC.

5.	Verify the private IP address.

6.	Verify the public IP address if assigned.

7.	Verify the subnet.

8.	Verify the VCN.

9.	Verify the attached boot volume.



## 7. SSH Connectivity Using PuTTY

### Step 1: Convert Private Key to PPK

1.	Open **PuTTY Key Generator.**

2.	Click **Load.**

3.	Select the downloaded private key.

4.	Load the key.

5.	Select **Save private key.**

6.	Save the key in .ppk format.



### Step 2: Configure PuTTY

1.	Open **PuTTY.**

2.	Go to **Session.**

3.	Enter the instance public IP address.

4.	Select **SSH.**

5.	Go to: **Connection → SSH → Auth → Credentials**

6.	Browse and select the .ppk private key.

7.	Click **Open.**

8.	Enter the appropriate Linux username.

9.	Verify that the SSH session is established.



## 8. SSH Connectivity Flow

For a public Linux instance, the basic connectivity path is:

**Client → Public IP → Internet Gateway → VCN → Subnet → Security List/NSG → VNIC → Instance → SSH Service**

For a private instance, direct SSH from the public internet is not normally used.

A controlled access path such as a bastion host can be used.



## 9. SSH Troubleshooting

When an OCI instance is RUNNING but SSH is not working, troubleshoot the issue layer by layer.

### Scenario 1: Connection Timed Out

**Possible Causes**

•	Incorrect IP address

•	Missing route

•	Internet Gateway issue

•	Port 22 not allowed

•	Security List issue

•	NSG issue

•	Network path issue

•	Instance-level issue

**Troubleshooting**

Check in this order:

**Instance → IP → Subnet → Route Table → Internet Gateway → Security List → NSG → Port 22 → OS**



### Scenario 2: Permission Denied (publickey)

**If the error is:**

Permission denied (publickey)

**Check:**

1.	Correct username.

2.	Correct private key.

3.	Correct key pair.

4.	Correct .ppk/private key format.

5.	SSH configuration on the instance.

This is generally an authentication-related issue rather than a basic routing issue.



## 10. Instance Has Public IP but SSH Is Not Working

Do not assume that a public IP automatically means SSH will work.

**Verify:**

**1. Public IP**

Confirm that you are using the correct public IP.

**2. Route Table**

Verify that the subnet route table contains the required route toward the Internet Gateway.

**Example:**

0.0.0.0/0 → Internet Gateway

**3. Security List**

Verify that TCP port 22 is allowed from the required source.

**4. NSG**

If the VNIC is associated with an NSG, verify the NSG ingress rules.

**5. OS-Level SSH**

If network connectivity is working, verify that the SSH service is running on the instance.



## 11. Security List vs NSG During SSH Troubleshooting

When troubleshooting SSH, verify which security controls are actually associated with the instance.

**Security List**

Security Lists are associated with the subnet.

Therefore, the rules can affect resources in that subnet.

**Network Security Group**

NSGs can be associated with specific VNICs.

This provides more granular control over network traffic.

**Interview Point**

If SSH is allowed in the Security List but blocked by an applicable NSG rule, SSH connectivity can still fail.

Therefore, check both where applicable.



## 12. Private Instance SSH Troubleshooting

**Suppose an instance is deployed in a private subnet.**

If an administrator tries to connect directly from the internet, the connection will not work simply because the instance has a private IP.

**Check:**

1.	Instance private IP.

2.	Subnet.

3.	Route table.

4.	Required private connectivity.

5.	Bastion host or approved management path.

6.	Security List.

7.	NSG.

8.	Port 22.

9.	SSH authentication.



## 13. Real-Time Troubleshooting Scenario

### Scenario

**Application team reports:**

"The OCI Linux server is running, but we cannot SSH into it."

**Answer**

I would troubleshoot the issue layer by layer.

First, I would verify that the instance is in the RUNNING state and confirm the correct IP address.

Then I would check whether the instance is deployed in a public or private subnet.

If it is a public instance, I would verify the subnet route table and Internet Gateway configuration.

Next, I would check the Security List and NSG rules for TCP port 22.

If network connectivity is working but authentication fails, I would verify the SSH username and private key.

Finally, if the network configuration is correct, I would check the SSH service and OS-level configuration on the instance.



## 14. Interview Questions and Answers

### Q1. What is an OCI Compute Instance?

An OCI Compute Instance is a virtual compute resource used to run applications and workloads in OCI. It provides compute, operating system, 
networking, and storage resources.



### Q2. What is the difference between Image and Shape?

**Image** defines the operating system and initial software configuration.

**Shape** defines the compute resources such as OCPU and memory.



### Q3. What is the purpose of a VNIC?

A VNIC provides network connectivity to the compute instance.

It is associated with a subnet and can have private and, when required, public IP addressing.



### Q4. What is the difference between a public and private subnet?

A public subnet is used for resources that require a route toward the internet.

A private subnet is used for resources that should not be directly exposed to the public internet.



### Q5. Does a public IP automatically make an instance accessible from the internet?

No.

The required route, gateway, security rules, and OS-level configuration must also allow the traffic.



### Q6. What is the purpose of an SSH key pair?

An SSH key pair provides secure key-based authentication to a Linux instance.

The public key is configured on the instance and the private key is used by the client for authentication.



### Q7. What will you check if an instance is running but SSH is not working?

**I would check:**

1.	Instance state

2.	IP address

3.	Subnet

4.	Route table

5.	Internet Gateway, if applicable

6.	Security List

7.	NSG

8.	Port 22

9.	SSH username

10.	Private key

11.	OS-level SSH service

### Q8. What is the difference between "Connection timed out" and "Permission denied"?

**Connection timed out** usually indicates a connectivity or network-path problem. I would check routing, gateway, Security List, NSG, and port 
22.

**Permission denied (publickey)** indicates an authentication problem. I would check the username and SSH key.



### Q9. Can you SSH directly to a private instance?

Not directly from the public internet.

A controlled access mechanism such as a bastion host or private connectivity path can be used.



### Q10. What is a Boot Volume?

A Boot Volume contains the operating system and is used to boot the compute instance.



## 15. Important Follow-up Questions

### Q: Public IP is assigned, but SSH is timing out. What will you check?

I will check the route table, Internet Gateway, Security List, NSG, port 22, and the complete network path.

### Q: Port 22 is allowed in the Security List, but SSH still does not work. What next?

I will check whether an NSG is associated with the VNIC and whether its rules allow the traffic. Then I will verify the route and OS-level SSH 
service.

### Q: SSH reaches the server but authentication fails. What will you check?

I will verify the username, private key, key pair, and SSH configuration.

### Q: Why do you prefer a private subnet for database servers?

To avoid direct public exposure and restrict access through controlled application or management paths.

### Q: Can a private instance access the internet?

Yes, when the required private subnet routing is configured through a NAT Gateway and the corresponding security rules allow the traffic.



## 17. 30-Second Interview Revision

"To create an OCI **instance**, I select the **compartment** and **Availability Domain**, choose the **capacity type**, **image**, and **shape**, 
and then configure the **VCN, subnet**, and **public IP** based on the requirement. I configure **SSH key-based authentication** and the **boot 
volume**, then create the instance and verify that it reaches the **RUNNING state**. For SSH troubleshooting, I check the **IP, subnet, route 
table, gateway, Security List, NSG, port 22**, and finally **SSH authentication** and the **OS-level service**."




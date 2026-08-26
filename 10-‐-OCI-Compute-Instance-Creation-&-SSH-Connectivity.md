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



## 9. Interview questions and Scenario

### Q1. What is an OCI Compute Instance?

**Answer:**

An OCI Compute Instance is a virtual compute resource used to run applications and workloads in OCI.

### Q2. What is an Image in OCI Compute?

**Answer:**

An Image contains the operating system and initial software configuration used to create a Compute Instance.

### Q3. What is a Shape?

**Answer:**

A Shape defines the compute resources assigned to an instance, such as OCPU and memory.

### Q4. What is a VNIC?

**Answer:**

A VNIC provides network connectivity to a Compute Instance. It is associated with a subnet and provides network addressing such as a Private IP 
and, when required, a Public IP.

### Q5. What is a Boot Volume?

**Answer:**

A Boot Volume contains the operating system and is used to boot the Compute Instance.

### Q6. What is an SSH Key Pair?

**Answer:**

An SSH key pair is used for secure key-based authentication to a Linux instance. The Public Key is associated with the instance, while the Private 
Key is used by the administrator.

### Q7. What is the difference between an Image and a Shape?

**Answer:**

An **Image** defines the operating system and initial software configuration, while a **Shape** defines the compute resources such as OCPU and 
memory.

### Q8. What is the difference between a Public Subnet and a Private Subnet?

**Answer:**

A Public Subnet is generally used for resources that require public connectivity, while a Private Subnet is used for resources that should not be 
directly exposed to the Internet.

### Q9. What is On-Demand Capacity?

**Answer:**

On-Demand Capacity is the standard compute capacity used for normal workloads where the instance is expected to continue running as long as the 
required capacity is available.

### Q10. What is Preemptible Capacity?

**Answer:**

Preemptible Capacity is intended for workloads that can tolerate interruption because OCI can reclaim the capacity when required.



### Q11. When would you deploy a Compute Instance in a Public Subnet?


**Answer:**

I would use a Public Subnet when the workload requires public connectivity, such as an Internet-facing component, and the required routing and 
security controls are configured.

### Q12. When would you deploy a Compute Instance in a Private Subnet?

**Answer:**

I would use a Private Subnet for workloads that should not have direct public Internet exposure, such as application servers, database servers, 
and internal services.

### Q13. Does assigning a Public IP automatically make an instance accessible from the Internet?

**Answer:**

No. The required Route Table, Internet Gateway, Security List or NSG rules, and OS-level configuration must also allow the traffic.

### Q14. Why would you avoid assigning a Public IP to an internal application server?

**Answer:**

If the server does not require direct Internet access, I would keep it private to reduce public exposure. If outbound Internet access is required, 
I can use a NAT Gateway.

### Q15. How would you provide Internet access to a Private Compute Instance?

**Answer:**

I would keep the instance in a Private Subnet and configure the subnet's Route Table to use a NAT Gateway for outbound Internet access.

### Q16. What is the basic SSH connectivity flow for a Public Compute Instance?

**Answer:**

For a Public Compute Instance, the client connects to the instance using its **Public IP**. The traffic reaches the VCN through the **Internet 
Gateway** and is then subject to the applicable **Security List and NSG rules**. The traffic reaches the instance through its **VNIC**, and 
finally the **SSH service** on the instance handles the SSH connection.

```
Client
  ↓
Public IP
  ↓
Internet Gateway
  ↓
VCN / Subnet
  ↓
Security List / NSG
  ↓
VNIC
  ↓
Compute Instance
  ↓
SSH Service
```

### Q17. Can you SSH directly to a Private Compute Instance from the public Internet?

**Answer:**

Not directly. I would use a controlled access mechanism such as a Bastion host or an approved private connectivity path.

### Q18. What is the purpose of the SSH private key?

**Answer:**

The SSH private key is used by the client to authenticate to the Linux instance using the public key associated with that instance.



### Q19. A Compute Instance is RUNNING, but SSH is not working. How would you troubleshoot it?

**Answer:**

I would troubleshoot layer by layer. I would check the correct IP, subnet, Route Table, Internet Gateway if applicable, Security List, NSG, port 
22, and then SSH authentication and the OS-level SSH service.

### Q20. SSH connection is timing out. What would you check?

**Answer:**

A connection timeout generally indicates that the traffic is not successfully reaching the instance. I would verify the instance IP, subnet, Route 
Table, Internet Gateway if applicable, Security List, NSG, and TCP port 22. I would check these components to identify where the network path is 
being blocked.



**I would treat it as a connectivity issue and check:**

•	IP address

•	Subnet

•	Route Table

•	Internet Gateway, if applicable

•	Security List

•	NSG

•	Port 22

•	Network path

### Q21. The Security List allows port 22, but SSH is still not working. What would you check next?

**Answer:**

I would check whether an NSG is associated with the VNIC and whether its rules allow the traffic. Then I would verify the route, gateway, and OS-
level SSH service.

### Q22. What is the difference between Connection timed out and Permission denied (publickey)?

**Answer:**

**Connection timed out** generally indicates a connectivity or network-path issue.

**Permission denied (publickey)** generally indicates an authentication issue.

For timeout, I would check routing and security controls. For publickey failure, I would check the username, private key, and SSH configuration.

### Q23. An instance has a Public IP, but SSH is timing out. What would you check?

**Answer:**

I would not assume the Public IP is the issue. I would check the Route Table, Internet Gateway, Security List, NSG, port 22, and then the 
instance-level SSH configuration.

### Q24. Port 22 is allowed in the Security List, but the connection is still blocked. What could be the reason?

**Answer:**

An applicable NSG may be blocking the traffic. I would verify both Security List and NSG rules, along with the routing path.

### Q25. Why do you check both Security List and NSG during SSH troubleshooting?

**Answer:**

Security Lists are associated with the subnet, while NSGs can be associated with specific VNICs. If both apply to the instance, both need to be 
considered during troubleshooting.

### Q26. How would you troubleshoot SSH to a Private Compute Instance?

**Answer:**

First, I would verify the approved management path, such as Bastion or private connectivity. Then I would check the private IP, subnet, routing, 
Security List, NSG, port 22, and SSH authentication.

### Q27. SSH was working earlier but stopped after a network change. How would you identify the RCA?

**Answer:**

I would compare the current configuration with the last known working configuration. I would check recent changes to the Route Table, Security 
List, NSG, gateway, and other network controls. I would identify the change that caused the connectivity failure and then retest after correction.

### Q28. The network configuration is correct, but SSH still does not work. What would you check inside the instance?

**Answer:**

I would check the OS firewall, SSH service status, SSH configuration, listening port, username, and key configuration.

### Q29. A user receives Permission denied (publickey). What would you verify?

**Answer:**

I would verify the correct username, private key, key pair associated with the instance, private-key format, and SSH configuration.



### Q30. Scenario: Production Server SSH Failure

**Question:**

The application team reports that a production Linux server is RUNNING, but they cannot SSH into it. It was working earlier. How would you handle 
it?

**Answer:**

I would first confirm the instance state and correct IP address. Then I would identify whether it is a Public or Private instance.

For a Public instance, I would check the Route Table, Internet Gateway, Security List, NSG, and port 22.

If network connectivity is working, I would check the SSH username, private key, and OS-level SSH service.

I would also compare recent network or security changes with the last known working configuration to identify the RCA.



### Q31. Scenario: Private Production Instance

**Question:**

A production Compute Instance is in a Private Subnet and an administrator wants SSH access. How would you provide it?

**Answer:**

I would not expose the instance directly to the public Internet. I would use a controlled management mechanism such as a Bastion host or approved private connectivity.

Then I would verify the required private routing, Security List/NSG rules, port 22, and SSH authentication.

### Q32. Scenario: Public IP but No SSH

**Question:**

A Compute Instance has a Public IP and the Route Table has a route to the Internet Gateway, but SSH is still not working. What would you check?

**Answer:**

I would check the Security List and NSG rules for TCP port 22. If those are correct, I would verify the instance OS firewall, SSH service, 
username, and private key.



### Q33. Scenario: Timeout vs Authentication

**Question:**

You receive these two errors:

•	Connection timed out

•	Permission denied (publickey)

How would you approach them?

**Answer:**

For **Connection timed out**, I would investigate the network path: IP, Route Table, gateway, Security List, NSG, and port 22.

For **Permission denied (publickey)**, I would investigate authentication: username, private key, key pair, and SSH configuration.



### Q34. Scenario: Security Rule Changed

**Question:**

SSH was working before a Security List change, and immediately after the change the connection started timing out. What would you do?

**Answer:**

I would compare the current Security List with the previous working configuration and verify whether TCP port 22 from the required source is still 
allowed.

If the change caused the issue, I would restore or correct the required rule according to the approved change process and retest SSH.



### Q35. Scenario: Application Server Should Not Be Public

**Question:**

A developer asks you to assign a Public IP to a production application server only for administrative SSH access. What would you recommend?

**Answer:**

I would first understand the requirement. If the server does not need public exposure, I would keep it in a Private Subnet and use a controlled 
management path such as Bastion or private connectivity.

This reduces unnecessary public exposure.



### Q36. Scenario: Instance Creation for Production

**Question:**

You are asked to create a new production Compute Instance. What would you verify before creating it?

**Answer:**

I would confirm the required compartment, Availability Domain, capacity type, image, shape, VCN, subnet, IP requirement, SSH authentication, boot 
volume, routing, and security requirements.

I would also verify that the selected network design matches whether the workload needs public or private connectivity.



### Q37. If the instance is RUNNING, does it mean the application is reachable?

**Answer:**

No. RUNNING only confirms the Compute Instance state. Application reachability also depends on networking, security rules, OS configuration, and 
whether the application service is running and listening on the required port.

### Q38. If SSH is not working, would you immediately restart the instance?

**Answer:**

No. I would first troubleshoot the issue systematically and identify the failing layer before taking a disruptive action such as restarting the 
instance.

### Q39. How do you differentiate a network issue from an OS/application issue?

**Answer:**

I first verify whether traffic can reach the instance. If the connection times out, I investigate the network path and security controls. If 
connectivity reaches the instance but authentication or application access fails, I investigate the OS, SSH service, authentication, or 
application layer.

### Q40. What is your general approach to production connectivity troubleshooting?

**Answer:**

I follow a layer-by-layer troubleshooting approach. I start by verifying the IP and subnet, then check the Route Table and Gateway to confirm the 
traffic path. Next, I verify the Security List and NSG rules and the required port. If the network path is correct, I move to the OS firewall and 
service, and finally check authentication or the application layer.



**I follow a layer-by-layer approach:**

```
IP
 ↓
Subnet
 ↓
Route Table
 ↓
Gateway
 ↓
Security List / NSG
 ↓
Port
 ↓
OS Firewall / Service
 ↓
Authentication / Application
```

This helps me isolate the failing layer and identify the RCA before making changes.




## 10. 30-Second Interview Revision

"To create an OCI **instance**, I select the **compartment** and **Availability Domain**, choose the **capacity type**, **image**, and **shape**, 
and then configure the **VCN, subnet**, and **public IP** based on the requirement. I configure **SSH key-based authentication** and the **boot 
volume**, then create the instance and verify that it reaches the **RUNNING state**. For SSH troubleshooting, I check the **IP, subnet, route 
table, gateway, Security List, NSG, port 22**, and finally **SSH authentication** and the **OS-level service**."




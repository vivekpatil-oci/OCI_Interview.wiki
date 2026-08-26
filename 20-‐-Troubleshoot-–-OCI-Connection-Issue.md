# Troubleshoot – OCI Connection Issue

## 1. OCI Connection Issue

The connectivity problem in OCI can be mainly **due to the wrong** network configuration.

**Common causes:**

•	Incorrect **Security List**

•	Missing or incorrect **Gateway**

•	Incorrect **Route Table / Route Rule**

•	Incorrect **Subnet configuration**

•	Instance-level **firewall** blocking traffic 

**Typical symptoms:**

•	SSH connection fails 

•	Instance cannot access internet 

•	Website on VM is not accessible 

•	Ping fails 

•	Private subnet cannot reach required destinations 

•	Outbound traffic is blocked 



## 2. Troubleshooting Approach

I verify the network path in order when troubleshooting:

```
VCN
 ↓
Subnet
 ↓
Security List / NSG
 ↓
Route Table
 ↓
Gateway
 ↓
Internet / Destination
 ↓
Instance
```

In this scenario, connectivity is **restored by recreating the Security List, Gateway and Route Table once** the faulty configuration is identified. 


## 3. Common Symptoms and Possible Cause



**Symptom** | **Possible Cause**
-- | --
SSH timeout | Port 22 blocked
Website not opening | Port 80/443 blocked
No internet from VM | Missing Internet Gateway or route
Private VM cannot update packages | NAT Gateway / route issue
Ping fails | ICMP blocked

## 4. Security List

**Security List** controls traffic at the subnet level.

For a public-facing instance, required ingress rules may include:


**Source** | **Protocol** | **Port**
-- | -- | --
0.0.0.0/0 | TCP | 22
0.0.0.0/0 | TCP | 80
0.0.0.0/0 | TCP | 443


The source uses these rules as examples for SSH, HTTP and HTTPS connectivity. 

For outbound traffic, the source uses:

```
Destination: 0.0.0.0/0
Protocol: All
```

**Important Interview Point**

Security List alone does not provide internet connectivity. It only controls whether the required traffic is allowed.

## 5. Verify Existing Security List

Go to: **OCI Console → Networking → Virtual Cloud Networks → Select VCN → Security Lists**

Open the Security List associated with the subnet. 

Verify the required **Ingress** and **Egress** rules.

**For SSH:**

```
Source → 0.0.0.0/0
Protocol → TCP
Destination Port → 22
```

## 6. Recreate Security List

If the existing Security List configuration is incorrect and recreating it is appropriate:

Go to: **VCN → Security Lists → Create Security List**

**Provide:**

•	Name 

•	Compartment 

•	Ingress rules 

•	Egress rules 

For each rule, configure the required source/destination, protocol and port information. 

After creating the new Security List, associate it with the required subnet. 


## 7. Internet Gateway

For a **public subnet**, an Internet Gateway provides the path between the VCN and the public internet.

**Working Flow**

```
Compute Instance
   ↓
Subnet
   ↓
Route Table
   ↓
Internet Gateway
   ↓
Internet
```

The Internet Gateway must exist and be enabled for the required public connectivity. 


## 8. Verify Internet Gateway

Go to: **VCN → Internet Gateways**

**Verify:**

•	Gateway exists 

•	Status is **Available** 

•	Gateway is enabled 



## 9. Recreate Internet Gateway

If the existing gateway is faulty and unused, it can be deleted.

Then: **VCN → Gateways → Internet Gateways → Create Internet Gateway**

**Provide:**

•	Name 

•	Compartment 

Then click **Create.** 


## 10. Route Table

The **Route Table** determines where traffic should be forwarded.

**For a public subnet:**

```
Destination: 0.0.0.0/0
Target: Internet Gateway
```

**For a private subnet requiring outbound internet:**

```
Destination: 0.0.0.0/0
Target: NAT Gateway
```

**Important Interview Point**

Security List allows or denies traffic; Route Table determines where the traffic goes; Gateway provides the connectivity path.



## 11. Verify Route Table

Go to: **VCN → Route Tables**

Open the Route Table associated with the subnet.

**For public internet connectivity, verify:**

```
Destination CIDR: 0.0.0.0/0
Target: Internet Gateway
```

## 12. Recreate Route Table

Go to: **VCN → Route Tables → Create Route Table**

**Provide:**

•	Name 

•	Compartment 

Create the required route rule.

**For public connectivity:**

```
Destination: 0.0.0.0/0
Target Type: Internet Gateway
Target: Required Internet Gateway
```

The source also lists other possible target types such as DRG, LPG, NAT Gateway, Private IP and Service Gateway. 



## 13. Attach New Route Table to Subnet

After creating the new Route Table:

**Subnet → Edit → Route Table**

Select the newly created Route Table and save the changes. 



## 14. Complete Connectivity Flow

**For a public Compute Instance:**

```
Internet
  ↓
Internet Gateway
  ↓
Route Table
  ↓
Subnet
  ↓
Security List
  ↓
Compute Instance
```

**For an outbound request from the instance:**

```
Compute Instance
  ↓
Security List
  ↓
Subnet
  ↓
Route Table
  ↓
Internet Gateway
  ↓
Internet
```

## 15. What Actually Happens During SSH?

Suppose I connect to a public Compute Instance using:

```
ssh opc@<Public-IP>

The traffic path is:

Client
 ↓
Public IP
 ↓
Internet Gateway
 ↓
Route Table
 ↓
Subnet
 ↓
Security List
 ↓
Compute Instance
 ↓
SSH Service :22
```

For SSH to work, the network path and **TCP port 22** must be correctly configured. The source specifically uses SSH timeout as an example of a 
port-22 connectivity problem. 


## 16. Important Troubleshooting Order

In the interview, I will use this sequence:

```
1. Instance
   ↓
2. VCN
   ↓
3. Subnet
   ↓
4. Security List / NSG
   ↓
5. Route Table
   ↓
6. Gateway
   ↓
7. Instance Firewall
   ↓
8. Service / Port
   ↓
9. Connectivity Test
```

**Short Answer**

I troubleshoot connectivity layer by layer, starting from the instance and subnet, then Security List/NSG, Route Table, Gateway, instance firewall and finally the application or service port. 


## 17. Interview Questions & Scenario 

### Q1. What are the common causes of an OCI connectivity issue?

**Answer:**

Common causes include incorrect **Security List/NSG rules, wrong Route Table, missing or incorrect Gateway, incorrect Subnet configuration, or an 
instance-level firewall blocking traffic**.

### Q2. What is the purpose of a Security List?

**Answer:**

A Security List controls **ingress and egress traffic at the subnet level**. It determines whether the required traffic is allowed or blocked.

### Q3. What is the purpose of a Route Table?

**Answer:**

A Route Table determines the **next hop or target for network traffic**.

### Q4. What is the purpose of an Internet Gateway?

**Answer:**

An Internet Gateway provides the connectivity path between a VCN and the public internet for resources that require public internet access.

### Q5. What is the purpose of a NAT Gateway?


**Answer:**

A NAT Gateway provides **outbound internet connectivity for private resources** without requiring the private instance to have direct public 
internet exposure.

### Q6. What route is required for public internet access?

**Answer:**

A default route:

```
0.0.0.0/0 → Internet Gateway.
```


### Q7. What route is normally used for private subnet outbound internet access?

**Answer:**

A default route:

```
0.0.0.0/0 → NAT Gateway.
```

### Q8. Does an Internet Gateway alone provide internet access?

**Answer:**

No. The subnet's Route Table must have the appropriate route pointing to the Internet Gateway, and the security rules must allow the required 
traffic.


### Q9. What do you check when SSH is timing out?

**Answer:**

I verify the **public IP, subnet, Security List/NSG for port 22, Route Table, Internet Gateway, instance firewall, and SSH service**.

### Q10. What is the basic network troubleshooting approach in OCI?

**Answer:**

I verify the network path layer by layer, starting with the **VCN and Subnet**, then checking **Security List/NSG, Route Table, Gateway, 
destination, and instance**.

### Q11. What is the difference between Security List, Route Table, and Gateway?

**Answer:**

A **Security List** allows or blocks traffic, a **Route Table** determines where the traffic goes, and a **Gateway** provides the required 
connectivity path.

### Q12. What would you verify for public Compute Instance connectivity?

**Answer:**

I would verify that the instance has the required public connectivity, the subnet's Route Table has:

```
0.0.0.0/0 → Internet Gateway
```

and the Security List/NSG allows the required traffic.

### Q13. What would you verify for private instance outbound internet connectivity?

**Answer:**

I would verify the **Security List/NSG, Route Table, NAT Gateway, and the default route 0.0.0.0/0 → NAT Gateway**.

### Q14. What is the SSH traffic flow for a public Compute Instance?

**Answer:**

When a client initiates an SSH connection to a public Compute Instance, the connection reaches the instance through its **Public IP**. The traffic 
passes through the **Internet Gateway**, and the **Route Table** determines the required network path to the subnet.

The traffic then reaches the **Subnet**, where the **Security List/NSG** controls whether TCP port **22** is allowed. If the traffic is permitted, 
it reaches the **Compute Instance**, where the **SSH service** listens on port 22.



The traffic path is:

```
Client → Public IP → Internet Gateway → Route Table → Subnet → Security List → Compute Instance → SSH Service :22.
```

### Q15. How would you troubleshoot an OCI connectivity issue layer by layer?

**Answer:**


I would start from the **instance and subnet**, then verify the **Security List/NSG, Route Table, Gateway, instance firewall, and service port**. 
Finally, I would perform a connectivity test.

This helps me isolate whether the issue is in the OCI network configuration, operating system, or application/service layer.

### Q16. Port 22 is allowed, but SSH still fails. What could be wrong?


**Answer:**

The route to the instance may be incorrect, the Internet Gateway may be unavailable, the instance may not have a reachable public IP, the subnet 
association may be wrong, or the **OS firewall/SSH service** may be blocking the connection.

### Q17. Internet Gateway exists but the VM has no internet. Why?

**Answer:**

I would verify that the subnet's Route Table has:

```
0.0.0.0/0 → Internet Gateway
```

and that the security rules allow outbound traffic.

### Q18. Can a private subnet use an Internet Gateway for outbound internet?

**Answer:**

For the normal private-subnet outbound design, I use a **NAT Gateway** rather than exposing the private instance directly through an Internet 
Gateway.

### Q19. If the Security List allows SSH, is SSH guaranteed to work?

**Answer:**

No. Security List is only one part of the connectivity path. **Routing, Gateway, public IP, OS firewall, and SSH service** also need to be 
correctly configured.


### Q20. Scenario: SSH Connection Is Timing Out

**Question:**

A Linux Compute Instance is running, but SSH through PuTTY/OpenSSH is timing out. How would you troubleshoot it?

**Answer:**

I first verify that the instance is running and that I am using the correct public IP. Then I follow the network path and verify the **Security 
List/NSG for TCP port 22, Route Table, and Internet Gateway**.

If these OCI components are correct, I check the **instance-level firewall and SSH service**.

### Q21. Scenario: No Internet from Public VM

**Question:**

A public Compute Instance cannot access the internet. What would you check?

**Answer:**

I would troubleshoot the outbound connectivity path layer by layer. First, I would verify that the **Security List/NSG allows the required egress 
traffic**. Then I would check the subnet's **Route Table** and verify that it contains the required default route:

```
0.0.0.0/0 → Internet Gateway
```

I would also verify that the **Internet Gateway exists and is available**. If the required route or gateway is missing, the instance will not have 
the required outbound internet connectivity.

The overall flow is:

```
Instance → Security List Egress → Route Table → Internet Gateway → Internet. 
```

### Q22. Scenario: Private VM Cannot Update Packages

**Question:**

A private Compute Instance cannot download or update packages. How would you troubleshoot it?

**Answer:**

I verify the **Security List/NSG, Route Table, and NAT Gateway**. For outbound internet access from a private subnet, the Route Table should have the required default route to the NAT Gateway.

```
Private Instance → Security List/NSG → Route Table → NAT Gateway → Internet.
```

### Q23. Scenario: Ping Fails but SSH Works

**Question:**

SSH is working, but ping to the instance is failing. Does this necessarily mean the network is down?

**Answer:**

No. I would verify whether **ICMP traffic is allowed**. Ping can fail if ICMP is blocked even though TCP-based connectivity such as SSH is 
working.

### Q24. Scenario: Existing Security List Is Incorrect

**Question:**

You identify that the existing Security List has incorrect rules and the configuration needs to be replaced. What would you do?

**Answer:**

If recreating it is appropriate, I would create a new Security List with the required **ingress and egress rules** and then associate the new 
Security List with the required subnet.

### Q25. Scenario: Route Table Configuration Is Incorrect

**Question:**

You identify that the Route Table is causing the connectivity issue. How would you correct it?

**Answer:**

I would first verify the existing Route Table and identify the incorrect or missing route rule. For public connectivity, I would ensure that the 
required default route is configured:

```
0.0.0.0/0 → Internet Gateway
```

After creating or correcting the Route Table, I would associate it with the **required subnet** and then retest connectivity to confirm that 
traffic is following the expected path. 



### Q26. Scenario: Port 22 Is Allowed but SSH Still Times Out

**Question:**

The Security List allows TCP port 22, but SSH is still timing out. What would be your next checks?

**Answer:**

I would not assume that the Security List is the only issue. I would verify the **Route Table, Internet Gateway, public IP, subnet association, 
instance-level firewall, and SSH service**.

This allows me to determine whether the issue is at the OCI network layer or inside the operating system.

### Q27. Scenario: Internet Gateway Exists but Connectivity Fails

**Question:**

The Internet Gateway exists and is available, but the public VM still cannot access the internet. What would you check?

**Answer:**

I would first verify that the **subnet is associated with the correct Route Table** and that the Route Table contains the required default route:

```
0.0.0.0/0 → Internet Gateway
```

Then I would verify the **Security List/NSG rules** to ensure the required outbound traffic is allowed. If the OCI network configuration is 
correct, I would check the **instance-level configuration**, such as the OS firewall and network configuration.

This helps me determine whether the issue is with the **Route Table, security rules, or instance-level configuration**. 

### Q28. Scenario: Connectivity Broke After Network Configuration Change

**Question:**

SSH connectivity was working earlier, but it stopped after a network configuration change. How would you troubleshoot it?

**Answer:**

I would compare the **current configuration with the previous working configuration** and identify what changed. Then I would trace the 
connectivity path layer by layer, starting from the **instance and subnet**, followed by the **Security List/NSG, Route Table, Gateway, OS 
Firewall, and SSH Service**.

I would focus on the component that was changed and verify whether the new configuration is blocking or misrouting the SSH traffic.

The troubleshooting path is:

```
Instance → Subnet → Security List/NSG → Route Table → Gateway → OS Firewall → SSH Service
```

This helps me isolate whether the issue was introduced at the **OCI network layer or the instance/OS layer**. 



### Q29. What happens if the Security List allows traffic but the Route Table has no route?

**Answer:**

The Security List may allow the traffic, but the Route Table determines where the traffic should go. Without the required route, the traffic 
cannot reach the intended destination.

### Q30. What happens if the Route Table is correct but the Security List blocks the traffic?

**Answer:**

The route can correctly determine the traffic path, but the Security List can still block the required traffic.

### Q31. Why do you check the instance-level firewall after checking OCI networking?

**Answer:**

Because OCI network components can be correctly configured while the operating system firewall can still block the required traffic.

### Q32. Why is a public IP important for public SSH connectivity?

**Answer:**

The client needs a reachable public address to establish the external connection to the public Compute Instance. I would verify the correct public 
IP as part of SSH troubleshooting.

### Q33. What is your general troubleshooting order for OCI connectivity?

**Answer:**

I follow a **layer-by-layer troubleshooting approach**. I start by checking the **Instance and VCN**, then verify the **Subnet, Security List/NSG, 
Route Table, and Gateway**.

If the OCI network configuration is correct, I move to the **Instance Firewall and Service/Port**. Finally, I perform a **connectivity test** to 
confirm whether the issue has been resolved.

The troubleshooting order is:

```
Instance → VCN → Subnet → Security List/NSG → Route Table → Gateway → Instance Firewall → Service/Port → Connectivity Test
```

This approach helps me isolate the **exact layer where the connectivity failure is occurring**. 

### Q34. What are the three most important components to remember for OCI connectivity troubleshooting?

**Answer:**

**Security List →** Allows or blocks traffic

**Route Table →** Decides where traffic goes

**Gateway →** Provides the connectivity path

### Q35. How would you explain OCI connectivity troubleshooting in a 3.5-year experience interview?

**Answer:**

For an OCI connectivity issue, I trace the network path from the **instance through the subnet, Security List/NSG, Route Table, and Gateway**, and 
then verify the **instance firewall and service port**.

I don't check only one component because connectivity depends on the complete network path. Once I identify the faulty configuration, I correct it 
and retest the connectivity.





## 18. Security List vs Route Table vs Gateway


**Component** | **Main Responsibility**
-- | --
**Security List** | Allows or blocks traffic
**Route Table** | Determines traffic destination
**Internet Gateway** | Provides public internet path
**NAT Gateway** | Provides outbound internet for private   resources
**Subnet** | Places the instance within the VCN network






## 19. Quick Revision

**Public Instance**

```
Internet
  ↓
Internet Gateway
  ↓
0.0.0.0/0 Route
  ↓
Subnet
  ↓
Security List / NSG
  ↓
Instance
```

**Private Instance**

```
Private Instance
  ↓
Route Table
  ↓
NAT Gateway
  ↓
Internet
```

**SSH Troubleshooting**

```
Public IP
 ↓
Subnet
 ↓
Security List / NSG :22
 ↓
Route Table
 ↓
Internet Gateway
 ↓
OS Firewall
 ↓
SSH Service
```

**Three Components to Remember**

**Security List** → Allows/blocks traffic

**Route Table** → Decides where traffic goes

**Gateway** → Provides the connectivity path

**One-Line Interview Revision**

For an OCI connectivity issue, I trace the network path from the instance through the subnet, Security List/NSG, Route Table and Gateway, then verify the instance firewall and service port. If the OCI configuration is faulty, I correct or recreate the affected component and retest connectivity. 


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

## 16. Real-Time Troubleshooting – SSH Timeout

**Scenario**

A Linux Compute Instance is running, but SSH through PuTTY/OpenSSH is timing out.

**Answer**

I first verify that the instance is running and that I am using the correct public IP. Then I follow the network path from the subnet. I verify 
the Security List for TCP port 22, the Route Table for the required route, and the Internet Gateway status. If these OCI network components are 
correct, I check the instance-level firewall and SSH service. If the configuration itself is faulty, I recreate the affected Security List, 
Gateway or Route Table and associate the corrected configuration with the subnet. 



## 17. Real-Time Troubleshooting – No Internet from VM

If a public Compute Instance cannot access the internet, I verify the complete outbound path:

```
Instance
 ↓
Security List Egress
 ↓
Route Table
 ↓
Internet Gateway
 ↓
Internet
```

For a public subnet, I verify:

```
0.0.0.0/0 → Internet Gateway
```

If the required route or gateway is missing, outbound connectivity will not work.


## 18. Real-Time Troubleshooting – Private Instance

For a private Compute Instance, I would not use an Internet Gateway for direct internet access.

The typical outbound path is:

```
Private Instance
   ↓
Security List / NSG
   ↓
Route Table
   ↓
NAT Gateway
   ↓
Internet
```

The source specifically identifies a missing NAT Gateway as a possible reason why a private VM cannot update packages. 


## 19. Real-Time Troubleshooting – Ping Fails

If SSH works but ping fails, I don't immediately conclude that the network is down.

I verify whether **ICMP traffic is allowed.**

The source identifies ICMP blocking as a possible reason for ping failure. 


## 20. Important Troubleshooting Order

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

## 21. Security List vs Route Table vs Gateway


**Component** | **Main Responsibility**
-- | --
**Security List** | Allows or blocks traffic
**Route Table** | Determines traffic destination
**Internet Gateway** | Provides public internet path
**NAT Gateway** | Provides outbound internet for private   resources
**Subnet** | Places the instance within the VCN network





**Interview Answer**

If SSH fails, I don't check only the Security List. I verify the complete path because allowing port 22 is not enough. The subnet needs the correct route, the route must point to the appropriate gateway, and the instance itself must allow and listen on port 22. 

## 22. Interview Questions

### Q1. What are the common causes of an OCI connectivity issue?

Incorrect Security List or NSG rules, wrong Route Table, missing or incorrect Gateway, incorrect subnet configuration, or an instance-level 
firewall issue. 

### Q2. What do you check when SSH is timing out?

I verify the public IP, subnet, Security List/NSG port 22, Route Table, Internet Gateway, instance firewall and SSH service. 

### Q3. What route is required for public internet access?

A efault route 0.0.0.0/0 pointing to an Internet Gateway. 

### Q4. What route is normally used for private subnet outbound internet access?

A default route 0.0.0.0/0 pointing to a NAT Gateway. 

### Q5. Does an Internet Gateway alone provide internet access?

No. The subnet's Route Table must have the appropriate route pointing to the Internet Gateway, and the security rules must allow the traffic. 

### Q6. What is the purpose of a Security List?

It controls ingress and egress traffic at the subnet level. 

### Q7. What is the purpose of a Route Table?

It determines the next hop or target for network traffic. 

### Q8. What would you do if the existing Security List is incorrect?

If recreating it is appropriate, I create a new Security List with the required rules and associate it with the subnet. 

## 23. Cross Questions

### Q: Port 22 is allowed, but SSH still fails. What could be wrong?

The route to the instance may be incorrect, the Internet Gateway may be unavailable, the instance may not have a reachable public IP, the subnet association may be wrong, or the OS firewall/SSH service may be blocking the connection. 

### Q: Internet Gateway exists but the VM has no internet. Why?

I would verify that the subnet's Route Table has 0.0.0.0/0 pointing to that Internet Gateway and that the security rules allow outbound traffic. 

### Q: Can a private subnet use an Internet Gateway for outbound internet?

For the normal private-subnet outbound design, I use a NAT Gateway rather than exposing the private instance directly through an Internet Gateway. 

### Q: Why would you recreate a Route Table?

If the existing routing configuration is incorrect and a clean configuration is required, I can create a new Route Table with the correct rules 
and associate it with the subnet. 

### Q: If the Security List allows SSH, is SSH guaranteed to work?

No. Security List is only one part of the connectivity path. Routing, gateway, public IP, OS firewall and SSH service also need to be correct. 

## 24. Quick Revision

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


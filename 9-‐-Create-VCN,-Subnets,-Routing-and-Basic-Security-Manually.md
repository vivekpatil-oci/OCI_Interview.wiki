# Lab — Create VCN, Subnets, Routing and Basic Security Manually

## 1. Objective

In this lab, we will manually create an **OCI Virtual Cloud Network (VCN)** and configure its basic networking components, including **Internet Gateway, Route Table, Security List, Public Subnet and Private Subnet.**

The main objective is to understand how these components work together to provide **network segmentation, routing and basic network security** within an OCI VCN.

## 2. What is a VCN?

A **Virtual Cloud Network (VCN)** is a logically isolated virtual network in OCI where cloud resources can be deployed and network connectivity 
can be configured.

A VCN provides the overall **IP address space and networking boundary** for the resources deployed inside it.

A basic VCN structure can be represented as:


```
VCN
│
├── Public Subnet
│
└── Private Subnet
```

The VCN is the main network, while the subnets divide the VCN into smaller network segments.


## 3. What is a Subnet?

A **Subnet** is a logical subdivision of the VCN's IP address space.

Each subnet has its own **CIDR block**, which must be within the VCN's CIDR range.

For example:

```
VCN
10.0.0.0/24
      │
      ├── Public Subnet
      │   10.0.0.0/25
      │
      └── Private Subnet
          10.0.0.128/25
```

Here, the VCN provides the overall IP address space and the subnets divide that address space into smaller network segments.


**Important**

Subnet CIDRs within the same VCN must not overlap.

## 4. Why Do We Use Subnets?

Subnets are used to provide **network segmentation** within a VCN.

For example, instead of placing all resources in one subnet, we can separate Internet-facing and internal workloads.

```
VCN
 │
 ├── Public Subnet
 │      ↓
 │   Load Balancer
 │
 └── Private Subnet
        ↓
     Application Servers
```

**Subnet segmentation helps with:**

•	**Network segmentation**

•	**Security**

•	**Traffic control**

•	**Route management**

•	**Workload  isolation**

•	**IP address management**



## 5. Public Subnet

A **Public Subnet** is generally used for resources that require public connectivity, when the required routing, public IP and security configuration are in place.

**Typical resources include:**

•	Internet-facing Load Balancer 

•	Public-facing Compute resources, when required 

A typical traffic flow is:

```
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   ↓
Public Resource
```

**Important**

A subnet does not become Internet-accessible simply because it is called a Public Subnet.

Public connectivity also depends on the **Route Table, Internet Gateway, Public IP and security rules.**


## 6. Private Subnet

A **Private Subnet** is generally used for resources that should not have direct public Internet exposure.

**Typical resources include:**

•	Application Servers 

•	Database Servers 

•	Internal services 

For example:

```
Private Subnet
      ↓
Application Server
      ↓
Private IP
```

If a private resource requires outbound Internet connectivity, a **NAT Gateway** can be used with an appropriate Route Table.

## 7. Public Subnet vs Private Subnet

**Feature** | **Public Subnet** | **Private Subnet**
-- | -- | --
**Purpose** | Internet-facing workloads | Internal workloads
**Typical Resource** | Load Balancer | Application / Database Server
**Public IP** | May be required | Generally not required
**Internet Gateway** | Commonly used | Not used for direct inbound Internet access
**Outbound Internet** | Through appropriate public routing | NAT Gateway, if required
**Direct Internet Exposure** | Possible with proper configuration | Not directly exposed


**Interview Answer**

I use Public Subnets for Internet-facing components such as Load Balancers and Private Subnets for internal workloads such as application and database servers.

## 8. Regional Subnet

A **Regional Subnet** is not restricted to a single Availability Domain and can support resources across Availability Domains within the OCI 
Region.

**Conceptually:**

```
Region
│
├── AD-1
│
├── AD-2
│
└── AD-3
     ↑
 Regional Subnet
```

Regional Subnets are commonly useful when designing architectures where resources need to be distributed across Availability Domains.

## 9. CIDR Planning

Before creating the VCN and subnets, we should plan the IP address ranges.

**Example:**



Component | CIDR
-- | --
VCN | 10.0.0.0/24
Public Subnet | 10.0.0.0/25
Private Subnet | 10.0.0.128/25


**The design is:**

```
10.0.0.0/24
│
├── 10.0.0.0/25
│   Public Subnet
│
└── 10.0.0.128/25
    Private Subnet
```

A /24 provides **256 total IPv4 addresses**, while each /25 provides **128 total addresses.**

The two subnet CIDRs are non-overlapping.

### Why is this important?

Before creating a network, we should consider:

•	Current IP requirements 

•	Future growth 

•	Existing VCN CIDRs 

•	On-premises CIDRs 

•	Future network connectivity 

•	Avoiding CIDR overlap 



## 10. Route Table

A **Route Table** contains routing rules that determine where traffic from resources in a subnet should be sent.

**Conceptually:**

```
Resource
   ↓
Subnet
   ↓
Route Table
   ↓
Gateway / Next Hop
```

For example:

```
Destination: 0.0.0.0/0

Target: Internet Gateway
```

This means traffic destined for addresses outside the VCN can be sent to the Internet Gateway.

**Interview Point**

Route Table determines where the traffic goes.

## 11. Internet Gateway

An **Internet Gateway (IGW)** provides a path between the VCN and the public Internet for resources with appropriate public connectivity and 
routing.

Typical flow:

```
Public Resource
      ↓
Public Subnet
      ↓
Route Table
      ↓
Internet Gateway
      ↓
Internet
```

For the Public Subnet in this lab, we will configure a default route:

```
Destination:0.0.0.0/0

Target:Internet Gateway
```

## 12. Security List

A **Security List** acts as a virtual firewall at the subnet level.

It contains **Ingress Rules** and **Egress Rules.**

**Ingress**

Controls incoming traffic.

Example:

```
TCP
Port: 22
```

This allows SSH traffic when the source is appropriately defined.

**Egress**

Controls outgoing traffic.

Example:

```
0.0.0.0/0
```

This allows outbound traffic according to the configured rule.

**Interview Point**

Security List controls whether network traffic is allowed or denied, while a Route Table determines where traffic is sent.

## 13. Architecture


The final architecture for this lab will be:

```
                         Internet
                            │
                            ↓
                  Internet Gateway
                            │
                            ↓
                  ┌─────────────────┐
                  │  Public Subnet  │
                  │  10.0.0.0/25   │
                  └─────────────────┘
                           
                           
                  ┌─────────────────┐
                  │ Private Subnet  │
                  │ 10.0.0.128/25   │
                  └─────────────────┘
VCN:
10.0.0.0/24
```

## 14. — Create the VCN Manually

### Step 1: Open Virtual Cloud Networks

Open the OCI Console.

Go to:

**Navigation Menu → Networking → Virtual Cloud Networks**

The manual VCN lab follows this same starting point. 



### Step 2: Create VCN

Click:

**Create VCN**

Fill in the following details:

**Name:**

Hub_vcn

**IPv4 CIDR Block:**

10.0.0.0/24

Select the appropriate compartment where the VCN should be created.

The manual lab uses Hub_vcn and 10.0.0.0/24. 

**Then click:**

Create VCN



## 15. — Create Internet Gateway

Open the newly created **Hub_vcn.**

Go to:

**Resources → Gateways**

Select:

**Internet Gateways → Create Internet Gateway**

Give it the name:

```
Hub_igw
```

**Then click:**

Create

The manual lab creates **Hub_igw** as the Internet Gateway for the VCN. 


## 16. — Create Custom Route Table

Inside the VCN, go to:

**Resources → Routing**

Click:

**Create Route Table**

Create:

```
hub_publicsub_rt
```

The purpose of this Route Table is to control traffic leaving the Public Subnet. The manual lab creates a separate Public Subnet Route Table for 
this purpose. 



## 17. Add Route Rule

Open:

```
hub_publicsub_rt
```
Go to:

**Route Rules → Add Route Rules**

Configure:

**Target Type:**

Internet Gateway

**Destination CIDR:**

0.0.0.0/0

**Target:**

Hub_igw

**Click:**

Add Route Rules

This creates the default route from the Public Subnet towards the Internet Gateway. 



## 18. — Create Security List

Go to:

**Security Lists → Create Security List**

**Create:**

hub_sl

The manual lab creates a Security List named hub_sl. 



## 19. Add Ingress Rules

Inside:

**hub_sl**

Go to:

**Security Rules → Add Ingress Rules**

Configure:

```
SSH

Protocol: TCP

Port: 22
```

```
ICMP

Allow:

ICMP
```

The manual lab specifies SSH on TCP port 22 and ICMP as the basic ingress rules. 

In a production environment, the source CIDR should be restricted according to the actual requirement instead of unnecessarily allowing SSH from the entire Internet.

## 20. Add Egress Rule

Go to:

**Security Rules → Add Egress Rules**

Configure:

```
Destination:0.0.0.0/0

Allow outbound traffic according to the requirement.
```
The manual lab uses an egress rule allowing traffic to 0.0.0.0/0. 

## 21. — Create Public Subnet

Go to:

**Subnets → Create Subnet**

Configure:

**Name**

Hub_public_subnet

**Subnet Type**

Regional

**CIDR Block**

10.0.0.0/25

**Access Type**

Public Subnet

**Route Table**

**Select:**

hub_publicsub_rt

**Security List**

**Select:**

hub_sl

These values are based on the manual VCN lab. 



## 22. — Create Private Subnet
Again go to:

**Subnets → Create Subnet**

Configure:

**Name**

Hub_private_subnet

**Subnet Type**

Regional

**CIDR Block**

10.0.0.128/25

**Access Type**

Private Subnet

**Route Table**

For the basic design, use the appropriate private-subnet Route Table based on the required connectivity.

If NAT Gateway is configured, use a dedicated Route Table such as:

**hub_privatesub_rt**

with:

```
0.0.0.0/0 → NAT Gateway
```

**Security List**

hub_sl

The manual lab uses 10.0.0.128/25 for the Private Subnet and explains the Route Table choice based on whether NAT Gateway is available. 


## 23. Associate Route Tables with Subnets

After creating the subnets, verify the Route Table association.

### Public Subnet


Open:

Hub_public_subnet

**Click:**

Edit

Under **Route Table,** select:

hub_publicsub_rt

**Click:**

Save Changes

The manual lab uses this association for the Public Subnet. 



### Private Subnet

**Open:**

Hub_private_subnet

**Click:**

Edit

Under **Route Table**, select the appropriate private route table.

For a NAT-based design:

hub_privatesub_rt

**Then click:**

Save Changes

The manual lab provides the route-table association options based on whether NAT Gateway is being used. 



## 24. Associate Security List with Subnets

### Public Subnet

**Open:**

Hub_public_subnet

**Go to:**

Security → Add Security List

**Select:**

hub_sl

**Click:**

Save Changes

The manual lab associates hub_sl with the Public Subnet. 



### Private Subnet

**Open:**

Hub_private_subnet

**Go to:**

Security → Add Security List

**Select:**

hub_sl

**Click:**

Save Changes

The manual lab also associates hub_sl with the Private Subnet. 



## 25. Verify the Public Subnet

**Open:**

Hub_public_subnet

**Verify:**

**CIDR:**

10.0.0.0/25



**Route Table:**

hub_publicsub_rt



**Security List:**

hub_sl



**Access Type:**

Public

These are the verification values from the manual lab. 



## 26. Verify the Private Subnet

**Open:**

Hub_private_subnet

**Verify:**

**CIDR:**

10.0.0.128/25



**Route Table:**

Appropriate Private Route Table



**Security List:**

hub_sl



**Access Type:**

Private

The manual lab verifies the Private Subnet with 10.0.0.128/25, hub_sl and Private access. 



## 27. Final Configuration

The final configuration should look like:

```
                         Hub_vcn

                       10.0.0.0/24
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ↓                           ↓
       Hub_public_subnet          Hub_private_subnet
          10.0.0.0/25                10.0.0.128/25
              │                           │
              ↓                           ↓
       Public Route Table          Private Route Table
              │                           │
              ↓                           ↓
       Internet Gateway             NAT Gateway*
              │
              ↓
           Internet

NAT Gateway is required only when the Private Subnet needs outbound Internet connectivity.
```

## 28. Important Troubleshooting Points

### Public resource cannot access Internet

**Check:**

Public IP → Subnet → Route Table → Internet Gateway → Security Rules



### Private resource cannot access Internet

**Check:**

Private IP → Private Subnet → Route Table → NAT Gateway → Security Rules



### Traffic is not reaching the destination

**Check:**

Route Table first, then check Security List / NSG rules.

### Subnet creation fails

**Check:**

•	CIDR is inside the VCN CIDR. 

•	CIDR does not overlap with an existing subnet. 

•	Required IP address space is available. 



## 29. Interview Questions & Scenarios

### Q1. What is a VCN in OCI?


**Answer:**

A VCN is a logically isolated virtual network in OCI where cloud resources can be deployed and network connectivity can be configured.

### Q2. What is a Subnet?

**Answer:**

A subnet is a logical subdivision of a VCN's IP address space. Its CIDR must be within the VCN CIDR.

### Q3. Why do we create multiple subnets?

**Answer:**

We create multiple subnets for network segmentation, security, traffic control, route management, and workload isolation.

### Q4. What is a Public Subnet?

**Answer:**

A Public Subnet is generally used for resources that require public connectivity, such as an Internet-facing Load Balancer, when the required 
routing, public IP, and security configuration are in place.

### Q5. What is a Private Subnet?

**Answer:**

A Private Subnet is generally used for resources that should not have direct public Internet exposure, such as application and database servers.

### Q6. What is a Route Table?

**Answer:**

A Route Table contains routing rules that determine where traffic from resources in a subnet should be sent.

### Q7. What is an Internet Gateway?

**Answer:**

An Internet Gateway provides a path between the VCN and the public Internet for resources with appropriate public connectivity and routing.

### Q8. What is a NAT Gateway?

**Answer:**

A NAT Gateway allows private resources to initiate outbound Internet connections without requiring them to have a public IP.

### Q9. What is a Security List?

**Answer:**

A Security List acts as a virtual firewall at the subnet level. It contains ingress and egress rules to control network traffic.

### Q10. What is a Regional Subnet?

**Answer:**

A Regional Subnet is not restricted to a single Availability Domain and can support resources across Availability Domains within an OCI Region.



### Q11. What is the difference between a Public Subnet and a Private Subnet?

**Answer:**

A Public Subnet is generally used for Internet-facing components, while a Private Subnet is used for internal workloads that should not have 
direct public Internet exposure.

### Q12. Does creating a Public Subnet automatically provide Internet access?

**Answer:**

No. Public connectivity also requires appropriate Route Table, Internet Gateway, Public IP, and security rules.

### Q13. What is the difference between a Route Table and a Security List?

**Answer:**

A Route Table determines where traffic goes, while a Security List determines whether the traffic is allowed or denied.

### Q14. What is the purpose of an Internet Gateway in a Public Subnet?

**Answer:**

It provides the network path between appropriately configured public resources in the VCN and the Internet.

### Q15. Why would you use a NAT Gateway instead of a Public IP for a private server?

**Answer:**

If the server only needs outbound Internet connectivity, I would use a NAT Gateway so the server can remain private without direct public 
exposure.

### Q16. Can subnet CIDRs overlap within the same VCN?

**Answer:**

No. Subnet CIDRs within the same VCN must not overlap.

### Q17. Why is CIDR planning important?

**Answer:**

CIDR planning helps provide sufficient IP space, support future growth, and avoid overlapping ranges with existing OCI or on-premises networks.

### Q18. What is the traffic flow for a private instance accessing the Internet?

**Answer:**

A Private Instance does not have direct Internet connectivity using its private IP. When it needs outbound Internet access, the traffic is sent 
from the Private Subnet through its Route Table to a NAT Gateway, and then the NAT Gateway provides access to the Internet.

```
Private Instance
      ↓
Private Subnet
      ↓
Route Table
      ↓
NAT Gateway
      ↓
Internet
```

The private subnet needs the appropriate route to the NAT Gateway.



### Q19. How would you design a VCN with Public and Private Subnets?

**Answer:**

I would first select a non-overlapping VCN CIDR and divide it into non-overlapping subnet CIDRs. I would place Internet-facing components in the 
Public Subnet and internal workloads in the Private Subnet. Then I would configure the required gateways, Route Tables, and security rules based 
on traffic requirements.

### Q20. A Compute Instance has a Public IP but cannot access the Internet. How would you troubleshoot it?

**Answer:**

I would check:

1.	Subnet Route Table

2.	0.0.0.0/0 route

3.	Internet Gateway

4.	Security List / NSG

5.	Instance network configuration

6.	OS-level firewall if required

The expected path is:

```
Instance
 ↓
Public Subnet
 ↓
Route Table
 ↓
Internet Gateway
 ↓
Internet
```

### Q21. A private Compute Instance cannot access the Internet even though NAT Gateway exists. What would you check?

**Answer:**

I would verify:

1.	Instance is in the expected Private Subnet.

2.	Private subnet Route Table has the correct route to NAT Gateway.

3.	NAT Gateway is available.

4.	Security List / NSG allows required outbound traffic.

5.	DNS resolution is working.

6.	Instance-level firewall is not blocking the traffic.

### Q22. What happens if two subnets have overlapping CIDRs?

**Answer:**

Subnet CIDRs within the same VCN cannot overlap. I would redesign the subnet ranges and assign separate non-overlapping CIDRs.

### Q23. How would you choose a CIDR for a new VCN?

**Answer:**

I would check existing VCN and on-premises CIDRs, current IP requirements, future growth, and planned connectivity. Then I would select a 
sufficiently large and non-overlapping CIDR.

### Q24. Why is CIDR overlap a major concern for VCN-to-VCN or on-premises connectivity?

**Answer:**

Overlapping address spaces can create routing ambiguity and connectivity problems. Therefore, I would ensure the networks have non-overlapping 
CIDRs before establishing connectivity.

### Q25. What is the difference between a Route Table and a Gateway?

**Answer:**

A Route Table defines the destination and next hop, while a Gateway provides the connectivity path to another network or service.

**For example:**

```
0.0.0.0/0
     ↓
Internet Gateway
```

The Route Table decides where the traffic should go; the Gateway provides the path.

### Q26. Can a Private Subnet use an Internet Gateway for outbound Internet access?

**Answer:**

For a design where the workload must remain private and access the Internet outbound, I would normally use a NAT Gateway with the appropriate 
Route Table rather than exposing the workload through a public IP.

### Q27. Why should we avoid allowing SSH from 0.0.0.0/0 in production?

**Answer:**

It exposes SSH to the entire Internet and increases the attack surface. In production, I would restrict the SSH source CIDR to the required 
trusted network or administration source.


### Q28. What would you check if traffic is not reaching the destination?

**Answer:**

I would first check the Route Table to verify the traffic has the correct path. Then I would check Security List / NSG rules and other relevant 
network controls.

### Q29. What would you check if subnet creation fails?

**Answer:**

I would verify:

•	Subnet CIDR is within the VCN CIDR.

•	Subnet CIDR does not overlap with existing subnets.

•	Sufficient IP address space is available.



### Q30. Scenario: Private Application Server Needs Internet

**Question:**

A production application server is in a Private Subnet and needs to download updates from the Internet. Would you assign a Public IP?

**Answer:**

No. I would keep the server private and configure a NAT Gateway with the appropriate Route Table so it can initiate outbound Internet connections 
without requiring a Public IP.



### Q31. Scenario: Public Instance Cannot Access Internet

**Question:**

A Compute Instance has a Public IP but cannot access the Internet. What would you check?

**Answer:**

I would verify the subnet Route Table has a 0.0.0.0/0 route to the Internet Gateway. Then I would check Security List / NSG rules and the 
instance's network configuration.


### Q32. Scenario: Production VCN Design

**Question:**

You need to design a production VCN with Load Balancer, Application Servers, and Database Servers. How would you structure it?

**Answer:**

I would use a segmented design:

```
VCN
│
├── Public Subnet
│      ↓
│   Load Balancer
│
└── Private Subnet
       ↓
   Application / Database
```

I would then configure routing and security based on the required traffic flows and keep internal workloads private.



### Q33. Scenario: Application Server Cannot Reach Database

**Question:**

An Application Server in a Private Subnet cannot connect to a Database Server in another subnet. How would you troubleshoot?

**Answer:**

I would check:

1.	Application subnet Route Table

2.	Database subnet Route Table

3.	Security List / NSG rules on both sides

4.	Required database port

5.	Network path and CIDRs

6.	Database listener/service status

I would identify whether the issue is with routing, security rules, or the application/database service.



### Q34. Scenario: Network Team Creates a New Subnet

**Question:**

The Network team wants to create a new subnet in an existing VCN. What would you verify first?

**Answer:**

I would check the VCN CIDR, existing subnet CIDRs, available IP space, future growth requirements, and whether the proposed subnet CIDR overlaps 
with any existing subnet.



### Q35. Scenario: Public Subnet Is Reachable but Application Is Not

**Question:**

The Compute Instance has a Public IP and the route to the Internet Gateway is correct, but the application is still unreachable. What would you 
check next?

**Answer:**

I would check the Security List / NSG for the application port, verify the instance OS firewall, and confirm that the application is running and 
listening on the expected IP and port.



### Q36. Explain how VCN, Subnet, Route Table, Gateway and Security List work together.

**Answer:**

A VCN provides the overall network boundary and IP space. Subnets divide the VCN into network segments. The Route Table determines where traffic 
should go. Gateways provide connectivity to external networks or services. Security Lists/NSGs control whether the required traffic is allowed.

In a real environment, I would design these components together based on the required traffic flow rather than configuring them independently.

Simple flow:

```
Resource
   ↓
Subnet
   ↓
Route Table
   ↓
Gateway / Next Hop
   ↓
Destination

Security List / NSG
        ↓
Controls allowed traffic
```


**One-Minute Interview Revision**

First, I plan the VCN CIDR based on current and future IP requirements and make sure it does not overlap with existing networks. Then I divide the VCN into non-overlapping subnet CIDRs. I generally use Public Subnets for Internet-facing components and Private Subnets for internal workloads. After that, I configure the required Internet Gateway, NAT Gateway if needed, Route Tables and Security Lists based on the traffic requirements. Finally, I verify the subnet CIDRs, route associations and security rules.


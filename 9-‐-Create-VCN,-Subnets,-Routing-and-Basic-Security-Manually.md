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



## 29. Interview Scenarios

### Scenario 1 — Public and Private Subnets

**Question: You have to design a VCN with a public and private subnet. How would you design it?**

**Answer:**

I would first select a non-overlapping VCN CIDR and divide it into separate subnet CIDRs. I would place Internet-facing components in the Public 
Subnet and internal workloads in the Private Subnet. Then I would configure the required Route Tables, Gateways and security rules based on the 
traffic requirements.


### Scenario 2 — Private Server Needs Internet

**Question: A server in a Private Subnet needs to download updates from the Internet. What would you do?**

**Answer:**

I would keep the server private and configure a NAT Gateway with the appropriate Route Table so that the server can initiate outbound Internet 
connections without requiring a Public IP.



### Scenario 3 — Public Subnet Not Working


**Question: A Compute Instance has a Public IP but cannot access the Internet. What would you check?**

**Answer:**

I would check the Subnet Route Table, verify that there is a 0.0.0.0/0 route pointing to the Internet Gateway, and then verify the Security 
List/NSG rules and the instance's network configuration.


### Scenario 4 — CIDR Overlap

**Question: What happens if two subnets have overlapping CIDRs?**

**Answer:**

Subnet CIDRs within the same VCN cannot overlap. I would redesign the subnet ranges and assign separate non-overlapping CIDRs.

## 30. Interview Questions & Answers

### Q1. What is a VCN?

A VCN is a logically isolated virtual network in OCI where cloud resources can be deployed and network connectivity can be configured.

### Q2. What is a subnet?


A subnet is a logical subdivision of a VCN's IP address space.

### Q3. Why do we create multiple subnets?

To provide network segmentation, security, traffic management and IP address organization.

### Q4. Can subnet CIDRs overlap?

No. Subnet CIDRs within the same VCN must not overlap.

### Q5. What is a Public Subnet?

A Public Subnet is used for resources requiring public connectivity when the required routing, public IP and security configuration are in place.

### Q6. What is a Private Subnet?

A Private Subnet is used for resources that should not have direct public Internet exposure.

### Q7. Does a Public Subnet automatically provide Internet access?

No. Appropriate routing, Internet Gateway, Public IP and security rules are also required.

### Q8. What is the purpose of a Route Table?

A Route Table determines where network traffic is sent.

### Q9. What is the purpose of an Internet Gateway?

An Internet Gateway provides a path between the VCN and the public Internet for appropriately configured resources.

### Q10. What is the purpose of a NAT Gateway?

A NAT Gateway allows private resources to initiate outbound Internet connections without requiring public IP addresses.

### Q11. What is a Security List?

A Security List is a virtual firewall at the subnet level that controls ingress and egress traffic using security rules.

### Q12. What is the difference between Route Table and Security List?

Route Table determines where traffic goes, while Security List determines whether traffic is allowed or denied.

### Q13. What is a Regional Subnet?

A Regional Subnet is not restricted to a single Availability Domain and can support resources across Availability Domains in the Region.

### Q14. Why is CIDR planning important?

CIDR planning provides sufficient IP space, supports future growth and prevents overlapping network ranges.





**One-Minute Interview Revision**

First, I plan the VCN CIDR based on current and future IP requirements and make sure it does not overlap with existing networks. Then I divide the VCN into non-overlapping subnet CIDRs. I generally use Public Subnets for Internet-facing components and Private Subnets for internal workloads. After that, I configure the required Internet Gateway, NAT Gateway if needed, Route Tables and Security Lists based on the traffic requirements. Finally, I verify the subnet CIDRs, route associations and security rules.


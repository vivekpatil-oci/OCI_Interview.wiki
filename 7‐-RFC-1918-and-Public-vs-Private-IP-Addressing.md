# Lab — RFC 1918 and Public vs Private IP Addressing

## 1. Objective

In this lab, we will understand **RFC 1918 private IP address ranges**, the difference between **Public and Private IP addresses**, and how private and public IP addresses are used in network communication.

The objective is to understand these concepts from an **OCI networking and interview perspective.**

## 2. What is an IP Address?

An **IP Address** is a unique identifier assigned to a device or network interface for communication over an IP network. 
There are two main categories:

1.	**Public IP Address**

2.	**Private IP Address**


## 3. What is RFC 1918?



**RFC 1918** is a standard defined by the **Internet Engineering Task Force (IETF)** that specifies private IPv4 address ranges. These addresses are intended for use inside private networks and are **not routable directly over the public Internet.**

**The three RFC 1918 private IPv4 ranges are:**





**Private   Range** | **CIDR** | **Address   Range**
-- | -- | --
**10.0.0.0/8** | /8 | 10.0.0.0 –   10.255.255.255
**172.16.0.0/12** | /12 | 172.16.0.0 –   172.31.255.255
**192.168.0.0/16** | /16 | 192.168.0.0 –   192.168.255.255

## 4. Why Do We Use Private IP Addresses?

Private IP addresses are used inside **private networks** such as:

•	Home networks 

•	Office networks 

•	Enterprise networks 

•	Cloud networks 

They can be reused in different private networks because they are **not globally unique.**

**For example:**

**Company A**

Server → 10.0.0.10



**Company B**

Server → 10.0.0.10

Both can use the same private IP because they are in separate private networks.

The original lab also identifies private IPs as addresses used inside local networks and notes that they can be reused across networks. 

## 5. Public IP Address

A **Public IP Address** is an address that is globally unique and can be used for communication over the Internet. 

**Features**

•	**Globally unique**

•	Used for **Internet communication**

•	Can be reachable over the Internet when appropriate network and security controls allow it 

•	Publicly routable 


## 6. Private IP Address

A **Private IP Address** is used inside a private network and is **not directly accessible from the public Internet.**

**Examples:**

192.168.1.1

10.0.0.5

172.16.0.10

## 7. Public IP vs Private IP


**Feature** | **Public   IP** | **Private   IP**
-- | -- | --
**Scope** | Internet /   global | Private   network
**Uniqueness** | Globally   unique | Can be reused
**Internet   Reachability** | Publicly   routable | Not directly   Internet-routable
**Typical   Usage** | Internet-facing   resources | Internal   resources
**Example** | 8.8.8.8 | 10.0.0.5
**Address   Range** | Public   address space | RFC 1918   ranges


## 8. How Private IP Communicates with the Internet

A private IP cannot directly communicate with the public Internet using its private address.

A common flow is:

```
Private IP
   ↓
Router / NAT
   ↓
Public IP
   ↓
Internet
```

For example:

```
Your Device

192.168.1.10
      ↓
Router / NAT
      ↓
Public IP
49.x.x.x
      ↓
Internet
```

The original lab describes this flow as a private IP communicating through a router that converts the traffic to a public IP and sends it to the Internet. 


## 9. RFC 1918 in OCI

In OCI, when designing a **VCN**, we normally select a private CIDR range for the VCN.

For example:

VCN

10.0.0.0/16

Then we can divide the VCN into smaller subnet CIDRs:

```
VCN: 10.0.0.0/16

        ├── Public Subnet
        │      10.0.1.0/24
        │
        └── Private Subnet
               10.0.2.0/24
```  

The important point is that the VCN uses a **private IP address space**, while resources that need Internet-facing connectivity can additionally use appropriate public addressing and gateways.


## 10. Why CIDR Planning Matters

When selecting a private CIDR range, we should consider the existing network environment.

For example:



**Existing Network**

10.0.0.0/16




**New VCN**

10.0.0.0/16

This creates an **overlapping CIDR** situation.

Instead, we should select a non-overlapping range:

**Existing Network**

10.0.0.0/16



**New VCN**

10.1.0.0/16

**Interview Point**

Before creating a VCN, I check the existing network CIDRs to avoid IP address overlap, especially when connectivity with other VCNs or on-premises 
networks is required.


## 11. Public vs Private IP in OCI

Consider an OCI Compute Instance:

```

Compute Instance
       │
       └── Private IP
             │
             ↓
        Internal Network
```

If the instance needs direct Internet-facing connectivity, an appropriate **Public IP** can be associated according to the architecture and subnet design.

For private workloads:

```
Compute Instance
       ↓
Private IP
       ↓
Private Subnet
       ↓
NAT Gateway
       ↓
Internet

```

This allows private resources to initiate outbound Internet connections without requiring them to have a public IP.

## 12. Important Interview Points

**RFC 1918**

Defines private IPv4 address ranges.


**Private IP**

Used inside private networks and is not directly routable over the public Internet.

**Public IP**

Globally unique and publicly routable.


**Private IP Reuse**

The same private IP can exist in different isolated networks.

**CIDR Planning**

Avoid overlapping CIDRs when networks need to communicate.

**NAT**

Allows private resources to communicate with the Internet without directly exposing their private IP addresses.

## 13. Interview Questions & Answers

### Q1. What is RFC 1918?

**Answer:**

RFC 1918 defines the private IPv4 address ranges used inside private networks. These addresses are not directly routable over the public Internet.

### Q2. What are the RFC 1918 private IP ranges?

**Answer:**

•	10.0.0.0/8

•	172.16.0.0/12

•	192.168.0.0/16

### Q3. What is a Private IP address?

**Answer:**

A Private IP is used inside a private network and is not directly accessible or routable over the public Internet.

### Q4. What is a Public IP address?

**Answer:**

A Public IP is a globally unique and publicly routable IP address used for Internet communication.

### Q5. What is the difference between Public IP and Private IP?

**Answer:**

A Public IP is globally unique and publicly routable, whereas a Private IP is used inside private networks and can be reused across different 
isolated networks.

### Q6. Can two different networks use the same Private IP?

**Answer:**

Yes. Private IP addresses can be reused in different isolated networks because they are not globally unique.

### Q7. Can a Private IP directly communicate with the Internet?

**Answer:**

No. A Private IP is not directly routable over the public Internet. A mechanism such as NAT is required for outbound Internet access.

### Q8. How does a Private IP communicate with the Internet in OCI?

**Answer:**

A private resource can use a NAT Gateway for outbound Internet connectivity.

**Flow:**

```
Private Instance
      ↓
Private Subnet
      ↓
NAT Gateway
      ↓
Internet
```


### Q9. Why do we use Private IP addresses?

**Answer:**

Private IPs are used for internal communication, allow address reuse across isolated networks, and reduce the need to assign public IP addresses 
to internal resources.

### Q10. Why don't we assign Public IPs to every Compute Instance?

**Answer:**

Not every workload needs direct Internet exposure. For private workloads, we can use private IPs and provide outbound Internet access through a 
NAT Gateway when required.

### Q11. What is the difference between a Private IP and a Private Subnet?

**Answer:**


A Private IP is an IP address assigned to a network interface, whereas a Private Subnet is a subnet designed for resources that should not have direct public Internet exposure.

### Q12. Does assigning a Public IP automatically make a Compute Instance reachable from the Internet?

**Answer:**

No. Internet reachability also depends on routing and security controls such as the Internet Gateway, Route Table, Security Lists or NSGs, and the 
application listening on the required port.

### Q13. Why is CIDR planning important in OCI?

**Answer:**

CIDR planning helps avoid overlapping IP ranges with existing OCI or on-premises networks, especially when network connectivity will be required.

### Q14. What happens if two networks have overlapping CIDRs?

**Answer:**

CIDR overlap can cause routing ambiguity and connectivity problems when communication between those networks is required.

### Q15. How would you select a CIDR for a new VCN?

**Answer:**
I would first check existing OCI VCNs, on-premises networks, and future connectivity requirements. Then I would select a sufficiently large non-
overlapping CIDR.

### Q16. Why is CIDR overlap a problem for hybrid connectivity?

**Answer:**

If OCI and on-premises networks use overlapping address ranges, routing becomes ambiguous and communication between the networks may not work as 
expected.

### Q17. A Compute Instance has only a Private IP but needs Internet access. What would you configure?

**Answer:**

I would use a NAT Gateway and configure the private subnet's Route Table with the appropriate route to the NAT Gateway. I would also verify the 
required security rules.

### Q18. A private Compute Instance cannot access the Internet even though a NAT Gateway exists. What would you check?

**Answer:**

**I would check:**

1.	Subnet's Route Table

2.	NAT Gateway

3.	Security Lists / NSGs

4.	DNS resolution

5.	Instance-level firewall

6.	Application or OS configuration


I would verify the complete traffic path before identifying the RCA.

### Q19. A new VCN needs to connect to an on-premises network using 10.0.0.0/16. The proposed VCN CIDR is also 10.0.0.0/16. What would you do?

**Answer:**

I would not proceed with that CIDR because it overlaps with the on-premises network. I would coordinate with the network team and select a non-
overlapping CIDR before establishing connectivity.

### Q20. Why is CIDR planning important even if the VCN does not currently connect to another network?

**Answer:**


Because future connectivity requirements may include VCN-to-VCN or on-premises connectivity. Planning non-overlapping CIDRs from the beginning 
avoids redesign later.

### Q21. Why would you use a Private IP for an application server?

**Answer:**

If the application server does not require direct Internet-facing access, I would use a Private IP to keep it internally accessible and reduce 
unnecessary public exposure.

### Q22. What is the difference between NAT Gateway and Public IP from an application perspective?

**Answer:**

A Public IP can provide Internet-facing connectivity when the required routing and security controls are configured. NAT Gateway allows private 
resources to initiate outbound Internet connections without assigning them a Public IP.


## 14. Scenario-Based Interview Questions

### Scenario 1

**You need to create a VCN that will later connect to an on-premises network. What will you check before selecting the VCN CIDR?**

I would first check the existing on-premises and OCI network CIDRs and make sure the new VCN CIDR does not overlap with them.



### Scenario 2

**A Compute Instance has only a private IP but needs to access the Internet. What would you use?**

I would use a **NAT Gateway** so that the private instance can initiate outbound Internet connections without requiring a public IP.



### Scenario 3

**Two VCNs use the same CIDR and you want to connect them. What problem can occur?**

**CIDR overlap** can cause routing ambiguity and connectivity issues. I would redesign the CIDR ranges to avoid overlap before establishing 
connectivity.



### Scenario 4

**Why don't we assign public IPs to every Compute Instance?**

We should avoid unnecessary Internet exposure. For internal workloads, private IPs are preferred, and outbound Internet access can be provided 
through services such as a NAT Gateway when required.



### Scenario: A production application server needs to download updates from the Internet but should not be exposed to inbound Internet traffic. What would you use?

**Answer:**

I would place the server in a private subnet and use a NAT Gateway for outbound Internet access.


```
Application Server
      ↓
Private IP
      ↓
Private Subnet
      ↓
NAT Gateway
      ↓
Internet
```

This provides outbound connectivity without requiring a Public IP on the server.

### Scenario: Two VCNs have overlapping CIDRs and need to communicate. What is your approach?

**Answer:**


I would identify the overlapping ranges and work with the network team to redesign or renumber the CIDRs so that the networks have non-overlapping address spaces before establishing connectivity.

###  Scenario: A Compute Instance has a Public IP but users still cannot connect to the application. What would you check?

**Answer:**

I would check the complete connectivity path:

Public IP → Route Table → Internet Gateway → Security List/NSG → Instance OS Firewall → Application Port

I would identify where the traffic is being blocked before making any configuration change.

###  What is the most important point to remember about RFC 1918 in OCI?

**Answer:**

OCI VCNs commonly use private CIDR ranges, and those ranges should be planned carefully to avoid overlap with existing OCI or on-premises networks, especially when future connectivity is required.


**One-line Interview Answer**

RFC 1918 defines private IPv4 address ranges used within private networks. In OCI, we use private CIDR ranges for VCNs and carefully plan them to 
avoid overlap with existing networks, especially when connectivity to other VCNs or on-premises networks is required.








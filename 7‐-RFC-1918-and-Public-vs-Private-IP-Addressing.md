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

RFC 1918 defines private IPv4 address ranges that are used inside private networks and are not directly routable on the public Internet.

### Q2. What are the RFC 1918 ranges?

10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16.

### Q3. What is a Private IP?

A Private IP is an IP address used inside a private network and is not directly reachable from the public Internet.

### Q4. What is a Public IP?

A Public IP is a globally unique IP address used for communication over the Internet.

### Q5. Can two different networks use the same private IP?

Yes. Private IP addresses can be reused in different isolated networks.

### Q6. Can a private IP directly communicate with the Internet?

No. A private IP is not directly routable over the public Internet. A suitable mechanism such as NAT is required for Internet access.

### Q7. What is the difference between Public IP and Private IP?

A Public IP is globally unique and publicly routable, while a Private IP is used within private networks and can be reused across different 
networks.

### Q8. Why do we use private IP addresses?

We use private IPs for internal communication and to conserve public IPv4 address space.

### Q9. What happens if two networks have overlapping CIDRs?

It can create routing and connectivity problems when we try to establish communication between those networks.


### Q10. Why is CIDR planning important before creating a VCN?

Because we need to avoid overlapping IP ranges with existing networks, especially when VCN-to-VCN or on-premises connectivity is required.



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



**One-line Interview Answer**

RFC 1918 defines private IPv4 address ranges used within private networks. In OCI, we use private CIDR ranges for VCNs and carefully plan them to 
avoid overlap with existing networks, especially when connectivity to other VCNs or on-premises networks is required.








# 1. TCP vs UDP

## **TCP — Transmission Control Protocol**

**TCP (Transmission Control Protocol)** is a **connection-oriented** protocol designed for **reliable and ordered delivery of data.**
Before transmitting application data, TCP establishes a connection between the sender and receiver using a **Three-Way Handshake.**

### **How TCP Works**

The TCP connection is established using:

**SYN → SYN-ACK → ACK**

After the connection is established:

•	TCP assigns **sequence numbers** to data.

•	It uses **acknowledgements (ACKs)** to confirm received data.

•	If data is lost, TCP can **retransmit** it.

•	Data is delivered to the application in the **correct order.**

•	TCP provides mechanisms for **flow control and congestion control.**

### **Where TCP is commonly used**

TCP is used when **reliable data delivery** is important.

Examples:

•	**HTTP / HTTPS**

•	**SSH**

•	**FTP**

•	**SMTP**

•	**IMAP**

•	Database connections such as **Oracle SQLNet**

## UDP — User Datagram Protocol

**UDP (User Datagram Protocol)** is a **connectionless** protocol designed for **speed and low overhead.**

UDP does not establish a connection using a three-way handshake and does not provide TCP-style guarantees for delivery, ordering, or retransmission.

### How UDP Works

•	Data is sent without establishing a connection first.

•	UDP has a **smaller header** than TCP.

•	It does not provide **guaranteed delivery.**

•	It does not guarantee that packets will arrive **in order.**

•	It does not retransmit lost packets at the transport-protocol level.

•	Because of its lower overhead, it is suitable for applications where **speed and low latency** are important.

### Where UDP is commonly used

Examples:

•	**DNS*

•	**DHCP**

•	**Streaming**

•	**VoIP**

•	**Online gaming**



### TCP vs UDP — Key Difference

**Feature** | **TCP** | **UDP**
-- | -- | --
**Connection** | Connection-oriented | Connectionless
**Handshake** | Uses   Three-Way Handshake | No Three-Way   Handshake
**Reliability** | Reliable   delivery mechanisms | Best-effort   delivery
**Ordering** | Maintains   ordered delivery | Does not   guarantee ordering
**Retransmission** | Supports   retransmission | No TCP-style   retransmission
**Speed   / Overhead** | Higher   overhead | Lower   overhead
**Use   Case** | Web, SSH,   file transfer, email | DNS,   streaming, VoIP, gaming

**Question: What is the difference between TCP and UDP?**

**TCP is a connection-oriented and reliable transport protocol that provides ordered delivery and retransmission of lost data. UDP is connectionless and has lower overhead, so it is preferred for applications where speed and low latency are more important than guaranteed delivery.**

# 2. Trust and Untrust Network

## Trust Network

A **Trust Network** refers to an internal network or security zone where resources are considered **trusted** and are protected from direct 
exposure to untrusted external networks.

Examples include:

•	**Application servers**

•	**Database servers**

•	**Internal management systems**

•	**Internal server-to-server communication**

### Characteristics

A trusted network commonly:

•	Uses **private IP addresses.**

•	Is not directly exposed to the public internet.

•	Has **restricted network access.**

•	Uses security controls to allow only required communication.

### OCI Implementation

In OCI, a trusted/internal network can commonly be implemented using:

•	**Private Subnets**

•	**Security Lists**

•	**Network Security Groups (NSGs)**

•	**Private routing**

•	Appropriate gateways for required connectivity

**Example**

A database server can be placed in a **private subnet** and allowed to communicate only with the required application servers.



## Untrust Network

An **Untrust Network** refers to a network or security zone that is exposed to or connected with **external or less-trusted networks**, such as 
the public internet.

Examples include:

•	**Internet-facing web servers**

•	**Public applications**

•	**Public Load Balancers**

### Characteristics

An untrusted/external network generally:

•	May have **public IP connectivity.**

•	Can receive traffic from external users.

•	Has a **higher security exposure.**

•	Requires appropriate **security controls.**

### OCI Implementation

Depending on the architecture, public-facing resources can use:

•	**Public Subnets**

•	**Internet Gateway**

•	**Security Lists / NSGs**

•	**OCI Network Firewall**, where advanced inspection is required



## Trust vs Untrust




**Feature** | **Trust   Network** | **Untrust   Network**
-- | -- | --
**Purpose** | Internal/protected   resources | External/internet-facing   resources
**Typical   IP** | Private IP | May use   public connectivity
**Exposure** | Lower   external exposure | Higher   external exposure
**Examples** | App servers,   DB servers | Public web   applications
**Security** | Restricted   internal access | Stronger   external security controls

**A trusted network is generally an internal and protected network containing resources such as application or database servers. An untrusted network represents an external or internet-facing security zone where traffic comes from less-trusted sources. In OCI, these concepts can be implemented using private or public subnets along with routing and security controls.**

# 3. Firewall

A **Firewall** is a security control that **allows or denies network traffic based on defined rules.**

A firewall can inspect traffic based on parameters such as:

•	**Source**

•	**Destination**

•	**Protocol**

•	**Port**

•	**Security policy**

The main purpose is to prevent **unauthorized network access** while allowing legitimate communication.



## Security List

An OCI **Security List** is a set of** ingress and egress security rules associated with a subnet.**

It controls traffic for VNICs in the subnet that use that Security List.

**Ingress Rules**

**Ingress** rules control **incoming traffic.**

Example:

Allow TCP port **443** from a specific source.

**Egress Rules**

**Egress** rules control **outgoing traffic.**

Example:

Allow TCP traffic to a required destination.



### Stateful and Stateless Rules

OCI security rules can be **stateful or stateless.**

**Stateful**

With a **stateful rule**, when a connection is allowed in one direction, the corresponding return traffic is automatically allowed by the 
connection state.

Example:

If inbound TCP traffic is allowed to a server on port **443**, the corresponding response traffic does not require a separate reverse rule solely 
for the return traffic.

**Stateless**

With a **stateless rule**, the return traffic must be explicitly allowed by the appropriate rule.

**Difference**





**Feature** | **Stateful** | **Stateless**
-- | -- | --
**Connection   tracking** | Yes | No
**Return   traffic** | Automatically   allowed based on connection state | Must be   explicitly permitted
**Configuration** | Simpler | Requires more   explicit rules

## Network Security Group — NSG

A **Network Security Group (NSG)** provides security rules that can be applied to specific **VNICs.**

This allows security rules to be associated with selected resources instead of applying the same security rule set to every resource in a subnet.

**Example**

Suppose we have:

•	Web servers

•	Application servers

•	Database servers

We can create separate NSGs for different security requirements and associate them with the appropriate VNICs.

**Key Point**

**Security List →** Subnet-level association

**NSG →** VNIC-level association

This makes NSGs useful when we need **more granular security control.**



## OCI Network Firewall

**OCI Network Firewall** is a managed, advanced network security service designed for deeper traffic inspection and enterprise security 
requirements.

It can provide capabilities such as:

•	**Traffic inspection**

•	**URL filtering**

•	**Intrusion Prevention**

•	**Advanced security policies**

•	**SSL/TLS inspection capabilities**, depending on the configured use case and policy



**Question: Which firewall are you using in OCI?**

**At the VCN level, we use Security Lists and NSGs for network access control. For advanced traffic inspection and enterprise firewall 
requirements, OCI Network Firewall can be used.**



# 4. Route

A **Route** defines where network traffic should be sent to reach a particular **destination network.**

A route generally contains:

•	**Destination CIDR**

•	**Target type**

•	**Target**

Example:

**Destination:** 0.0.0.0/0

**Target:** Internet Gateway

This means traffic destined for networks outside the VCN's local routes can be sent toward the **Internet Gateway**, subject to the other required 
networking and security configuration.



## Route Table

A **Route Table** is a collection of **route rules** that determines how traffic is forwarded from resources associated with that route table.

**A route rule generally contains:**




**Component** | **Meaning**
-- | --
**Destination   CIDR** | Network   destination
**Target   Type** | Type of next   hop
**Target** | Specific   gateway or routing target

**Examples of Route Targets**

Depending on the architecture, a route table can contain routes to:

•	**Internet Gateway**

•	**NAT Gateway**



•	**Service Gateway**

•	**DRG**

•	**LPG**



**Default Route Table**

When a VCN is created, OCI provides a **default route table** for the VCN.

Additional route tables can be created when different subnets require different routing behavior.

For example:

•	Public subnet → Route through **Internet Gateway**

•	Private application subnet → Route through **NAT Gateway**

•	Private subnet accessing OCI services → Route through **Service Gateway**



### Public Route Table

A public subnet commonly uses a route table containing:

**Destination**: 0.0.0.0/0

**Target**: Internet Gateway


This provides a route toward the internet.

For a resource to actually have public internet connectivity, routing alone is not sufficient; the required **public IP and security rules** must 
also be in place.

### Private Route Table

A private subnet that requires outbound internet connectivity commonly uses:

**Destination:** 0.0.0.0/0

**Target**: NAT Gateway

This allows private resources to initiate outbound internet connections without requiring a public IP on the resource.


**Important Interview Concept**

A **Route Table does not itself provide security.**

It decides **where traffic should go.**

Security Lists, NSGs and firewall policies decide **whether the traffic is allowed.**

So:

**Routing answers "Where should the traffic go?"**

**Security controls answer "Is this traffic allowed?"**

This distinction is very important in OCI networking.



# 5. Gateways

A **Gateway** provides a connectivity path between the VCN and another network or service.

Different OCI gateways serve different purposes.

The main gateways covered here are:

1.	**Internet Gateway**

2.	**NAT Gateway**

3.	**Service Gateway**

4.	**Dynamic Routing Gateway (DRG)**

5.	**Local Peering Gateway (LPG)**



## 5.1 Internet Gateway — IGW

An **Internet Gateway** provides a path between a VCN and the **public internet.**

### Main Purpose

It is commonly used for **public internet connectivity.**

### Common Use Cases

•	**Public web servers**

•	Internet-facing applications

•	Public resources

**Typical Route**


**Destination:** 0.0.0.0/0

**Target:** Internet Gateway


### **Important Requirements**

For a resource to communicate with the internet through an Internet Gateway, the required configuration includes:

•	Appropriate **route rule**

•	Appropriate **public IP connectivity**

•	Required **security rules**

### Important Point

An Internet Gateway **does not provide security by itself.**

Security is controlled through mechanisms such as:

•	**Security Lists**

•	**NSGs**

•	**Firewall policies**



## 5.2 NAT Gateway

A **NAT Gateway (Network Address Translation Gateway)** allows resources in a **private subnet** to initiate connections to the public internet 
without assigning public IP addresses to those resources.

### Main Purpose

Outbound internet connectivity for private resources.

### Common Use Cases

Private servers may need internet access for:

•	**OS updates

•	Package downloads

•	Accessing external APIs

•	Software repositories

**Typical Route**

**Destination:** 0.0.0.0/0

**Target:** NAT Gateway

### Important Points

•	Private resources do **not need public IP addresses.**

•	It is primarily used for **outbound-initiated connectivity.**

•	It does not provide direct inbound internet access to the private resource.

**Interview Answer**

NAT Gateway allows private resources without public IP addresses to initiate outbound connections to the internet. The private subnet uses a route rule with 0.0.0.0/0 pointing to the NAT Gateway.

## 5.3 Service Gateway

A **Service Gateway** provides private access from a VCN to supported **Oracle Cloud services** without sending the traffic through the public 
internet.

### Common Use Case

A private Compute instance needs to access **Object Storage.**

Instead of:

**Private Instance → NAT Gateway → Internet → OCI Service**

the architecture can use:

**Private Instance → Service Gateway → OCI Service**

### Benefits

•	**Private connectivity**

•	No public IP required for the private resource

•	Avoids routing the traffic through the public internet

•	Can reduce the need to use NAT for supported OCI services

### Important Point

A Service Gateway is intended for **supported Oracle services**, not for general internet access.



## 5.4 Dynamic Routing Gateway — DRG

A **Dynamic Routing Gateway (DRG)** is a virtual routing component used to provide connectivity between a VCN and other networks.

Common use cases include:

•	**OCI VCN ↔ On-premises network**

•	**OCI ↔ Remote VCNs**

•	Hybrid connectivity

### Common Connectivity Options

DRG can be used with:

•	**IPSec VPN**

•	**FastConnect**

•	**VCN attachments / remote network connectivity**

**Example**

A company's on-premises data center needs private connectivity to an OCI VCN.

A common architecture is:

**On-Premises → VPN/FastConnect → DRG → VCN**

**Interview Answer**

DRG acts as a virtual routing hub for connecting a VCN with external private networks such as on-premises environments and other VCNs. It is 
commonly used for hybrid connectivity through VPN or FastConnect.



## 5.5 Local Peering Gateway — LPG

A **Local Peering Gateway (LPG)** is used to establish **private connectivity between VCNs in the same OCI region.**

### Main Purpose

VCN-to-VCN private communication within the same region.

**Example**


Production VCN ↔ Shared Services VCN

The communication can use private IP addresses without going through the public internet.

### Important Points

•	Used for **same-region VCN peering.**

•	Traffic uses **private connectivity.**

•	The VCN CIDRs must be **non-overlapping** for normal IP communication.



**Gateway Comparison**




**Gateway** | **Main   Purpose**
-- | --
**Internet   Gateway** | Public   internet connectivity
**NAT   Gateway** | Outbound   internet access for private resources
**Service   Gateway** | Private   access to supported OCI services
**DRG** | Connectivity   to on-premises and other private networks
**LPG** | Same-region   VCN-to-VCN connectivity


**Easy Way to Remember**

**IGW →** Internet

**NAT →** Private subnet → Internet

**Service Gateway →** Private subnet → OCI Services

**DRG →** On-premises / other private networks

**LPG →** VCN ↔ VCN in same region



# 6. Protocol

A **Network Protocol** is a set of rules that defines how devices communicate and exchange data over a network.

**Protocols define things such as:**

•	How data is transmitted

•	How data is received

•	How communication is established

•	How data is transported

•	How network errors are reported

In OCI networking, protocols are important when configuring **Security Lists, NSGs and firewall rules.**



### Common Network Protocols

**TCP**

**TCP** is a **connection-oriented and reliable transport protocol.**

Common examples:

•	**HTTP — Port 80**

•	**HTTPS — Port 443**

•	**SSH — Port 22**

•	**RDP — Port 3389**



**UDP**

**UDP** is a **connectionless transport protocol** with lower overhead.

Common examples:

•	**DNS — Port 53**

•	DHCP

•	Streaming

•	VoIP



**ICMP**

**ICMP (Internet Control Message Protocol)** is used mainly for **network diagnostics and error reporting** rather than application data transfer.

**Example**

**Ping** uses ICMP Echo Request and Echo Reply messages.

ICMP does not use TCP or UDP ports.

This is an important interview point.

### What is the difference between protocol and port?

Answer:

A **protocol** defines how the communication takes place, while a **port** identifies the specific service or application endpoint that is 
communicating. For example, HTTPS uses TCP port 443.



## Interview Questions 

### 1. What is TCP?

TCP is a connection-oriented transport protocol that provides reliable and ordered delivery of data.

### 2. What is UDP?

UDP is a connectionless transport protocol with lower overhead that does not provide TCP-style guarantees for delivery or ordering.

### 3. What is a Three-Way Handshake?

It is the TCP connection-establishment process using SYN, SYN-ACK and ACK messages.

### 4. Why is UDP faster than TCP?

UDP has lower protocol overhead because it does not establish a TCP connection or provide TCP's reliability and retransmission mechanisms.

### 5. Give examples of TCP and UDP applications.

TCP is commonly used by HTTPS, SSH and FTP, while UDP is commonly used by DNS, streaming and VoIP.

### 6. What is a Trust Network?

A trusted network is generally an internal and protected network containing resources that should not be directly exposed to external networks.

### 7. What is an Untrust Network?

An untrusted network represents an external or less-trusted network, such as the public internet or an internet-facing security zone.

### 8. Are Trust and Untrust OCI services?

No. They are security and network architecture concepts used to describe different levels of network trust and exposure.

### 9. What is a Firewall?

A firewall is a security control that allows or denies network traffic based on defined security rules.

### 10. What is a Security List?

A Security List is a set of ingress and egress security rules associated with a subnet.

### 11. What is an NSG?

An NSG provides security rules that can be applied to specific VNICs, giving more granular control over resource-level network access.

### 12. What is the difference between Security List and NSG?

Security Lists are associated with subnets, while NSGs can be associated with specific VNICs. Therefore, NSGs provide more granular security 
control.

### 13. What is a Stateful rule?

A stateful rule tracks the connection state and allows the corresponding return traffic automatically.

### 14. What is a Stateless rule?

A stateless rule does not track connection state, so the required traffic in each direction must be explicitly allowed.

### 15. What is OCI Network Firewall?

OCI Network Firewall is a managed network security service used for advanced firewall capabilities and traffic inspection.

### 16. What is a Route?

A route defines the path or next hop used to forward traffic toward a destination network.

### 17. What is a Route Table?

A Route Table is a collection of route rules that determines how traffic from associated subnets is forwarded.

### 18. What information does a route rule contain?

A route rule generally contains a destination CIDR, target type and target.

### 19. What is the difference between a Route and a Route Table?

A route is an individual forwarding rule, while a route table is a collection of route rules.

### 20. Does a Route Table provide security?

No. A Route Table determines where traffic should go. Security Lists, NSGs and firewall policies determine whether the traffic is allowed.

### 21. What is an Internet Gateway?

An Internet Gateway provides a path between a VCN and the public internet and is commonly used for public internet connectivity.

### 22. What is a NAT Gateway?

A NAT Gateway allows private resources without public IP addresses to initiate outbound connections to the internet.

### 23. What is a Service Gateway?

A Service Gateway provides private access from a VCN to supported Oracle Cloud services without using the public internet.

### 24. What is a DRG?

A DRG is a virtual routing component used to connect VCNs with other private networks, such as on-premises environments and other VCNs.

### 25. What is an LPG?

An LPG provides private connectivity between VCNs in the same OCI region.

### 26. What is the difference between DRG and LPG?

LPG is used for local VCN-to-VCN connectivity within the same region, while DRG provides broader routing connectivity such as on-premises, hybrid 
connectivity and other VCN attachments.

### 27. What is the difference between Internet Gateway and NAT Gateway?

An Internet Gateway is used for public internet connectivity, while a NAT Gateway provides outbound internet connectivity for private resources 
without requiring them to have public IP addresses.

### 28. What is the difference between NAT Gateway and Service Gateway?

NAT Gateway provides outbound access to the public internet, while Service Gateway provides private access to supported Oracle Cloud services.

### 29. What is a network protocol?

A network protocol is a set of rules that defines how devices communicate and exchange data over a network.

### 30. What is ICMP?

ICMP is a network protocol mainly used for diagnostics and error reporting. Ping uses ICMP.

### 31. Does ICMP use a port?

No. ICMP does not use TCP or UDP ports.

### 32. What are the protocol numbers of TCP, UDP and ICMP?

TCP is protocol 6, UDP is protocol 17, and ICMP is protocol 1.

### 33. What is the difference between a protocol and a port?

A protocol defines how communication occurs, while a port identifies a specific service or application endpoint.


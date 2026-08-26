# Basic Networking Concepts

## 1. TCP vs UDP

### TCP – Transmission Control Protocol

TCP is a connection-oriented transport protocol designed for reliable and ordered delivery of data.

Before transmitting application data, TCP establishes a connection using a **Three-Way Handshake:**

```
SYN → SYN-ACK → ACK
```


**TCP provides:**

•	Reliable delivery

•	Ordered data delivery

•	Acknowledgements

•	Retransmission of lost data

•	Flow control

•	Congestion control

**Common TCP Examples**

•	HTTP

•	HTTPS

•	SSH

•	FTP

•	SMTP

•	Database connections



### UDP – User Datagram Protocol

UDP is a **connectionless transport protocol** designed for lower overhead and faster communication.

**UDP does not establish a TCP-style connection and does not guarantee:**

•	Delivery

•	Ordering

•	Retransmission

**Common UDP Examples**

•	DNS

•	DHCP

•	Streaming

•	VoIP

•	Online gaming

**TCP vs UDP**





Feature | TCP | UDP
-- | -- | --
Connection | Connection-oriented | Connectionless
Handshake | Three-Way   Handshake | No TCP   handshake
Reliability | Reliable   delivery | Best-effort   delivery
Ordering | Ordered   delivery | No guarantee
Retransmission | Supported | Not provided   at transport level
Overhead | Higher | Lower
Common Use | HTTPS, SSH,   FTP | DNS, VoIP,   Streaming |


**Q. What is the difference between TCP and UDP?**

**Answer:**

TCP is a connection-oriented and reliable transport protocol that provides ordered delivery and retransmission of lost data.

UDP is connectionless and has lower overhead, so it is preferred for applications where lower latency and faster communication are more important 
than guaranteed delivery.



## 2. Trust and Untrust Network

**Trust Network**

A **Trust Network** generally refers to an internal and protected network where resources have controlled access.

Examples:

•	Application servers

•	Database servers

•	Internal systems

•	Internal server-to-server communication

In OCI, this type of architecture can commonly use:

•	Private Subnets

•	Security Lists

•	NSGs

•	Private routing

•	Required gateways

**Untrust Network**

An **Untrust Network** generally refers to an external or less-trusted network such as the public internet.

**Examples:**

•	Internet-facing applications

•	Public web servers

•	External users

**In OCI, public-facing resources can use:**

•	Public Subnets

•	Internet Gateway

•	Security Lists / NSGs

•	Firewall where required
**Trust vs Untrust**

Feature | Trust   Network | Untrust   Network
-- | -- | --
Purpose | Internal/protected   resources | External/less-trusted   resources
Typical Use | App/DB/internal   systems | Internet-facing   systems
Exposure | Lower   external exposure | Higher   external exposure
Security | Restricted   access | Stronger   external controls


**Q. What are Trust and Untrust Networks?**

**Answer:**

A trusted network is generally an internal and protected network containing resources such as application or database servers.

An untrusted network represents an external or less-trusted network such as the public internet.

Trust and Untrust are **network security concepts**, not separate OCI services.


## 3. Firewall

A **Firewall** is a security control that allows or denies network traffic based on defined rules.

Firewall rules can consider:

•	Source

•	Destination

•	Protocol

•	Port

•	Security policy

The main purpose is to prevent unauthorized network access while allowing required communication.

**Q. What is a Firewall?**

**Answer:**

A firewall is a security control that allows or denies network traffic based on defined security rules such as source, destination, protocol and 
port.

## 4. Security List

An OCI Security List is a collection of **ingress and egress security rules associated with a subnet.**

**Ingress Rules**

Ingress rules control incoming traffic.

**Example:**

Allow TCP port 443 from a specific source.

**Egress Rules**

Egress rules control outgoing traffic.

**Example:**

Allow required traffic to a destination.

**Stateful Rules**

With a stateful rule, when a connection is allowed in one direction, the corresponding return traffic is automatically allowed based on the 
connection state.

**Stateless Rules**

With a stateless rule, connection state is not tracked, so the required traffic in each direction must be explicitly permitted.

**Stateful vs Stateless**

Feature | Stateful | Stateless
-- | -- | --
Connection   tracking | Yes | No
Return   traffic | Automatically   handled based on state | Must be   explicitly allowed
Configuration | Simpler | More explicit


**Q. What is a Security List?**

**Answer:**

A Security List is a set of ingress and egress security rules associated with a subnet. It controls network traffic for resources in that subnet.



## 5. Network Security Group – NSG

A **Network Security Group (NSG)** provides security rules that can be applied to specific VNICs.

NSGs allow us to apply security controls more selectively to resources instead of applying the same security rules to an entire subnet.

**Example**

Suppose we have:

•	Web servers

•	Application servers

•	Database servers

We can use different NSGs based on the security requirements of these resources.

**Key Difference**

**Security List →** Subnet-level

**NSG →** VNIC-level

**Q. What is an NSG?**

**Answer:**

An NSG provides security rules that can be applied to specific VNICs. It provides more granular security control compared with subnet-level 
Security Lists.



## 6. Security List vs NSG


Feature | Security   List | NSG
-- | -- | --
Association | Subnet | VNIC
Scope | Subnet-level | Resource/VNIC-level
Granularity | Broader | More granular
Typical Use | Common subnet   rules | Resource-specific   rules



**Q. What is the difference between Security List and NSG?**

**Answer:**

Security Lists are associated with subnets, while NSGs can be associated with specific VNICs.

Therefore, NSGs provide more granular control over individual resources.



## 7. Route

A **Route** defines where network traffic should be sent to reach a particular destination.

A route rule generally contains:

•	Destination CIDR

•	Target type

•	Target

**Example**

```
Destination: 0.0.0.0/0

Target: Internet Gateway
```

This means traffic matching the default destination can be sent toward the Internet Gateway.

**Q. What is a Route?**

**Answer:**

A route defines the destination network and the target or next hop through which traffic should be forwarded.



## 8. Route Table

A **Route Table** is a collection of route rules that determines how traffic is forwarded from resources associated with that route table.

Common route targets include:

•	Internet Gateway

•	NAT Gateway

•	Service Gateway

•	DRG

•	LPG

**Examples**

**Public subnet:**

0.0.0.0/0 → Internet Gateway

**Private subnet:**

0.0.0.0/0 → NAT Gateway

**Private subnet accessing supported OCI services:**

Required service route → Service Gateway

**Important Interview Concept**

A Route Table determines **where traffic should go.**

It does not decide whether the traffic is allowed.

Security Lists, NSGs and firewall policies control whether traffic is permitted.

**Q. What is a Route Table?**

**Answer:**

A Route Table is a collection of route rules that determines how traffic from associated resources or subnets is forwarded toward its destination.



## 9. Route vs Route Table

Feature | Route | Route   Table
-- | -- | --
Meaning | Individual   routing rule | Collection of   route rules
Contains | Destination   and target | Multiple   route rules
Purpose | Defines one   forwarding path | Controls   routing for associated resources


**Q. What is the difference between a Route and a Route Table?**

**Answer:**

A route is an individual forwarding rule, while a Route Table is a collection of route rules.



## 10. Does a Route Table Provide Security?

No.

A Route Table controls **routing.**

Security Lists, NSGs and firewall policies control **whether traffic is allowed or denied.**

**Easy Way to Remember**

**Route Table →** Where should traffic go?

**Security Controls →** Is the traffic allowed?

**Q. Does a Route Table provide security?**

**Answer:**

No. A Route Table determines where traffic should go, while Security Lists, NSGs and firewall policies determine whether the traffic is allowed.



## 11. OCI Gateways

OCI provides different gateways for different connectivity requirements.

The main gateways relevant to basic networking are:

1.	Internet Gateway

2.	NAT Gateway

3.	Service Gateway

4.	DRG

5.	LPG



### 11.1 Internet Gateway – IGW

An **Internet Gateway** provides a path between a VCN and the public internet.

**Common Use**

•	Public web servers

•	Internet-facing applications

•	Public resources

**Typical Route**


0.0.0.0/0 → Internet Gateway

An Internet Gateway does not provide security by itself. Appropriate Security Lists, NSGs and other security controls are still required.

**Q. What is an Internet Gateway?**

**Answer:**

An Internet Gateway provides a path between a VCN and the public internet and is commonly used for public internet connectivity.



### 11.2 NAT Gateway

A **NAT Gateway** allows resources in a private subnet to initiate outbound connections to the internet without requiring public IP addresses on 
those resources.

**Common Use**

Private resources may need internet access for:

•	OS updates

•	Package downloads

•	External APIs

•	Software repositories

**Typical Route**

0.0.0.0/0 → NAT Gateway

**Important Point**

NAT Gateway is primarily used for **outbound-initiated connectivity.**

It does not provide direct inbound internet access to the private resource.

**Q. What is a NAT Gateway?**

**Answer:**

A NAT Gateway allows private resources without public IP addresses to initiate outbound connections to the internet.



### 11.3 Service Gateway

A Service Gateway provides private access from a VCN to supported Oracle Cloud services without routing the traffic through the public internet.

**Example**

Private Instance → Service Gateway → Object Storage

**Important Point**

Service Gateway is intended for **supported OCI services** and is not used for general internet access.

**Q. What is a Service Gateway?**

**Answer:**

A Service Gateway provides private connectivity from a VCN to supported OCI services without sending the traffic through the public internet.



### 11.4 Dynamic Routing Gateway – DRG

A **Dynamic Routing Gateway (DRG)** is a virtual routing component used to provide connectivity between a VCN and other private networks.

Common use cases include:

•	On-premises connectivity

•	Hybrid connectivity

•	Connectivity to other private networks

**A common architecture is:**

On-Premises → VPN/FastConnect → DRG → VCN

**Q. What is a DRG?**

**Answer:**

A DRG is a virtual routing component used to connect a VCN with other private networks, such as an on-premises environment.



### 11.5 Local Peering Gateway – LPG

An LPG is used for private connectivity between VCNs in the same OCI region.

**Key Point**

LPG → Same-region VCN-to-VCN connectivity

**Q.  What is an LPG?**

**Answer:**

An LPG provides private connectivity between VCNs in the same OCI region.



## 12. Gateway Comparison



Gateway | Main   Purpose
-- | --
Internet   Gateway | Public   internet connectivity
NAT Gateway | Private   subnet → Internet
Service   Gateway | Private   subnet → Supported OCI services
DRG | On-premises /   private network connectivity
LPG | Same-region   VCN-to-VCN connectivity

**Easy Way to Remember**

**IGW →** Internet

**NAT →** Private → Internet

**Service Gateway →** Private → OCI Services

**DRG →** Private Networks

**LPG →** Same-region VCNs



**Q. What is the difference between Internet Gateway and NAT Gateway?**

**Answer:**

An Internet Gateway is used for public internet connectivity, while a NAT Gateway allows private resources without public IP addresses to initiate 
outbound internet connections.



**Q. What is the difference between NAT Gateway and Service Gateway?**

**Answer:**

NAT Gateway provides outbound connectivity from private resources to the public internet.

Service Gateway provides private connectivity from a VCN to supported OCI services.



**Q. What is the difference between DRG and LPG?**

**Answer:**

LPG is used for private connectivity between VCNs in the same region, while DRG is used for broader private network connectivity such as on-
premises or hybrid connectivity.



## 13. Network Protocol

A **Network Protocol** is a set of rules that defines how devices communicate and exchange data over a network.

Protocols define:

•	How communication is established

•	How data is transmitted

•	How data is received

•	How network errors are handled

Protocols are important when configuring Security Lists, NSGs and firewall rules.



**Common Protocols**

**TCP**

Connection-oriented and reliable.

Examples:

•	HTTPS – TCP 443

•	SSH – TCP 22

•	HTTP – TCP 80

**UDP**

Connectionless and lower overhead.

Examples:

•	DNS – UDP 53

•	DHCP

•	VoIP

**ICMP**

ICMP is mainly used for network diagnostics and error reporting.

Example:

**Ping → ICMP Echo Request / Echo Reply**

ICMP does not use TCP or UDP ports.



## 14. Protocol vs Port

A **protocol** defines how communication occurs.

A **port** identifies a specific service or application endpoint for TCP or UDP communication.

**Example**

HTTPS → TCP → Port 443

Here:

•	HTTPS = Application/service

•	TCP = Transport protocol

•	443 = Port

**Q. What is the difference between a protocol and a port?**

**Answer:**

A protocol defines how communication takes place, while a port identifies a specific service or application endpoint.

For example, HTTPS commonly uses TCP port 443.




**Q. What is ICMP?**

**Answer:**

ICMP is a network protocol mainly used for network diagnostics and error reporting. Ping uses ICMP.



**Q. Does ICMP use a port?**

**Answer:**

No. ICMP does not use TCP or UDP ports.



## Scenario-Based Interview Questions

### Scenario 1: SSH Connectivity Issue

**Question:**

A Compute instance is not reachable through SSH. What would you check?


**Answer:**



I would check the connectivity path step by step:

1.	Confirm the instance is running.


2.	Verify the source and destination.

3.	Check the Route Table.

4.	Check Security List ingress rules.

5.	Check NSG rules if applicable.

6.	Verify TCP port 22 is allowed.

7.	Check the operating system firewall.

8.	Verify the SSH service is running.

I would identify the failing layer before making any changes.



### Scenario 2: Private Instance Cannot Access Internet

**Question:**

A private Compute instance cannot access the internet. How would you troubleshoot it?

**Answer:**

I would verify:

1.	The instance is in a private subnet.

2.	The subnet's Route Table has:

0.0.0.0/0 → NAT Gateway

3.	The NAT Gateway is available.

4.	Required egress traffic is allowed by the Security List.

5.	NSG rules are not blocking the traffic.

6.	The operating system firewall is not blocking the traffic.



### Scenario 3: Public Application is Not Reachable

**Question:**

A public application is not reachable from the internet. What would you check?

**Answer:**

I would check:


1.	Public IP connectivity.


2.	Route Table.

3.	Internet Gateway.

4.	0.0.0.0/0 → Internet Gateway route.

5.	Security List ingress rules.

6.	NSG ingress rules.

7.	Required application port.

8.	Operating system firewall.

9.	Application/service status.



### Scenario 4: Application Server Cannot Reach Database

**Question:**

An application server cannot connect to the database. How would you troubleshoot it?

**Answer:**

I would identify the source IP, destination IP, protocol and database port.

Then I would check:

1.	Route Table.

2.	Security List.

3.	NSG.

4.	Required database port.


5.	Operating system firewall.

6.	Database service status.

7.	Whether the database is listening on the expected port.

### Scenario 5: Route Exists but Traffic Fails

**Question:**

A route exists, but the application is still unable to communicate. What would you check?

**Answer:**

A route alone does not guarantee connectivity.

I would check:

•	Correct Route Table association

•	Destination CIDR

•	Route target

•	Security List

•	NSG

•	Firewall

•	Source and destination

•	Protocol and port

•	Operating system firewall

•	Application/service status



### Scenario 6: Security Rule Allows Traffic but Application Fails

**Question:**

The Security List allows the required port, but the application is still not reachable. What would you check?

**Answer:**

I would check other layers because Security List is only one part of the connectivity path.

I would verify:

•	Route Table

•	NSG

•	Firewall

•	Operating system firewall

•	Application/service status

•	Listening port

•	Source and destination



## Basic Network Troubleshooting Approach

For a network connectivity issue, I would follow a structured approach:

**Step 1 – Identify**

•	Source

•	Destination

•	Protocol

•	Port

**Step 2 – Check Routing**

•	Route Table

•	Destination

•	Target

•	Gateway

**Step 3 – Check Security**

•	Security List

•	NSG

•	Firewall

**Step 4 – Check Server**

•	OS firewall

•	Service status

•	Listening port

**Step 5 – Check Application**

•	Application status

•	Configuration

•	Dependencies

**Easy Troubleshooting Flow**

Source → Destination → Protocol/Port → Route → Security → Server → Application



## Quick Revision



Concept | Remember
-- | --
TCP | Reliable,   connection-oriented
UDP | Connectionless,   lower overhead
Trust | Internal/protected
Untrust | External/less   trusted
Security List | Subnet-level   security
NSG | VNIC-level   security
Stateful | Return   traffic handled based on connection state
Stateless | Traffic must   be explicitly permitted
Route | Individual   forwarding rule
Route Table | Collection of   routes
IGW | Public   Internet
NAT | Private →   Internet
Service   Gateway | Private → OCI   Services
DRG | Private/Hybrid   network connectivity
LPG | Same-region   VCN connectivity
ICMP | Diagnostics /   Ping
Port | Service/application   endpoint


**Key Interview Rule**

Routing decides where traffic goes.

Security controls decide whether traffic is allowed.

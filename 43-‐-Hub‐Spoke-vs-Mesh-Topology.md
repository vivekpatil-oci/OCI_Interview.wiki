# Hub-Spoke vs Mesh Topology

## Introduction

In OCI, organizations often connect multiple **VCNs** to enable communication between applications, databases, and on-premises environments.

Two common network architectures are:

```
•	Hub-Spoke Topology

•	Mesh Topology
```

The primary difference is how **traffic flows, routing is managed, and security inspection is performed.**

When **Stateful Firewalls** are involved, **symmetric and asymmetric routing** become especially important.

## 1. Hub-Spoke Topology

A **Hub-Spoke topology** is a centralized architecture where communication between Spoke VCNs passes through a central **Hub VCN.**

Each Spoke connects to the Hub instead of maintaining direct connectivity with every other Spoke.

The Hub can host shared network and security services such as:

```
•	Firewall / Security Appliance

•	DRG

•	NAT Gateway

•	Bastion Host

•	DNS

•	Other shared network services
```

The Spoke VCNs typically contain application servers, database servers and business workloads.



## Traffic Flow in Hub-Spoke

Assume **Spoke VCN-1** needs to communicate with **Spoke VCN-2.**

```
Spoke VCN-1
     │
     ▼
Hub VCN
     │
     ▼
Stateful Firewall
     │
     ▼
Spoke VCN-2
     │
     ▼
Response
     │
     ▼
Same Firewall
     │
     ▼
Hub VCN
     │
     ▼
Spoke VCN-1
```

The request and response follow the **same network path.**

This is called **Symmetric Routing.**


## 2. Symmetric Routing

Symmetric routing means that the **forward traffic and return traffic follow the same path.**

Request:

```
Client
  ↓
Hub Firewall
  ↓
Server
```


**Response:**

```
Server
  ↓
Hub Firewall
  ↓
Client
```

Because both directions pass through the same firewall, the firewall can maintain complete session information.

### Why is this important?

A Stateful Firewall maintains information about an active connection, such as:

```
•	Client IP

•	Server IP

•	Source Port

•	Destination Port

•	TCP Session State
```

When the response comes back through the same firewall, the firewall can match it with the existing session.

###  Advantages of Hub-Spoke

•	Centralized security

•	Simplified routing

•	Centralized policy enforcement

•	Easier monitoring

•	Shared network services

•	Easy to scale

•	Easier troubleshooting

The main advantage is that security and network services can be centrally managed through the Hub.

### Disadvantages of Hub-Spoke

•	Every packet passes through the Hub.

•	It introduces an additional network hop.

•	It can introduce slightly higher latency.

•	The Hub becomes a critical component and should be designed for high availability.


## 3. Mesh Topology

A **Mesh topology** is a distributed architecture where VCNs communicate directly with each other.

There is **no central Hub.**

**For example:**

```
VCN-A
 │
 ├──────── VCN-B
 │
 └──────── VCN-C
``` 

This can reduce latency because traffic can take a direct path, but routing and security management become more complex.

## 4. Asymmetric Routing in Mesh

Assume **VCN-A** communicates with **VCN-C.**

**Forward Path**

```
VCN-A
  ↓
Firewall-A
  ↓
VCN-C
```

Firewall-A creates a session for the traffic.


**Return Path**

```
VCN-C
  ↓
Firewall-C
  ↓
VCN-A
```

The response reaches **Firewall-C instead of Firewall-A.**

Firewall-C has not seen the original request and therefore does not have the corresponding session information.

The result can be:

```
Session Not Found
       ↓
Packet Dropped
```

This is an example of **Asymmetric Routing.**


## 5. What is Asymmetric Routing?

**Asymmetric Routing** occurs when the forward/request path and the return/response path between two endpoints use **different network paths.**

**Example:**

```
Forward:

Client
  ↓
Firewall-A
  ↓
Server
```

```

Return:

Server
  ↓
Firewall-B
  ↓
Client
```

Firewall-A created the session, but Firewall-B receives the response.

```
Firewall-B
    ↓
Session Not Found
    ↓
Packet Dropped
```

## 6. Why Does a Stateful Firewall Drop the Packet?

A Stateful Firewall maintains a **session table.**

**For example:**

```
Client IP

Server IP

Source Port

Destination Port

TCP Session State
```

When the response packet arrives, the firewall checks its session table.

If the response reaches a different firewall, that firewall may not have the original session.

**Therefore:**

```
No Matching Session
        ↓
Packet Dropped
```

This is why **Stateful Firewalls require symmetric routing.**


## 7. Can Hub-Spoke Also Have Asymmetric Routing?

**Yes.**

Hub-Spoke does not automatically guarantee symmetric routing.


For example, if route tables are incorrectly configured and the return traffic bypasses the Hub Firewall:

```
Forward:

Spoke-1
   ↓
Hub
   ↓
Firewall
   ↓
Spoke-2
```

```
Return:

Spoke-2
   ↓
Direct/Alternate Path
   ↓
Spoke-1
```

The return traffic bypasses the firewall.

This can create asymmetric routing even in a Hub-Spoke architecture.

Therefore, **asymmetric routing is caused by the routing configuration, not simply by the topology itself.**


## 8. Hub-Spoke vs Mesh



**Feature** | **Hub-Spoke** | **Mesh**
-- | -- | --
Architecture | Centralized | Distributed
Connectivity | Through Hub | Direct between VCNs
Security | Centralized inspection | Distributed inspection
Routing Complexity | Simple | Complex
Latency | Slightly higher | Lower
Scalability | High | Limited as peerings increase
Management | Easier | More complex
Firewall Visibility | Better session visibility | Higher asymmetric-routing risk




## 11. Real-Time Troubleshooting

**Scenario 1: Application Connection Is Established but Response Is Dropped**

**Problem**

An application in one VCN sends traffic successfully to another VCN, but the response does not reach the source.

**What I Check**

I check the **forward and return traffic paths.**

I verify:

```
•	VCN route tables

•	DRG routing

•	Hub/Spoke routing

•	Firewall path

•	Return route

•	Whether the response is bypassing the firewall
```

**Root Cause**

If the request passes through **Firewall-A** but the response reaches **Firewall-B**, the traffic is asymmetric.

Firewall-B does not have the original session information, so the response can be dropped.

**Resolution**

I correct the routing so that the request and response follow the same firewall path.

**Interview Explanation**

If the request reaches the destination but the response is dropped, I check for asymmetric routing. With a stateful firewall, I verify that both forward and return traffic pass through the same firewall. If the return path bypasses the original firewall, I correct the routing.


## 12. Real-Time Troubleshooting – Hub-Spoke

**Scenario 2: Spoke-to-Spoke Communication Is Failing**

**Problem**

Spoke-1 can send traffic toward Spoke-2, but the connection is not completing.

**What I Check**

I verify:

```
1.	Spoke-1 route table

2.	Hub routing

3.	Firewall path

4.	Spoke-2 route table

5.	Return route from Spoke-2

6.	Whether both directions use the same firewall
```

**Root Cause**

A common issue is an incorrect return route that sends traffic through an alternate path.

**Resolution**

I correct the route so that the return traffic follows the same Hub and firewall path.


## 13. Real-Time Troubleshooting – Mesh

**Scenario 3: Mesh Communication Fails Only for Stateful Firewall Traffic**

**Problem**

The forward traffic reaches the destination, but the response is dropped.

**What I Check**

I compare:

```
Forward Path

vs

Return Path
```

I identify whether different firewalls are handling the two directions.

**Root Cause**

The traffic is asymmetric and the return firewall does not have the original session.

**Resolution**

I make the routing path symmetric so that both directions pass through the same stateful firewall.

## 14. Important Production Checks

When troubleshooting this type of issue, I focus on:

```
•	Forward route

•	Return route

•	Route Tables

•	DRG routing

•	Firewall path

•	Stateful session

•	Alternate routes

•	Whether traffic bypasses the security appliance
```

The primary objective is to ensure:

```
Forward Path = Return Path
```

when stateful firewall inspection is required.


## 15. Best Practices

```
•	Keep forward and return traffic on the same path.

•	Centralize security inspection through the Hub where required.

•	Configure DRG and VCN route tables carefully.

•	Avoid alternate return paths that bypass the firewall.

•	Design the Hub for high availability.

•	Verify routing changes before applying them.
```

## Interview Questions

**What is the difference between Hub-Spoke and Mesh topology?**

In Hub-Spoke, communication between Spoke VCNs goes through a centralized Hub, where shared network and security services can be deployed. In Mesh, VCNs communicate directly with each other without a central Hub. Hub-Spoke is easier to manage centrally, while Mesh can provide lower latency but introduces more routing complexity.

**What is symmetric routing?**

Symmetric routing means that forward and return traffic follow the same network path. It is important when stateful firewalls are involved because the same firewall needs to see both directions of the session.

**What is asymmetric routing?**

Asymmetric routing occurs when forward and return traffic take different network paths. With a stateful firewall, this can cause the return packet to reach a firewall that does not have the original session, resulting in packet drops.

**Can Hub-Spoke have asymmetric routing?**

Yes. Hub-Spoke does not automatically guarantee symmetric routing. If route tables are incorrectly configured and the return traffic bypasses the Hub Firewall, asymmetric routing can occur.

**Why does a stateful firewall drop an asymmetric return packet?**

Because the firewall receiving the return packet may not have the original session in its session table. It cannot match the response with an existing session, so it can drop the packet.

**Which topology is easier to manage?**

Hub-Spoke is generally easier to manage because routing and security inspection can be centralized through the Hub.

**Why can Mesh have routing complexity?**

Because VCNs have multiple direct connectivity paths. As the number of peerings increases, route management and security inspection become more complex.

## Interview Scenario

### Interviewer: Application traffic is reaching the destination, but the response is getting dropped by the firewall. How will you troubleshoot?

First, I will check whether the traffic is symmetric. I will compare the forward and return paths. If the request passed through Firewall-A but the response is coming through Firewall-B, that indicates asymmetric routing. Since the firewalls are stateful, Firewall-B may not have the original session. I would then review the VCN and DRG route tables and correct the return route so both directions pass through the same firewall.

### Interviewer: Your Hub-Spoke architecture is still showing asymmetric routing. How is that possible?

Hub-Spoke provides a centralized architecture, but it does not automatically guarantee symmetric routing. If the route tables have an alternate return path that bypasses the Hub Firewall, asymmetric routing can still occur. So I would verify both forward and return routes.

### Interviewer: Which is better, Hub-Spoke or Mesh?

It depends on the requirement. For enterprise environments where centralized security, governance and easier management are important, Hub-Spoke is generally preferred. Mesh can provide direct connectivity and lower latency, but routing and security management become more complex as the environment grows.


## Interview-Ready Explanation

In OCI, when multiple VCNs need to communicate, we can use architectures such as Hub-Spoke or Mesh. In a Hub-Spoke architecture, the Spoke VCNs communicate through a central Hub, where we can place shared services such as firewalls, DRG and other network services. This gives us centralized security inspection and simpler routing.

When stateful firewalls are involved, I make sure the routing is symmetric, meaning the request and response follow the same firewall path. If the request passes through Firewall-A but the response comes through Firewall-B, Firewall-B may not have the original session information and can drop the packet.

Mesh provides direct connectivity between VCNs without a central Hub, but it introduces more routing and security complexity. Also, asymmetric routing is not limited to Mesh. It can happen in Hub-Spoke as well if the route tables create an alternate return path that bypasses the firewall.
So during troubleshooting, my main focus is to compare the forward and return paths, check VCN and DRG routing, verify the firewall path and make sure stateful firewall traffic follows a symmetric path.


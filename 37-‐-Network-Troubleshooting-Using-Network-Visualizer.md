# Network Troubleshooting Using Network Visualizer

## Network Visualizer

**Network Visualizer** is an OCI networking tool that provides a graphical view of the network topology. In a production environment, I use it to understand how **VCNs, subnets, gateways, route tables, security components, and network connections** are related to each other while troubleshooting connectivity issues.

It is particularly useful when the network architecture is complex and I need to quickly understand the connectivity path and identify missing or incorrectly configured networking components.

## Accessing Network Visualizer

1.	Sign in to the **OCI Console.**

2.	Go to **Networking → Network Visualizer.**

3.	Select the required **Compartment.**

4.	Review the displayed network topology.

The topology provides a graphical representation of the available networking resources and their relationships.

## Network Components I Check

While troubleshooting, I use the topology to verify the relevant components, such as:

```
•	VCNs

•	Public and Private Subnets

•	Internet Gateway

•	NAT Gateway

•	Service Gateway

•	DRG

•	LPG

•	Route Tables

•	Security Lists

•	FastConnect

•	IPSec VPN connections
```

These components help me understand how the source and destination networks are connected.


## Real-Time Troubleshooting Approach

When I receive a network connectivity issue, I first identify the source and destination and then use Network Visualizer to understand the network 
topology.

My troubleshooting approach is:

**Source → Subnet → Route Table → Gateway/Network Connection → Destination**

At each stage, I verify whether the expected configuration and connectivity are present.


### VCN-to-VCN Connectivity Issue

If resources in two VCNs are unable to communicate, I check:

```
1.	Whether the VCNs have the expected connectivity through DRG or LPG.

2.	Whether the required route table association is correct.

3.	Whether the route table has the required destination route.

4.	Whether the route points to the correct networking component.

5.	Whether the required traffic is permitted by the Security List or NSG.
```

This helps identify whether the issue is related to **connectivity, routing, or security configuration.**

### Internet Connectivity Issue

If a resource cannot communicate with the internet, I first identify whether it is in a public or private subnet.

For a public subnet, I verify:

```
•	Internet Gateway exists.

•	Route table has the required default route.

•	The default route points to the Internet Gateway.

•	Required security rules allow the traffic.
``` 


**For example:**

```
0.0.0.0/0 → Internet Gateway
```

These checks help identify common routing and security issues affecting internet connectivity.

### Private Instance Connectivity Issue

For a private instance that requires external connectivity, I verify:

```
•	NAT Gateway is available when internet access is required.

•	Service Gateway is available when private access to supported OCI services is required.

•	The subnet route table points to the correct gateway.

•	The correct route table is associated with the subnet.

•	Required security rules allow the traffic.
```

**For example, for internet access through NAT:**

```
0.0.0.0/0 → NAT Gateway
```


The important point is to verify that the private subnet has the correct route towards the required gateway.


### Hub-and-Spoke Connectivity

In a Hub-and-Spoke architecture, I use Network Visualizer to verify the overall relationship between the **Hub VCN, Spoke VCNs and DRG 
connections.**

**I specifically check:**

```
•	Required VCNs are attached to the DRG.

•	DRG connections are present.

•	Spoke route tables contain the required routes.

•	The routing relationship between the Hub and Spoke is correct.

•	Required traffic is permitted by the security configuration.
```

This gives me a quick graphical understanding of whether the expected Hub-and-Spoke connectivity is in place.


## What I Check During Troubleshooting

When using Network Visualizer, I mainly focus on four areas:

**1. Network Connectivity**

```
•	Are the source and destination networks connected?

•	Is the expected DRG/LPG connection present?

•	Are the required gateways available?
```

**2. Routing**

```
•	Is the correct route table associated with the subnet?

•	Is the destination CIDR present?

•	Is the next hop correct?
```

**3. Security**

```
•	Are the required Security List rules present?

•	Are NSG rules affecting the traffic?

•	Is the required protocol and port allowed?
```

**4. Subnet and Gateway**

```
•	Is the resource in the expected subnet?

•	Is the subnet public or private?

•	Is the correct gateway being used?
```

## Network Visualizer and Path Analysis

Network Visualizer is used primarily to **visualize the network topology and relationships.**

If the topology appears correct but I need detailed **path or reachability validation**, I use the appropriate OCI path-analysis tool.

The detailed Path Analyzer troubleshooting is covered separately.

## Interview Questions & Scenario

### Q1. What is Network Visualizer?

**Answer:**

Network Visualizer is an **OCI networking tool that provides a graphical view of the network topology**.

It helps me understand the relationships between **VCNs, subnets, gateways, route tables, security components, and network connections** while 
troubleshooting connectivity issues.

It is especially useful when the network architecture is complex and I need to quickly understand the connectivity path.

### Q2. What is the main benefit of Network Visualizer?

**Answer:**

The main benefit is that it provides a **graphical view of the OCI network topology**.

This makes it easier to understand complex network relationships and identify missing or incorrectly configured networking components.

### Q3. What network components can you review using Network Visualizer?

**Answer:**

Network Visualizer provides a **graphical view of the OCI network topology**, so I can review the relationships between different networking 
components.

The main components I can review are:

```
VCN → Public/Private Subnet → Internet Gateway → NAT Gateway → Service Gateway → DRG → LPG → Route Table → Security List → FastConnect → IPSec VPN
```

These components help me understand **how the source and destination networks are connected** and identify missing or incorrectly configured 
connectivity components.



### Q4. How do you access Network Visualizer in OCI?

**Answer:**

I would go to:

```
OCI Console → Networking → Network Visualizer → Select Compartment → Review Network Topology
```

The topology then provides a graphical representation of the available networking resources and their relationships.


### Q5. How do you use Network Visualizer during connectivity troubleshooting?

**Answer:**

When I receive a connectivity issue, I first identify the **source and destination**.

Then I use Network Visualizer to understand the network topology and follow the connectivity relationship:

```
Source → Subnet → Route Table → Gateway / Network Connection → Destination
```

At each stage, I verify whether the expected configuration and connectivity are present.



### Q6. What are the main areas you check using Network Visualizer?

**Answer:**

I mainly focus on four areas:


```
Network Connectivity → Routing → Security → Subnet and Gateway
```

I verify the network connection, route table association, destination CIDR, next hop, Security List/NSG rules, subnet type, and required gateway.



### Q7. How would you troubleshoot VCN-to-VCN connectivity using Network Visualizer?

**Answer:**

I would first use Network Visualizer to understand the **connectivity relationship between the two VCNs**.

First, I would verify whether the expected connectivity through **DRG or LPG** is present. Then I would check the **Route Table associated with the source subnet**, confirm that the required **destination route** exists, and verify that the route points to the **correct next hop/networking component**.

After routing is verified, I would check the **Security List or NSG rules** to confirm that the required traffic is permitted.

The troubleshooting flow is:

```
DRG/LPG Connectivity → Route Table Association → Destination Route → Correct Next Hop → Security List/NSG
```

This helps me identify whether the issue is related to **VCN connectivity, routing, or security configuration**. 


### Q8. What would you check if two VCNs cannot communicate?

**Answer:**

If two VCNs cannot communicate, I would first verify whether the expected **DRG or LPG connection** between them is present.

Then I would check the complete routing and security path:

```
DRG/LPG Connection → Route Table → Destination CIDR → Next Hop → Security List/NSG
```

I would verify that the **correct destination CIDR** is configured in the Route Table and that the route points to the **correct next 
hop/networking component**.

Finally, I would verify that the **Security List/NSG rules permit the required traffic**.

This helps me identify whether the issue is due to **missing VCN connectivity, incorrect routing, or security configuration**. 



### Q9. How would you troubleshoot internet connectivity using Network Visualizer?

**Answer:**

First, I would identify whether the resource is in a **Public or Private Subnet**.

For a Public Subnet, I would verify:

```
Internet Gateway → Default Route → Security Rules
```

For a Private Subnet, I would verify:

```
NAT Gateway → Default Route → Security Rules
```

This helps me identify common routing and security issues affecting internet connectivity.

### Q10. What route would you expect for internet access from a Public Subnet?

**Answer:**

For a Public Subnet, I would verify that the Route Table contains:

```
0.0.0.0/0 → Internet Gateway
```


I would also verify that the required security rules allow the traffic.

### Q11. What route would you expect for internet access from a Private Subnet?

**Answer:**

For internet access from a Private Subnet, I would verify that the Route Table contains:

```
0.0.0.0/0 → NAT Gateway
```

I would also verify that the NAT Gateway is available and the required security rules allow the traffic.

### Q12. How would you troubleshoot Hub-and-Spoke connectivity using Network Visualizer?

**Answer:**

I would first use Network Visualizer to understand the **overall relationship between the Hub VCN, Spoke VCNs, and DRG connections**.

Then I would verify whether the required VCNs are **attached to the DRG** and whether the expected **DRG connections** are present.

After that, I would check the **Spoke Route Tables** to confirm that the required destination routes are configured and that the routing relationship between the Hub and Spoke is correct.

Finally, I would verify the **Security List/NSG rules** to ensure that the required traffic is permitted.

The troubleshooting flow is:

```
VCNs Attached to DRG → DRG Connections → Spoke Route Tables → Required Routes → Hub-Spoke Routing → Security Configuration
```

This helps me quickly identify whether the issue is related to **DRG connectivity, routing, or security configuration**. 



### Q13. What would you check if a Spoke VCN cannot communicate with the Hub?

**Answer:**

If a Spoke VCN cannot communicate with the Hub, I would troubleshoot the **Hub-and-Spoke connectivity path layer by layer**.

First, I would verify that the **Spoke VCN is correctly attached to the DRG** and that the required **DRG connection** is present.

Then I would check the **Spoke Route Table** and verify that the required **destination route** is configured correctly. I would also verify the 
**routing relationship between the Hub and Spoke**.

Finally, I would check the **Security List/NSG rules** to confirm that the required traffic is permitted.


The troubleshooting flow is:

```
DRG Attachment → DRG Connection → Spoke Route Table → Destination Route → Hub/Spoke Routing Relationship → Security List/NSG
```

This helps me identify whether the issue is caused by a **missing DRG connection, incorrect routing, or security configuration**. 


### Q14. Does Network Visualizer perform detailed path validation?

**Answer:**

No.

Network Visualizer is primarily used to **visualize the network topology and relationships**.

If I need detailed **path or reachability validation**, I use the appropriate OCI path-analysis functionality separately.



### Q15. What is the difference between Network Visualizer and Path Analysis?

**Answer:**

**Network Visualizer →** Provides a graphical view of the network topology and relationships.

**Path Analysis →** Used when detailed **path or reachability validation** is required.

So, I use Network Visualizer to understand the overall architecture and the separate path-analysis functionality for detailed reachability 
validation.


### Q16. How would you use Network Visualizer for a complex production network?

**Answer:**

In a complex production network, I would first identify the **source and destination** and use Network Visualizer to understand the overall 
network topology.

Then I would trace the connectivity relationship layer by layer:

```
VCN → Subnet → Route Table → Gateway / Network Connection → Security
```

For **VCN-to-VCN communication**, I would additionally verify the **DRG/LPG connectivity, DRG connections, and required routes**.

For **internet connectivity**, I would verify the appropriate gateway based on the subnet type:

```
Public Subnet → Internet Gateway

Private Subnet → NAT Gateway
```

Finally, I would verify the relevant **Security List/NSG configuration** to ensure that the required traffic is permitted.

This approach gives me a **clear graphical understanding of the production network** and helps me identify missing or incorrectly configured 
connectivity components. 


### Q17. Scenario: VCN-to-VCN Connectivity Is Not Working

**Question:**

Two VCNs are unable to communicate. How would you troubleshoot the issue using Network Visualizer?

**Answer:**

I would first use **Network Visualizer** to understand the overall relationship and connectivity between the two VCNs.

Then I would verify the connectivity path layer by layer:

```
DRG/LPG Connectivity → Route Table Association → Destination CIDR → Next Hop → Security List/NSG
```

First, I would confirm that the expected **DRG or LPG connection** exists. Then I would verify that the **correct Route Table is associated** with 
the source subnet, the required **destination CIDR** is present, and the route points to the **correct next hop**.

Finally, I would check the **Security List/NSG rules** to ensure that the required traffic is permitted.

This helps me identify whether the failure is caused by a **missing network connection, incorrect route, or security rule**. 


### Q18. Scenario: Public Instance Cannot Access the Internet

**Question:**

A resource in a Public Subnet cannot access the internet. What would you check?

**Answer:**

If a resource in a Public Subnet cannot access the internet, I would first verify the **Public Subnet's connectivity path to the Internet 
Gateway**.

I would check:

```
Public Subnet → Route Table → 0.0.0.0/0 → Internet Gateway → Security Rules
```

First, I would confirm that the **Internet Gateway exists** and that the Public Subnet is associated with the **correct Route Table**.

Then I would verify that the Route Table contains the required default route:

```
0.0.0.0/0 → Internet Gateway
```

Finally, I would check the required **Security List/NSG rules** to ensure that the traffic is permitted.

This helps me identify whether the issue is related to the **Internet Gateway, Route Table, default route, or security configuration**. 


### Q19. Scenario: Private Instance Cannot Access the Internet

**Question:**

A Private Instance cannot access the internet. How would you troubleshoot it?

**Answer:**


If a Private Instance cannot access the internet, I would first verify the **NAT Gateway and the Route Table configuration**, because a Private 
Subnet uses a NAT Gateway for outbound internet access.



I would check the connectivity path:

```
Private Subnet → Route Table → 0.0.0.0/0 → NAT Gateway → Internet → Security Rules
```

First, I would confirm that the **NAT Gateway is available** and that the Private Subnet is associated with the **correct Route Table**.

Then I would verify that the Route Table contains the required default route:

```
0.0.0.0/0 → NAT Gateway
```

Finally, I would check the required **Security List/NSG rules** to ensure outbound traffic is permitted.

This helps me identify whether the issue is related to the **NAT Gateway, Route Table/default route, or security configuration**. 

### Q20. Scenario: Network Topology Looks Correct but Connectivity Still Fails

**Question:**

Network Visualizer shows the expected topology, but connectivity is still failing. What would you do next?

**Answer:**

I would remember that Network Visualizer primarily shows the **network topology and relationships**.


If I need detailed reachability validation, I would use the appropriate **path-analysis functionality** to perform detailed path validation.


### Q21. Why is Network Visualizer useful for troubleshooting complex networks?

**Answer:**

It provides a **graphical representation of the network topology**, so I can quickly understand how different VCNs, subnets, gateways, route 
tables, and security components are related.

This makes it easier to identify missing or incorrectly configured components.

### Q22. What would you check first in Network Visualizer when troubleshooting connectivity?

**Answer:**

I would first identify the **source and destination** because this gives me a clear starting point for tracing the expected network path.

Then I would follow the connectivity path layer by layer:

```
Source → Subnet → Route Table → Gateway / Network Connection → Destination
```

At each stage, I would verify whether the **expected configuration and connectivity relationship** are present.

This approach helps me quickly identify where the connectivity path is **missing, incorrect, or not configured as expected**. 

### Q23. Can Network Visualizer tell you whether a specific port is reachable?

**Answer:**

Network Visualizer is primarily used to **visualize topology and relationships**.

For detailed **path or reachability validation**, I would use the appropriate OCI path-analysis functionality.


### Q24. Explain Network Visualizer in interview?

**Answer:**

Network Visualizer is an OCI networking tool that provides a **graphical view of the network topology**.

When I receive a connectivity issue, I first identify the source and destination and use Network Visualizer to understand the overall network path 
and relationships.

I then verify the **VCN, subnet, route table, gateway or network connection, and Security List/NSG**. For VCN-to-VCN issues, I specifically check 
**DRG/LPG connectivity and routes**. For internet connectivity, I verify the **Internet Gateway or NAT Gateway** based on whether the subnet is 
public or private.

If detailed reachability validation is required, I use the separate **path-analysis functionality**.

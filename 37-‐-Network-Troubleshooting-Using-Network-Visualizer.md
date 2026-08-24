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

## Interview Questions

**What is Network Visualizer?**

Network Visualizer is an OCI networking tool that provides a graphical view of the network topology. I use it to understand the relationships between VCNs, subnets, gateways, route tables and other networking components while troubleshooting connectivity issues.

**How do you use Network Visualizer in your day-to-day troubleshooting?**

When I receive a connectivity issue, I first identify the source and destination. I use Network Visualizer to understand the network topology and verify the relevant VCN connections, gateways and routing relationships. Then I validate the route table and security configuration to identify whether the issue is related to routing or security.

**How do you troubleshoot VCN-to-VCN connectivity?**

I first verify the expected DRG or LPG connectivity. Then I check the route table associated with the source subnet, verify the destination route 
and next hop, and finally check the Security List or NSG rules for the required traffic.

**How do you troubleshoot internet connectivity?**

I first check whether the resource is in a public or private subnet. For a public subnet, I verify the Internet Gateway and the default route to the IGW. For a private subnet, I verify the NAT Gateway and the corresponding route. I then check the required security rules.

**What is the main benefit of Network Visualizer?**

The main benefit is that it provides a **graphical view of the OCI network topology**, making it easier to understand complex network relationships and quickly identify missing or incorrect connectivity components.

**Does Network Visualizer perform detailed path validation?**

No. Network Visualizer is primarily used to view the **network topology and relationships**. Detailed path and reachability analysis is handled separately.


## Interview-Ready Explanation

In our OCI environment, when we receive a network connectivity issue, I first identify the source and destination and use Network Visualizer to understand the overall network topology. I check the VCN connectivity, subnet, gateways and routing relationships. Then I verify the relevant route table and security configuration, including Security Lists or NSGs. For VCN-to-VCN issues, I specifically check the DRG or LPG connectivity and the required routes. For internet connectivity, I verify the Internet Gateway or NAT Gateway based on whether the subnet is public or private. If further detailed path validation is required, I use the separate path-analysis functionality.


# Network Troubleshooting Using Network Path Analyzer

## Network Path Analyzer

**Network Path Analyzer** is an OCI networking tool used to analyze connectivity between a **source and destination.** It helps determine whether traffic is reachable or blocked and identifies the networking components involved in the path.

In a production environment, I use it when there is a connectivity issue and I need to determine whether the problem is related to **routing, security rules, gateways, or another component in the network path.**

## Connectivity Analysis

**For example, if I need to verify connectivity between:**

```
•	Source: bastion_server

•	Destination: Amazon_server
```

I create a path analysis between the source and destination.

## Create Path Analysis

1.	Log in to the **OCI Console.**

2.	Navigate to **Networking → Network Path Analyzer.**

3.	Select **Create Path Analysis.**

**Provide the required analysis details:**

```
•	Name

•	Compartment

•	Protocol — TCP or UDP
```

### Configure Source

The **Source** represents where the traffic originates.

**The source can be specified by:**

```
•	IP Address

•	OCI Resource, such as a Compute Instance, Load Balancer, or Network Load Balancer
```

Provide the required **source IP and source port.**

**For example:**

```
Source IP   : 10.0.0.57

Source Port : 22
```

An **On-Premises Endpoint** is selected when the source is outside OCI.


### Configure Destination

The **Destination** represents the target resource.

**It can be specified by:**

```
•	IP Address

•	OCI Resource, such as a Compute Instance, Load Balancer, or Database
```

Provide the required **destination IP and destination port.**

**For example:**

```
Destination IP   : 10.0.0.190

Destination Port : 22
```

An **On-Premises Endpoint** is selected when the destination is outside OCI.

### Select Traffic Direction

Network Path Analyzer provides two options.

**Bi-Directional**

Analyzes both the **forward and return traffic paths.**
I use this when troubleshooting communication where the return path is also important, such as:

```
•	SSH connectivity

•	Database connectivity

•	Application communication
```

**Uni-Directional**

Analyzes only the **forward traffic path** and can be used for basic reachability testing.


### Run the Analysis

After configuring the source, destination, protocol and direction:

1.	Review the configuration.

2.	Click **Run Analysis.**

Network Path Analyzer evaluates the relevant network components, including:

```
•	Route Tables

•	Security Lists

•	NSGs

•	Gateways such as IGW, NAT Gateway, DRG and LPG

•	Firewall Rules

•	End-to-End Network Path
```

## Analyze the Result

After the analysis completes, I mainly check three things:

**1. Status**

Shows whether the destination is:

**Reachable** or **Unreachable**

**2. Routing Status**

Shows whether traffic is being successfully forwarded.

**3. Security Status**

Shows whether the traffic is **Allowed** or **Denied** by the security configuration.

**Successful Connectivity**

```
Status           : Reachable

Routing Status   : Forwarded

Security Status  : Allowed
```

**Failed Connectivity**

```
Status           : Unreachable

Routing Status   : Dropped / No Route Found

Security Status  : Denied
```

## Real-Time Troubleshooting Approach

When a connectivity issue is reported, I use the following approach:

**Source → Destination → Protocol/Port → Path Analysis → Routing → Security → Problem Component**

For example, if SSH connectivity from a Bastion server to another server is failing:

```
1.	Select the source and destination.

2.	Select TCP and the required port, such as 22.

3.	Prefer Bi-Directional analysis when return traffic also needs to be validated.

4.	Run the analysis.

5.	Check the Reachability status.

6.	Check the Routing Status.

7.	Check the Security Status.

8.	Expand the Path Hop details to identify the component responsible for the failure.
```

## Common Troubleshooting Interpretation

**If Routing Status shows No Route Found**

I check:

```
•	Source subnet route table

•	Destination CIDR

•	Next hop

•	Required gateway

•	Route table association
```

**If Security Status shows Denied**

I check:

```
•	Security List

•	NSG

•	Required protocol

•	Source and destination ports

•	Firewall rules, where applicable
```

**If the path shows a gateway-related issue**

I verify the relevant gateway and its routing configuration.

The important point is that I use the **Path Hop details** to identify exactly where the connectivity path is failing rather than checking every networking component randomly.


## Interview Questions & Scenario


### Q1. What is Network Path Analyzer?

**Answer:**

Network Path Analyzer is an **OCI networking tool used to analyze connectivity between a source and destination**.

It helps determine whether traffic is **reachable or blocked** and identifies the networking components involved in the connectivity path.

It is useful when troubleshooting whether an issue is related to **routing, security rules, gateways, firewall rules, or another network 
component**.



### Q2. What information do you provide when creating a Path Analysis?

**Answer:**

I provide the required:



```
Name → Compartment → Protocol → Source → Destination → Traffic Direction
```

For the source and destination, I provide the required IP address and port, or select an appropriate OCI resource.

### Q3. What protocols can you use in Network Path Analyzer?

**Answer:**

Network Path Analyzer supports: **TCP or UDP**

I select the protocol based on the connectivity requirement and specify the appropriate source/destination ports.


### Q4. What is the difference between Bi-Directional and Uni-Directional analysis?

**Answer:**

**Bi-Directional →** Analyzes both the **forward and return traffic paths**.

I prefer this when return traffic is also important, such as **SSH, database, or application communication**.

**Uni-Directional →** Analyzes only the **forward traffic path** and can be used for basic reachability testing.


### Q5. How do you use Network Path Analyzer for connectivity troubleshooting?

**Answer:**

I first identify the **source and destination**, then select the required **protocol and port**.

After configuring the traffic direction, I run the analysis and review:

**Reachability Status → Routing Status → Security Status → Path Hop Details**

If the connection is unreachable, I expand the path-hop details to identify the **specific component causing the failure**.


### Q6. What does Network Path Analyzer evaluate?

**Answer:**

It evaluates the relevant components in the network path, including:

```
Route Tables → Security Lists → NSGs → Gateways → Firewall Rules → End-to-End Network Path
```

Gateways can include **Internet Gateway, NAT Gateway, DRG, and LPG**.



### Q7. What do you check in the Network Path Analyzer result?

**Answer:**

I mainly check three areas:

**1. Reachability Status → Reachable / Unreachable**

**2. Routing Status → Whether traffic is being forwarded**

**3. Security Status → Allowed / Denied**

If the result is unsuccessful, I expand the **Path Hop Details** to identify the exact failing component.


### Q8. What would you check if Network Path Analyzer shows "No Route Found"?

**Answer:**

If Network Path Analyzer shows **“No Route Found”**, I would focus on the **routing configuration** because the required route is either missing 
or not pointing to the correct next hop.

I would verify the routing path:

```
Source Subnet Route Table → Destination CIDR → Next Hop → Required Gateway → Route Table Association
```

First, I would confirm that the **correct Route Table is associated with the source subnet**. Then I would verify that the **destination CIDR** is 
present and that the route points to the **correct next hop or gateway**.

After correcting the routing configuration, I would **run the Path Analysis again** to confirm that the traffic is being forwarded successfully.

This helps me identify whether the issue is caused by a **missing route, incorrect destination CIDR, wrong next hop, gateway configuration, or 
Route Table association**. 


### Q9. What would you check if Network Path Analyzer shows "Denied"?

**Answer:**

If Network Path Analyzer shows **“Denied”**, I would focus on the **security configuration** because the traffic is being blocked by a security 
control in the network path.

I would verify:

```
Security List → NSG → Protocol → Source/Destination Ports → Firewall Rules
```

First, I would check whether the required **Security List and NSG rules** allow the traffic. I would verify the **source, destination, protocol, and port** against the configured rules.

If the OCI security rules are correct, I would then check the applicable **firewall rules** to determine whether the traffic is being blocked at the server or network firewall layer.

After correcting the blocking rule, I would **run the Path Analysis again** to confirm that the traffic is now allowed.
This helps me identify whether the **Denied** result is caused by a **Security List, NSG, protocol/port configuration, or firewall rule**. 

### Q10. What would you check if the path shows a gateway-related issue?

**Answer:**

I would verify the **relevant gateway and its routing configuration**.

I would check whether the correct gateway is being used and whether the Route Table contains the required route pointing to that gateway.


### Q11. Scenario: SSH Connectivity Fails Between Two Servers

**Question:**

SSH connectivity from a Bastion Server to another server is failing. How would you troubleshoot it using Network Path Analyzer?

**Answer:**

I would select the **Bastion Server as the source** and the target server as the destination.

Then I would select:

```
Protocol → TCP

Destination Port → 22
```

I would prefer **Bi-Directional analysis** when I also need to validate the return traffic.

After running the analysis, I would check:

```
Reachability → Routing Status → Security Status → Path Hop Details
```

If the path is unreachable, I would use the path-hop details to identify whether the issue is with **routing, security, gateway, or firewall 
configuration**.

### Q12. Scenario: Path Analysis Shows Unreachable

**Question:**

You run a Path Analysis and the result shows Unreachable. What would you do?

**Answer:**

I would first determine whether the failure is related to **routing or security**.

I would check:


```
Routing Status → Security Status → Path Hop Details
```

If routing shows **No Route Found**, I would check the Route Table, destination CIDR, next hop, gateway, and association.

If security shows **Denied**, I would check the Security List, NSG, protocol, source/destination ports, and firewall rules.

### Q13. Scenario: No Route Found

**Question:**

Network Path Analyzer shows "No Route Found" for the connectivity test. How would you troubleshoot it?

**Answer:**

I would verify the source subnet's routing configuration:

```
Route Table → Destination CIDR → Next Hop → Gateway → Route Table Association
```

I would identify the missing or incorrect route and correct the routing configuration before retesting the path.



### Q14. Scenario: Security Status Shows Denied

**Question:**

Network Path Analyzer shows that the traffic is denied. What would you check?

**Answer:**

I would check the security configuration:

```
Security List → NSG → Protocol → Source → Destination → Port → Firewall
```

I would verify that the required traffic is allowed for the correct protocol, source, destination, and port.

### Q15. Why would you prefer Bi-Directional analysis for SSH connectivity?

**Answer:**

SSH communication requires traffic in both directions.

Bi-Directional analysis allows me to validate both the **forward and return traffic paths**, which is useful when troubleshooting SSH connectivity and other two-way communication.



### Q16. What is the advantage of using Path Hop Details?

**Answer:**

Path Hop Details help me identify the **exact component where the connectivity path is failing**.

Instead of checking every network component manually, I can focus on the specific Route Table, security rule, gateway, or firewall component 
identified in the path.

### Q17. How is Network Path Analyzer different from Network Visualizer?

**Answer:**

**Network Visualizer →** Used primarily to understand the **network topology and relationships**.

**Network Path Analyzer →** Used to perform **connectivity and path analysis between a source and destination**.

So, I use Network Visualizer to understand the overall architecture and Network Path Analyzer when I need to validate a specific connectivity 
path.

### Q18. Explain Network Path Analyzer in interview?

**Answer:**

Network Path Analyzer is an OCI networking tool that I use to **validate end-to-end connectivity between a source and destination**.
When I receive a connectivity issue, I specify the **source, destination, protocol, and required port**, and run the analysis. I mainly check the **Reachability Status, Routing Status, and Security Status**.

If the connection is unreachable, I expand the **Path Hop Details** to identify exactly where the traffic is being dropped.

If it is a routing issue, I verify the **Route Table, destination CIDR, next hop, and gateway**. If it is a security issue, I check the **Security 
List, NSG, and firewall rules**.

This allows me to identify the **specific component causing the connectivity issue** instead of troubleshooting the entire network manually.



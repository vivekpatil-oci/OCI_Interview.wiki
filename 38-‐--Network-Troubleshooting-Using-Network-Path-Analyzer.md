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


## Interview Questions

**What is Network Path Analyzer?**

Network Path Analyzer is an OCI networking tool that analyzes connectivity between a source and destination and helps identify whether the traffic 
is reachable or blocked.


**How do you use Network Path Analyzer for troubleshooting?**

I provide the source, destination, protocol and port, run the analysis, and review the reachability, routing and security status. If the connectivity fails, I expand the path-hop details to identify the component causing the issue.

**What is the difference between Bi-Directional and Uni-Directional analysis?**

Bi-Directional analyzes both forward and return traffic paths, while Uni-Directional analyzes only the forward path.

**What do you check when the result is Unreachable?**

I first check whether the issue is related to routing or security by reviewing the Routing Status and Security Status. Then I expand the path-hop details and check the specific route table, security rule, gateway or firewall component identified in the path.

**How do you troubleshoot a No Route Found result?**

I verify the source subnet's route table, destination CIDR, next hop, gateway and route table association.

**How do you troubleshoot a Denied result?**

I check the Security List, NSG and firewall rules for the required protocol, source, destination and port.



## Interview-Ready Explanation

In our OCI environment, when we receive a connectivity issue between two resources, I use Network Path Analyzer to validate the end-to-end connectivity. I specify the source, destination, protocol and required port, and run the analysis. I mainly check the reachability, routing status and security status. If the connection is unreachable, I expand the path-hop details to identify where the traffic is being dropped. If it is a routing issue, I verify the route table, destination CIDR and next hop. If it is a security issue, I check the Security List, NSG or firewall rules. This helps me identify the exact component causing the connectivity issue instead of troubleshooting the entire network manually.


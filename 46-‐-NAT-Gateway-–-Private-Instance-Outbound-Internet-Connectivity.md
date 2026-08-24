# NAT Gateway – Private Instance Outbound Internet Connectivity

## Objective

In an OCI environment, I configure and validate **outbound Internet connectivity for a private instance using a NAT Gateway.**

The private instance does not have a public IP address. The objective is to verify that the instance can initiate **outbound Internet connections** through the NAT Gateway without being directly exposed to the Internet.

**The connectivity flow is:**

```
Private Instance
      ↓
Private Subnet
      ↓
Route Table
      ↓
NAT Gateway
      ↓
Internet
```


## What is a NAT Gateway?

A **NAT Gateway (Network Address Translation Gateway)** is an OCI gateway that allows resources in a private subnet to initiate outbound 
connections to the Internet without requiring public IP addresses.

The NAT Gateway performs **Network Address Translation**, allowing the private instance's private IP address to be translated for outbound 
Internet communication.

**The important point is:**

NAT Gateway provides outbound Internet access for private resources without exposing those resources directly to inbound Internet connections.


## Why NAT Gateway is Used

NAT Gateway is mainly used when:

```
•	Instances are deployed in a private subnet.

•	Instances do not have public IP addresses.

•	The instances need to access the Internet for outbound requirements.

•	Direct inbound Internet access to those instances is not required.
```

For example, a private application server may need to download software packages or communicate with an external service while remaining in a 
private subnet.

## NAT Gateway Traffic Flow

```
                Internet
                   ↑
                   |
              NAT Gateway
                   ↑
                   |
             Route Table
                   ↑
                   |
           Private Subnet
                   ↑
                   |
           Private Instance
```
The private instance sends outbound traffic to the NAT Gateway through its subnet Route Table.

## Network Configuration

**VCN**

VCN CIDR: 10.0.0.0/24

**Private Subnet**

Subnet CIDR: 10.0.0.128/25

The compute instance is deployed inside this private subnet.

The instance does not have a public IP address.


## 1. Verify the Private Instance

Before configuring NAT Gateway, verify:

```
•	Instance is in the private subnet.

•	Instance does not have a public IP.

•	Instance has a private IP address.

•	The subnet is associated with the expected Route Table.
```

The purpose is to confirm that the instance is actually private.

## 2. Verify the Existing Route Table

Open: **VCN → Private Subnet → Route Table**

Check the existing routes.

Initially, the private subnet should not have a route that provides Internet access through NAT Gateway.

The required route after NAT configuration will be:

```
Destination CIDR : 0.0.0.0/0

Target Type      : NAT Gateway

Target            : <NAT Gateway>
```

## 3. Test Internet Connectivity Before NAT Configuration

Connect to the private instance through the available management path.

Run:

```
ping 8.8.8.8
```

The connectivity should fail because the private subnet does not yet have a route through the NAT Gateway.

This establishes the **baseline connectivity test** before NAT configuration.

## 4. Verify Security Configuration

Before concluding that the issue is NAT-related, verify the subnet security configuration.

Check the Security List / NSG associated with the private instance.



Verify that outbound traffic required for the connectivity test is allowed.

**For example:**

```
Egress

Destination: 0.0.0.0/0

Protocol   : Required outbound protocol
```

The exact security rule depends on the traffic being tested.

## 5. Create the NAT Gateway

Navigate to: **OCI Console → Networking → VCN → Resources → NAT Gateways**

Click: **Create NAT Gateway**

Provide the required name and create the NAT Gateway.

Verify that the NAT Gateway is in the expected available state.


## 6. Update the Private Subnet Route Table

Open the Route Table associated with the private subnet.

Add the following route:

```
Destination CIDR : 0.0.0.0/0

Target Type      : NAT Gateway

Target            : <NAT Gateway>
```

Save the route.

This is the key configuration that sends Internet-bound traffic from the private subnet to the NAT Gateway.

## 7. Understand the Route

When the private instance sends traffic to an Internet destination such as:

```
8.8.8.8
```

the destination does not match any more-specific private route.

**Therefore:**

```
8.8.8.8
   ↓
0.0.0.0/0
   ↓
NAT Gateway
```

The NAT Gateway then provides the required outbound Internet connectivity.



## 8. Test Connectivity After NAT Configuration

Connect to the private instance again.

Run:

```
ping 8.8.8.8
```

Verify that the connectivity is now successful.

**The expected traffic flow is:**

```
Private Instance
      ↓
Private Subnet
      ↓
Route Table
      ↓
0.0.0.0/0
      ↓
NAT Gateway
      ↓
Internet
```

This confirms that the private instance is able to initiate outbound Internet connectivity through the NAT Gateway.

## 9. Validate Real Outbound Connectivity

Ping alone is not always sufficient to validate application-level outbound connectivity.

Therefore, perform an additional package installation test:

```
yum install nmap -y
```

If the package installation succeeds, it confirms that the private instance can establish outbound connectivity to external repositories through 
the NAT Gateway.

The source workflow uses this package installation as an additional validation after NAT configuration.

## NAT Gateway vs Internet Gateway


**NAT Gateway** | **Internet Gateway**
-- | --
Used primarily for private resources | Used for resources requiring direct Internet   connectivity
Provides outbound Internet access | Provides Internet connectivity for public   resources
Instance does not require a public IP for   outbound access | Public connectivity generally requires   appropriate public addressing
Private instance initiates the connection | Supports Internet-facing connectivity
Helps keep private resources from being directly   exposed | Used when direct Internet connectivity is   required


**Interview Answer**

I use a NAT Gateway when a private instance needs outbound Internet connectivity without assigning a public IP. An Internet Gateway is used when resources need direct Internet connectivity, typically for public-facing resources.

## Longest Prefix Match

OCI routing uses Longest Prefix Match when multiple routes can potentially match the destination.

**For example:**

```
10.0.0.0/24

10.0.0.0/16

0.0.0.0/0
```

**If traffic is destined for:**

```
10.0.0.25
```

the more specific route is selected.

For an Internet destination such as:

```
8.8.8.8
```

the default route:

```
0.0.0.0/0
```

can be selected when no more-specific route exists.

**Interview Answer**

OCI uses Longest Prefix Match to select the most specific matching route. If there is no more-specific route for an Internet destination, the 
0.0.0.0/0 default route is used.


## Real-Time Troubleshooting

### Scenario 1 – Private Instance Cannot Access Internet

**Problem**

The private instance cannot reach an external IP.

```
ping 8.8.8.8

fails.
```

**Troubleshooting**

I check the issue in this order:

**1. Verify the instance**

•	Instance is running.

•	Instance is in the expected private subnet.

•	No public IP is assigned.

**2. Check Route Table**

Verify:

```
Destination : 0.0.0.0/0

Target      : NAT Gateway
```

**3. Verify NAT Gateway**

Check whether the NAT Gateway exists and is available.

**4. Check Security List / NSG**

Verify that required outbound traffic is allowed.

**5. Test again**

```
ping 8.8.8.8
```

**Root Cause**

Most commonly, the private subnet Route Table does not have the required default route pointing to the NAT Gateway.

**Interview Explanation**

If a private instance cannot access the Internet, I first verify that it is actually in a private subnet. Then I check the subnet's Route Table 
for the 0.0.0.0/0 route pointing to the NAT Gateway. After that I verify the NAT Gateway state and outbound security rules.


### Scenario 2 – NAT Gateway Exists but Internet Is Still Not Reachable

**Problem**

The NAT Gateway exists, but outbound connectivity is failing.

**What I Check**

I verify:

```
Private Subnet
      ↓
Associated Route Table
      ↓
0.0.0.0/0
      ↓
NAT Gateway
```

The important point is that **creating a NAT Gateway alone is not sufficient.**

The private subnet's Route Table must actually send Internet-bound traffic to it.

**Root Cause**

Missing or incorrect Route Table entry or incorrect Route Table association.

**Interview Explanation**

A NAT Gateway being available does not automatically provide connectivity to the subnet. I must verify that the private subnet is associated with 
the correct Route Table and that the default route points to the NAT Gateway.


### Scenario 3 – Route Exists but Connectivity Still Fails

**Problem**

The Route Table contains:

```
0.0.0.0/0 → NAT Gateway
```

but the instance still cannot access the Internet.

**What I Check**

I verify:

```
1.	Correct Route Table is associated with the private subnet.

2.	NAT Gateway is available.

3.	Security List egress rules.

4.	NSG rules, if the instance uses an NSG.

5.	Instance-level network configuration.

6.	Actual connectivity using another outbound test.
```

**Interview Explanation**

If the default route is already present, I don't assume the route is the issue. I verify the Route Table association, NAT Gateway state, security rules and then perform another outbound connectivity test.

### Scenario 4 – Ping Works but Package Installation Fails

**Problem**

ping 8.8.8.8 works, 

but: yum install nmap -y fails.

**What I Check**

I verify:

```
•	DNS resolution

•	Repository availability

•	Outbound security rules

•	Instance configuration

•	Repository connectivity
```

**Interview Explanation**

If ICMP works but package installation fails, the NAT path may already be working. I then check DNS, repository connectivity and the required outbound traffic instead of troubleshooting the NAT Gateway alone.


### Scenario 5 – Private Instance Has No Internet Connectivity After Route Change

**Problem**

Connectivity stopped after modifying the Route Table.

**What I Check**

I verify whether a more-specific route is taking precedence over:

0.0.0.0/0

Because OCI uses **Longest Prefix Match**, a more-specific destination route takes precedence over the default route.

**Interview Explanation**

If connectivity changes after a route modification, I check all routes in the Route Table and apply Longest Prefix Match to determine which route 
OCI is actually using.


### Scenario 6 – Security Rule Blocking Outbound Traffic

**Problem**

NAT Gateway and routing are correctly configured, but outbound connectivity still fails.

**What I Check**

I verify the Security List and NSG, if applicable.

I check:

```
Source

Destination

Protocol

Port

Direction
```

The required outbound traffic must be allowed.

**Root Cause**

An egress Security List or NSG rule is blocking the traffic.

**Interview Explanation**

After confirming the NAT Gateway and routing, I check the security layer. A correct NAT route cannot establish connectivity if the required outbound traffic is blocked by the Security List or NSG.


## Troubleshooting Flow

```
Private Instance Internet Issue
            ↓
Verify Instance
            ↓
Verify Private Subnet
            ↓
Check Route Table Association
            ↓
Check 0.0.0.0/0 Route
            ↓
Verify NAT Gateway
            ↓
Check Security List / NSG
            ↓
Test ping
            ↓
Test Package Installation
            ↓
Check DNS / Repository if Required
```

## Important Points for Interview

**Does NAT Gateway give a private instance a public IP?**

No. The private instance continues to use its private IP. NAT Gateway provides outbound Internet connectivity without assigning a public IP to the 
instance.

**Can Internet initiate a connection to a private instance through NAT Gateway?**

NAT Gateway is designed for outbound connectivity from private resources. It does not provide unsolicited inbound Internet access to the private instance.

**Is creating a NAT Gateway enough?**

No. The private subnet's Route Table must contain the appropriate route, typically 0.0.0.0/0 pointing to the NAT Gateway.

**Why do you use 0.0.0.0/0?**

It represents the default route for destinations that do not have a more-specific route.

**How do you validate NAT Gateway functionality?**

I first test outbound connectivity from the private instance, for example using ping where appropriate, and then perform an actual outbound operation such as package installation. This gives stronger confirmation that outbound connectivity is working.

**What do you check first when NAT connectivity fails?**

I first check the private subnet's Route Table association and verify the 0.0.0.0/0 route pointing to the NAT Gateway. Then I verify the NAT Gateway state and outbound security rules.


## Interview-Ready Explanation

In our OCI environment, when a private instance needs outbound Internet access without being assigned a public IP, I use a NAT Gateway.

First, I make sure the compute instance is deployed in a private subnet. Then I create the NAT Gateway and update the Route Table associated with 
the private subnet. I configure the default route 0.0.0.0/0 with the NAT Gateway as the target.

After the route is configured, the traffic flow becomes Private Instance → Private Subnet → Route Table → NAT Gateway → Internet.

I validate the connectivity from the private instance using an outbound connectivity test. I can also perform a package installation such as yum install nmap -y to confirm that the instance can reach an external repository.

If connectivity fails, I check the private subnet's Route Table association, the 0.0.0.0/0 route, NAT Gateway availability and Security List or NSG egress rules. If the route is correct, I also check whether a more-specific route is taking precedence because OCI uses Longest Prefix Match.

The key point is that the private instance remains private and does not require a public IP, while the NAT Gateway provides the required outbound Internet connectivity.


# Network Troubleshooting – Unable to Ping Server

## Ping and ICMP

**Ping** is used to verify basic network reachability between two systems.

Ping works using the **ICMP protocol.**

For ping to work successfully, **ICMP traffic** must be allowed at the required network and OS levels. 

### Why We Use Custom Security Lists

In a production environment, I prefer custom Security Lists instead of relying on the default Security List because:

```
•	Better security 

•	Controlled access 

•	Application-specific rules 

•	Easier troubleshooting 

•	Follows the Least Privilege Principle 
```

**For example:**

```
Web Server → HTTP/HTTPS

Bastion Server → SSH

Database Server → Database port only
```

**Working Flow**

```
Source Server
↓
ICMP Echo Request
↓
Security List / NSG
↓
Target Server
↓
ICMP Echo Reply
↓
Source Server
```

**Practical Configuration**

Go to: **VCN → Security → Security Lists → Create Security List**

**Provide:**

```
Name

Compartment
```

Click **Create.** 

Then attach the custom Security List to the required **subnet:**

**VCN → Subnets → Select Subnet → Security → Add Security List**

Select the required **Security List** and click **Add.** 

If the **Default Security List** is removed, existing connectivity such as SSH can stop working because its rules are no longer available. The 
source document demonstrates this behavior. 

Therefore, required connectivity rules must be added to the custom Security List.

For **SSH**, the source document adds an **Ingress rule** with the required source CIDR, TCP protocol, and destination port. 

## Troubleshooting – Ping Not Working

When ping is not working, I check the complete **ICMP connectivity path.**

**I verify:**

```
ICMP traffic – whether ICMP is allowed.

Security List / NSG – whether the required ICMP traffic is permitted.

Route – whether there is a valid network path between the source and destination.

OS Firewall – whether the operating system is blocking ICMP.
```

These are the main areas identified in the source material for an unreachable server. 

**In This Scenario**

The ping was initially not working because the required **egress rule** was missing.

The required egress configuration was added to the Security List with the appropriate:

```
Destination CIDR

IP Protocol
```

After the egress rule was added, **ping started working successfully.**

## Real-Time Scenario – Server Cannot Be Pinged

### Scenario

I have two OCI servers and one server is not reachable using **ping.**

**Interview Answer**

I first verify whether **ICMP traffic** is allowed. Then I check the **Security List or NSG**, the **route**, and the **OS firewall**. If the network configuration is correct, I verify whether the required ICMP traffic is allowed in the appropriate direction.

## Real-Time Scenario – Ping Fails After Changing Security List

### Scenario

After replacing the Default Security List with a custom Security List, the server is no longer reachable.

**Interview Answer**

I would compare the rules in the old and new **Security Lists** and verify that all required traffic, including **SSH and ICMP**, has been allowed 
in the custom Security List.

## Troubleshooting – SSH Also Stops Working

If SSH stops working after changing the Security List, I check whether the custom Security List contains the required **TCP port 22 ingress rule**. The source material demonstrates that removing the default rules caused SSH connectivity to stop until the required ingress rule was added. 

**Important Interview Point**

Do not troubleshoot **ping** only by checking port 22.

**Ping uses ICMP**, whereas **SSH uses TCP port 22.**

So:

```
Ping → ICMP

SSH → TCP 22
```

**Quick Revision**

**Ping →** ICMP

**Security List / NSG →** Network Access Control

**Route →** Network Path

**OS Firewall →** Host-Level Filtering

**Custom Security List →** Controlled Access

**Least Privilege →** Allow Only Required Traffic

**SSH →** TCP 22


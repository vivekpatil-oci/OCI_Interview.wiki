# Port Reachability Within Subnet – Telnet

## Port Reachability

**Port Reachability** is used to verify whether a source server can establish a connection to a specific **TCP port** on a target server.

In this scenario, we verify connectivity from the **source server to the target server on port 22.** 

## Practical Steps

First, verify whether the **Telnet** command is available on the source server.

```
telnet
```

If the command is not available, install **Telnet:**

```
yum install telnet
```

In the given scenario, Telnet was not installed initially, so it had to be installed first. 

If the installation gets stuck, check the **Security List** rules.

The Security List initially had only an **ICMP** rule, so **TCP** traffic needed to be allowed. 

After adding the required **TCP rule**, Telnet installation completed successfully. 

```
Testing Port 22
```

From the **source server**, test connectivity to the target server:

```
telnet <TARGET_SERVER_IP> 22
```

The requirement is to verify whether the source server can establish a connection to **port 22** of the target server. 

If the connection fails, check the **Security List** of the target server.


**Ingress Rule**

Configure:

```
Source CIDR: Source Server IP

IP Protocol: TCP

Destination Port Range: 22 
```

**Egress Rule**

Configure:

```
Destination CIDR: Target Server IP

IP Protocol: TCP

Destination Port Range: 22 
```

After adding the required **Security List rules**, test the connection again.

The source server should then be able to establish connectivity to the target server on **port 22.**
 
**Working Flow**

```
Source Server
↓
Telnet
↓
Target Server IP : Port 22
↓
Security List
↓
TCP 22 Allowed
↓
Port Reachable
```

## Real-Time Scenario – Port 22 Not Reachable

### Scenario

I need to verify whether a source server can connect to a target server on **TCP port 22.**

**Interview Answer**

"I first test the connectivity using **Telnet**. If the connection is not established, I check the **Security List,** especially the **Ingress and Egress TCP rules for port 22**. I verify that the source and destination IPs are correctly configured. After adding the required rule, I test the connectivity again."

## Troubleshooting

**Telnet Command Not Working**

I check whether **Telnet is installed** on the server.

**Telnet Installation Gets Stuck**

I check the **Security List** and verify whether the required **TCP traffic** is allowed.

**Port 22 Connection Fails**

I check the target server's **Ingress rule, source CIDR, TCP protocol**, and **destination port 22.**

I also verify the required **Egress rule** toward the target server.



**Important Interview Point**

For port reachability, I am checking **network-level TCP connectivity to a specific port**. If Telnet cannot connect, I first focus on **network path and security rules**, rather than assuming there is an SSH authentication problem.

## Interview Questions & Scenario

### Q1. What is Port Reachability?

**Answer:**

Port Reachability is used to verify whether a source server can establish a **TCP connection to a specific port on a target server**. In this 
scenario, we are checking connectivity to **TCP port 22**.

### Q2. What is Telnet used for in connectivity troubleshooting?

**Answer:**

Telnet is used to test whether a source server can establish a **TCP connection to a specific port** on a target server.

For example:

```
telnet <TARGET_SERVER_IP> 22
```

This helps verify whether **port 22 is reachable at the network level**.

### Q3. Does successful Telnet on port 22 mean SSH authentication will work?

**Answer:**

No. Successful Telnet confirms **TCP connectivity to port 22**. It does not confirm SSH authentication or that the SSH service is functioning 
correctly.

### Q4. How would you test whether port 22 is reachable from one server to another?

**Answer:**

From the source server, I would run:

```
telnet <TARGET_SERVER_IP> 22
```

If the connection is established, the source server can establish TCP connectivity to port 22 on the target server.

### Q5. What would you check if the Telnet command is not available?

**Answer:**

I would verify whether Telnet is installed on the source server. If it is not available, I would install it using the appropriate package manager.

For the environment covered in this document:

```
yum install telnet
```

### Q6. What would you check if Telnet installation gets stuck?

**Answer:**

I would check the **Security List** and verify whether the required **TCP traffic** is allowed. In the given scenario, the Security List initially had only an ICMP rule, so TCP traffic needed to be allowed.

### Q7. What Security List rule is required for port 22 connectivity?

**Answer:**

I would verify the required **Ingress TCP rule** on the target server:

```
Source CIDR: Source Server IP

IP Protocol: TCP

Destination Port: 22
```

I would also verify the required **Egress TCP rule** toward the target server.

### Q8. Why do you check both Ingress and Egress rules?

**Answer:**

I check both directions to verify that the required TCP traffic is allowed between the source and target servers. The target's ingress rule must allow the connection to port 22, and the required egress traffic must also be permitted.

### Q9. ICMP is allowed, but TCP port 22 is not working. Why?

**Answer:**

ICMP and TCP are different protocols. Allowing ICMP does not automatically allow TCP port 22. I would verify that the required **TCP rule for destination port 22** is configured.

### Q10. What is the difference between Port Reachability and SSH troubleshooting?

**Answer:**

Port Reachability checks whether **TCP connectivity to a specific port** can be established.

SSH troubleshooting can go further and include the **SSH service, OS configuration, firewall, and authentication**.

Therefore, if Telnet to port 22 fails, I first focus on the **network path and security rules** rather than assuming it is an SSH authentication 
issue.

### Q11. Scenario: Port 22 Is Not Reachable

**Question:**

You need to verify whether a source server can connect to a target server on TCP port 22. How would you troubleshoot it?

**Answer:**

I would first test connectivity from the source server:

```
telnet <TARGET_SERVER_IP> 22
```

If the connection fails, I would check the target server's **Security List**, especially the **Ingress and Egress TCP rules for port 22**. I would verify the source and destination IPs and confirm that the required TCP traffic is allowed.

After correcting the required rule, I would test the connection again.

### Q12. Scenario: Telnet Command Is Not Working

**Question:**

You try to test port 22, but the Telnet command is not available. What would you do?

**Answer:**

I would first verify whether Telnet is installed on the source server. If it is not installed, I would install it using the appropriate package 
manager and then retry the connectivity test.

### Q13. Scenario: Telnet Installation Gets Stuck

**Question:**

Telnet installation is getting stuck on the source server. What would you check?

**Answer:**

I would check the **Security List** and verify whether the required **TCP traffic** is allowed. In the given scenario, only ICMP was initially 
allowed, so TCP traffic had to be allowed for the installation to complete.

### Q14. Scenario: Security List Allows ICMP but Port 22 Fails

**Question:**

The Security List allows ICMP, but Telnet to port 22 fails. What would you check?

**Answer:**

I would verify the TCP rule for destination port 22, including the source CIDR, TCP protocol, destination port, and required egress rule. ICMP 
being allowed does not mean TCP port 22 is allowed.

### Q15. What is your general troubleshooting flow for Port Reachability?

**Answer:**

Port Reachability troubleshooting is used to identify whether a **source server can establish a TCP connection to a specific port on a target 
server**.

I start from the source server and verify the connectivity toward the target port. If the connection fails, I check the target-side **Security 
List**, including the source CIDR, TCP protocol, destination port, and required egress rule.

The troubleshooting flow is:

```
Source Server → Telnet → Target Server IP : Port 22 → Security List → TCP 22 Allowed → Port Reachable
```

This layer-by-layer approach helps identify whether the failure is related to **TCP port reachability or the network security configuration**

### Q16. What would you check if Port 22 connectivity fails?

**Answer:**

If TCP port 22 connectivity fails, I would first verify the **target server's network security rules**. I would check whether the required 
**Ingress TCP rule** allows traffic from the source server and whether the destination port is correctly configured as **22**.


I would also verify the required **Egress rule** and then test the connectivity again using Telnet.

The troubleshooting flow is:

```
Target Server → Ingress Rule → Source CIDR → TCP Protocol → Destination Port 22 → Egress Rule → Connectivity Test
```

This helps isolate whether port 22 is being blocked by the **Security List or the related TCP rule configuration**. 

### Q17. What is the important point when troubleshooting with Telnet?

**Answer:**

Telnet is used here to verify **network-level TCP connectivity to a specific port**. If Telnet cannot connect, I first focus on the **network path 
and security rules**, rather than assuming there is an SSH authentication problem.

### Q18. What does successful Telnet to port 22 prove?

**Answer:**

It proves that the source server can establish a **TCP connection to port 22 of the target server**. It does not by itself confirm successful SSH 
authentication.

### Q19. What does a failed Telnet connection tell you?

**Answer:**

It indicates that the source server could not establish the required TCP connection to the target port. I would then investigate the **network 
path and security rules**.





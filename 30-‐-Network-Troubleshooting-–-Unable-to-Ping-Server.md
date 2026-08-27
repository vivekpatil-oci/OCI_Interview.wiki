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

## Interview Questions & Scenario 

### Q1. What is Ping?

**Answer:**

Ping is used to verify **basic network reachability** between two systems. Ping works using the **ICMP protocol**.



### Q2. What is the basic Ping traffic flow?

**Answer:**

The basic flow is:

**Source Server → ICMP Echo Request → Security List / NSG → Target Server → ICMP Echo Reply → Source Server**

For Ping to work successfully, the required ICMP traffic must be allowed.



### Q3. What is the difference between Ping and SSH connectivity?

**Answer:**

Ping and SSH use different protocols.

**Ping → ICMP**

**SSH → TCP Port 22**

Therefore, successful Ping does not automatically mean SSH will work, and SSH can work even when Ping is blocked.




### Q4. What would you check if a server cannot be reached using Ping?

**Answer:**

I would troubleshoot the ICMP connectivity path layer by layer.

**ICMP Traffic → Security List / NSG → Route → OS Firewall**

I would verify whether ICMP is allowed, whether the Security List/NSG permits the traffic, whether a valid route exists, and whether the OS firewall is blocking ICMP.



### Q5. Why do you check both Ingress and Egress when troubleshooting Ping?

**Answer:**

I check both directions to confirm that the required ICMP traffic is permitted between the source and target servers.

I verify that the required **Ingress and Egress rules** are correctly configured before testing the connectivity again.



### Q6. Why can ICMP be allowed but Ping still fail?

**Answer:**

If ICMP is allowed at one layer, Ping can still fail because another layer may be blocking the traffic.

I would check:

**Security List / NSG → Route → OS Firewall**

This helps identify where the ICMP traffic is being blocked.



### Q7. Why do you check the Route when Ping fails?

**Answer:**

I check the Route to verify that there is a **valid network path between the source and destination**.

If there is no valid route, the ICMP traffic cannot reach the target server.




### Q8. What is your general troubleshooting flow when Ping is not working?

**Answer:**

I follow a **layer-by-layer approach**.

**ICMP Traffic → Security List / NSG → Route → OS Firewall**

First, I verify whether ICMP traffic is allowed. Then I check the network security rules, route, and finally the OS firewall.

This helps me identify the exact layer where the connectivity is failing.



### Q9. If the Route is correct but Ping still fails, what would you check?

**Answer:**

If the route is correct, I would next verify the **Security List / NSG** and confirm that the required ICMP traffic is allowed.

If the network security rules are correct, I would check the **OS Firewall**.



### Q10. If the Security List allows ICMP but Ping still fails, what would you check?

**Answer:**

I would verify the **network route** between the source and destination.

If the route is correct, I would check the **OS Firewall** to determine whether ICMP is being blocked at the host level.



## 4. Real-Time / Scenario-Based Questions

### Q11. Scenario: Server Cannot Be Pinged

**Question:**

You have two OCI servers and one server is not reachable using Ping. How would you troubleshoot it?

**Answer:**

I would first verify whether **ICMP traffic is allowed**.

Then I would check:

**Security List / NSG → Route → OS Firewall**

I would verify each layer one by one to identify where the ICMP traffic is being blocked.



### Q12. Scenario: Ping Fails After Changing the Security List

**Question:**

Ping was working earlier, but after replacing the Default Security List with a Custom Security List, the server is no longer reachable. What would you do?

**Answer:**

I would compare the **old and new Security List rules** and verify that all required traffic has been allowed in the Custom Security List.

For Ping, I would specifically verify the required **ICMP rules**.

I would also verify other required connectivity such as **SSH/TCP 22**, if applicable.



### Q13. Scenario: SSH Also Stops Working After Security List Change

**Question:**

After changing the Security List, both Ping and SSH stopped working. What would you check?

**Answer:**

I would verify the required rules for both protocols:

**Ping → ICMP**

**SSH → TCP 22**

I would check the Custom Security List and verify that the required ICMP rule and **TCP port 22 rule** are present.



### Q14. Scenario: Network Configuration Looks Correct but Ping Fails

**Question:**

The Security List and Route appear correct, but Ping is still failing. What would you check next?

**Answer:**

I would check the **OS Firewall** to determine whether the operating system is blocking ICMP traffic.




### Q15. What could be the possible reasons if Ping is not working?

**Answer:**

The main areas I would investigate are:

**ICMP Not Allowed → Security List / NSG → Incorrect/Missing Route → OS Firewall**

I would check these layers one by one to identify the actual root cause.



### Q16. In the given scenario, what was the root cause of the Ping failure?

**Answer:**

The Ping initially failed because the required **Egress rule was missing**.

After the appropriate Egress configuration was added to the Security List, Ping started working successfully.



### Q17. What configuration was added to fix the Ping issue?

**Answer:**

The required **Egress rule** was added to the Security List with the appropriate **Destination CIDR and IP Protocol**.

After adding the rule, Ping worked successfully.




### Q18. Why would you use a Custom Security List in a production environment?

**Answer:**

I prefer a Custom Security List because it provides:

**Better Security → Controlled Access → Application-Specific Rules → Easier Troubleshooting → Least Privilege**

It allows us to permit only the traffic required for the workload.



### Q19. What happens if you replace the Default Security List with a Custom Security List?

**Answer:**

Existing connectivity can stop working if the required rules from the Default Security List are not present in the Custom Security List.

Therefore, before or after replacing it, I would verify that all required connectivity rules have been added.



### Q20. How would you add a Custom Security List to a subnet?

**Answer:**

I would go to:

**VCN → Subnets → Select Subnet → Security → Add Security List**

Then I would select the required Custom Security List and add it to the subnet.




### Q21. Can a server be reachable through SSH but not Ping?

**Answer:**

Yes.

**Ping → ICMP**

**SSH → TCP 22**

Therefore, SSH can work even when ICMP Ping is blocked.



### Q22. Can Ping work while SSH fails?

**Answer:**

Yes.

Successful Ping only confirms **ICMP-based reachability**. SSH uses **TCP port 22**, so SSH can still fail because of a TCP 22, Security List/NSG, OS firewall, or SSH service issue.



### Q23. Does successful Ping confirm complete server connectivity?

**Answer:**

No.

Successful Ping confirms **ICMP reachability** only. It does not confirm that other services such as SSH or application ports are reachable.



### Q24. Does allowing ICMP automatically allow SSH?

**Answer:**

No.

ICMP and TCP are different protocols.

**Ping → ICMP**

**SSH → TCP 22**

Therefore, SSH requires the appropriate TCP port 22 rule.



### Q25. What is the difference between Ping troubleshooting and SSH troubleshooting?

**Answer:**

For Ping, I focus mainly on:

**ICMP → Security List / NSG → Route → OS Firewall**

For SSH, I focus on:

**TCP 22 → Security List / NSG → Route → OS Firewall → SSH Service → Authentication**



### Q26. How would you explain Ping troubleshooting in a interview?

**Answer:**

If a server is not reachable through Ping, I follow a **layer-by-layer troubleshooting approach**.

I first verify **ICMP traffic**, then the **Security List/NSG**, the **Route**, and finally the **OS Firewall**.

If the issue started after a Security List change, I compare the previous working configuration with the current configuration and identify what changed.

I also keep in mind that **Ping uses ICMP, while SSH uses TCP port 22**, so successful Ping does not automatically confirm SSH connectivity.

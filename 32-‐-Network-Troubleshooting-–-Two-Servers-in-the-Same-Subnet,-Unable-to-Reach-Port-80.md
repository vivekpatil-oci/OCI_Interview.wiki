# Network Troubleshooting – Two Servers in the Same Subnet, Unable to Reach Port 80

## Scenario

**Server A** and **Server B** are in the **same subnet.**

**Ping is working** between both servers.

**OCI Security List / NSG** rules are already configured correctly.

However, Server A is unable to connect to **Port 80** on Server B.

In this situation, the issue can be at the **Linux firewall** or at the **application/service level.** 

**Working Flow**

```
Source Server
↓
Ping Target Server
↓
Basic Network Connectivity Working
↓
Test TCP Port 80
↓
OCI Security List / NSG
↓
Linux firewalld
↓
Check Port 80 Listening
↓
Check Application / Service
↓
Apache httpd
↓
Port 80 Accessible
```

## Practical Steps


From the **Source Server**, first verify basic connectivity:

```
ping <server_ip>
```

If **ping works**, basic network connectivity between the servers is working. 

Now test **Port 80**:

```
telnet <server_ip> 80
```

If the connection fails, continue troubleshooting. 

Verify the **OCI Security List / NSG** and confirm that the required **TCP port 80 ingress rule** is present. 

On the **Target Server**, check the Linux firewall:

```
systemctl status firewalld
```

Verify whether **firewalld** is running. 

**Check the allowed ports:**

```
firewall-cmd --list-ports
```

**Verify that:**

```
80/tcp

is present. 
```

**If Port 80 is not allowed, add it:**

```
firewall-cmd --permanent --zone=public --add-port=80/tcp
```

**Reload the firewall:**

```
firewall-cmd –reload
```

**Verify again:**

```
firewall-cmd --list-ports
```

**Expected:**

```
80/tcp
```

**Test the connection again:**

```
telnet <server_ip> 80
```

In this scenario, even after allowing Port 80 in the firewall, the connection still returned **Connection Refused. **

Now verify whether any service is actually listening on Port 80:

```
netstat -tulnp | grep 80
```

There was **no output**, which means no application/service was listening on Port 80. 

**Check the Apache service:**

```
systemctl status httpd
```

The investigation showed that **Apache HTTP Server was not installed** on the target server. 

**Install Apache:**

```
yum install httpd -y
```

**Start the service:**

```
systemctl start httpd
```

**Enable it to start automatically after reboot:**

```
systemctl enable httpd
```

**Verify:**

```
systemctl status httpd
```

**Expected:**

```
active (running)
```

**Verify that Port 80 is now listening:**

```
netstat -tulnp | grep 80
```

The server should now show **Port 80 in LISTEN state.** 

**Finally, from the Source Server:**

```
telnet <server_ip> 80
```

The connection should now be successful. 


## Interview Questions & Answers 


### Q1. What is Port 80 connectivity?

**Answer:**

Port 80 connectivity verifies whether a source server can establish a **TCP connection to port 80** on a target server.



### Q2. What is the difference between Ping and Port 80 connectivity?

**Answer:**

Ping uses **ICMP** to verify basic network reachability, while Port 80 connectivity uses **TCP** to verify whether a connection can be established 
to the web service port.

```
Ping → ICMP

Port 80 → TCP
```

Therefore, Ping can work even when Port 80 is not reachable.



### Q3. What is the general troubleshooting flow when Ping works but Port 80 fails?

**Answer:**

When Ping is working but Port 80 is not reachable, it means **basic network reachability is available**, because Ping uses ICMP. Therefore, I 
would focus on the layers responsible for **TCP Port 80 connectivity and the application service**.

I would troubleshoot layer by layer:

```
Ping → TCP Port 80 → OCI Security List / NSG → Linux firewalld → Port 80 Listening → Application / Service
```

First, I verify TCP connectivity to Port 80. Then I check whether the OCI **Security List/NSG** allows the required traffic. If the OCI rules are correct, I check the **Linux firewalld** configuration.

If the firewall allows Port 80, I verify whether an application or service is actually **listening on Port 80**. Finally, I check the 
application/service configuration and status.

This approach helps me identify whether the issue is at the **TCP/network security layer, OS firewall layer, or application/service layer**.



### Q4. How would you test whether Port 80 is reachable from one server to another?

**Answer:**

From the source server, I would first verify basic connectivity:

```
ping <SERVER_IP>
```

If Ping is successful, I would test TCP Port 80:

```
telnet <SERVER_IP> 80
```

If the connection fails, I would continue troubleshooting the OCI Security List/NSG, Linux firewall, and application/service.



### Q5. What would you check in the OCI Security List / NSG for Port 80?

**Answer:**

I would verify that the target server has the required **TCP Port 80 ingress rule**.

I would check:

```
Source CIDR → TCP Protocol → Destination Port 80
```

### Q6. How would you check whether Linux firewalld is blocking Port 80?

**Answer:**

On the target server, I would check:

```
systemctl status firewalld
```

Then I would check the allowed ports:
```
firewall-cmd --list-ports
```

I would verify that:

```
80/tcp

is allowed.
```


### Q7. What is the difference between Connection Timed Out and Connection Refused?

**Answer:**

**Connection Timed Out →** I primarily investigate the **network path, Security List/NSG, and firewall**.

**Connection Refused →** The target server is reachable, but no service is accepting the connection on that port.

### Q8. If Ping works, Security List/NSG is correct, and Port 80 is allowed in firewalld, what would you check next?

**Answer:**

I would check whether any process is listening on Port 80:

```
netstat -tulnp | grep 80
```

If there is no LISTEN entry, I would check the application/service status.



### Q9. How would you identify at which layer the Port 80 issue exists?

**Answer:**

I would compare the result at each layer:

```
Ping → TCP Port 80 → OCI Security List / NSG → Linux firewalld → Port 80 LISTEN → Application
```

This helps me identify the first layer where the expected connectivity or service state is missing.


### Q10. Scenario: Two Servers Are in the Same Subnet but Port 80 Is Not Reachable

**Question:**

Two servers are in the same subnet. Ping is working, and OCI Security List/NSG rules are configured correctly. Server A cannot connect to Port 80 
on Server B. How would you troubleshoot it?

**Answer:**

I would first confirm that Ping is working. Since Ping is successful, basic network connectivity is available.

Then I would test Port 80:


```
telnet <SERVER_B_IP> 80
```

If the connection fails, I would check the Linux **firewalld** configuration on Server B.

If Port 80 is allowed but I receive **Connection Refused**, I would check whether any process is listening on Port 80:


```
netstat -tulnp | grep 80
```

Finally, I would check the application/service running on Port 80.



### Q11. Scenario: Apache Is Not Listening on Port 80

**Question:**

Port 80 is allowed in Linux firewalld, but the connection returns **Connection Refused** and no process is listening on Port 80. What would you 
check next?

**Answer:**

I would check the expected web service:

```
systemctl status httpd
```

If Apache is not installed, I would install it:

```
yum install httpd -y
```

Then I would start and enable the service:

```
systemctl start httpd
```

```
systemctl enable httpd
```

Finally, I would verify that Port 80 is listening and test connectivity again.


### Q12. Scenario: Ping Fails After Changing the Security List

**Question:**

Ping was working earlier, but after replacing the Default Security List with a Custom Security List, the server is no longer reachable. What would 
you do?

**Answer:**

I would compare the **old and new Security List rules** and verify that the required **ICMP rule** is present in the Custom Security List.

I would also verify other required connectivity rules, such as **TCP 22 for SSH**, if applicable.




### Q13. Scenario: Both Ping and SSH Stop Working After a Security List Change

**Question:**

After changing the Security List, both Ping and SSH stopped working. What would you check?

**Answer:**

I would verify the required rules for both protocols:

```
Ping → ICMP

SSH → TCP 22
```

I would check the Custom Security List and verify that the required ICMP and TCP 22 rules are present.

### Q14. What was the root cause in the Port 80 troubleshooting scenario?

**Answer:**

The root cause was that **Apache HTTP Server (httpd) was not installed** on the target server.

Because Apache was not installed, there was no service listening on Port 80, resulting in **Connection Refused**.

### Q15. What was the resolution for the Port 80 issue?

**Answer:**

I installed **Apache httpd**, started and enabled the service, verified that Port 80 was in the **LISTEN** state, and then confirmed successful connectivity from the source server.


### Q16. Can a server be reachable through SSH but not Ping?

**Answer:**

Yes.

```
Ping → ICMP

SSH → TCP 22
```

Therefore, SSH can work even when ICMP Ping is blocked.

### Q17. Does successful Ping confirm complete server connectivity?

**Answer:**

No.

Successful Ping confirms **ICMP-based reachability** only. It does not confirm that other services such as SSH or application ports are reachable.


### Q18. What does Connection Refused indicate in this scenario?

**Answer:**

Connection Refused indicates that the target server is reachable, but there is no service accepting the connection on Port 80.

In this scenario, the root cause was that **Apache httpd was not installed**, so nothing was listening on Port 80.



### Q19. What does no output from netstat -tulnp | grep 80 indicate?

**Answer:**

It indicates that no process is currently listening on **Port 80**.

I would then check the application/service that is expected to use Port 80.

### Q20. Why is Ping working but Port 80 failing?

**Answer:**

Ping and Port 80 use different protocols.

```
Ping → ICMP

Port 80 → TCP
```

Therefore, successful Ping confirms basic network reachability but does not confirm that TCP Port 80 is reachable or that an application is listening on it.




**Quick Revision**



**Ping Works →** Network Connectivity OK

**Telnet Fails →** Check Port

**OCI Rule →** Check Security List / NSG

**Linux Firewall →** Check firewalld

**Port Allowed →** Check Listening Service

**No LISTEN →** Check Application

**Port 80 →** Apache httpd

**Connection Refused →** No Service Listening

**Root Cause →** Apache Not Installed




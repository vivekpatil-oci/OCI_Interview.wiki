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

## Real-Time Scenario – Port 80 Not Reachable

### Scenario

Two servers are in the same subnet. Ping is working, but the application server cannot be reached on **Port 80.**

**Interview Answer**

I first verify **basic connectivity using ping**. Since ping is working, I test **TCP port 80 using Telnet.** Then I verify the **OCI Security 
List/NSG** and the Linux **firewalld** configuration. If those are correct and I still get **Connection Refused**, I check whether any application 
is actually **listening on Port 80** using netstat. In this case, I found that **Apache httpd was not installed,** so I installed and started it and verified that Port 80 was listening.

## Troubleshooting

**Ping Works but Port 80 Fails**

I know that basic network connectivity is working, so I focus on TCP port 80, Security List/NSG, Linux firewall, and the application listening on that port. 

**OCI Security List is Correct**

I move to the target server's Linux firewall and check whether firewalld is running and whether 80/tcp is allowed.

**Firewall Allows Port 80 but Connection is Refused**

I check whether any process is actually listening on Port 80 using:

```
netstat -tulnp | grep 80
```

If there is no output, I check the application/service status. 

**Connection Refused vs Connection Timed Out**

**Connection Timed Out →** I primarily investigate network path / security rules / firewall.

**Connection Refused →** The server is reachable, but no service is listening on that port. 

**Root Cause in This Scenario**

The Apache HTTP Server (httpd) was not installed, so there was no service listening on Port 80. 

**Resolution**

Installed Apache httpd, started and enabled the service, verified that Port 80 was listening, and confirmed successful connectivity from the 
source server. 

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




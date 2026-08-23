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

I need to verify whether a source server can connect to a target server on** TCP port 22.**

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


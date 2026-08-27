# N/W – Connect Application Instance in Private Subnet from Jump Server

## Scenario

An **Application Instance** is deployed in a **Private Subnet** without a public IP address.


To securely access it, a **Jump Server** is deployed in a **Public Subnet** with a public IP address.

The required **Security List** and **Route Table** configurations are in place. The objective is to validate connectivity and establish **SSH 
access** from the Jump Server to the Application Instance using its **Private IP address.** 

### Prerequisites

•	**VCN** must be available.

•	**Public Subnet** for the Jump Server.

•	**Private Subnet** for the Application Instance.

•	**Jump Server** should have:

•	**Public IP**

•	**Private IP**

•	**Application Instance** should have a **Private IP.** 

**Working Flow**

```
User
↓
Public IP
↓
Jump Server
↓
Private IP
↓
Application Instance
↓
SSH Port 22
```

The user first connects to the **Jump Server** using its public IP. From the Jump Server, the user connects to the Application Instance using its 

**private IP.**

## Practical Steps

## Step 1 – Connect to the Jump Server

Connect to the **Jump Server** using its **Public IP address** and SSH key. 

### Step 2 – Configure Ingress Rules on Private Subnet

In the **Security List associated with the Private Subnet**, allow traffic from the **Public Subnet CIDR.**

**Configure:**

```
ICMP → For Ping validation

TCP Port 22 → For SSH connectivity 
```

### Step 3 – Configure Egress Rules on Public Subnet

In the **Security List associated with the Public Subnet**, allow outbound traffic toward the **Private Subnet CIDR.**

**Configure:**

```
ICMP → For Ping connectivity

TCP Port 22 → For SSH connectivity 
```

### Step 4 – Verify Network Connectivity

From the **Jump Server**, test connectivity to the Application Instance using its private IP:

```
ping <server_ip>
````

If the **ping is successful**, verify SSH port reachability:

```
telnet <server_ip> 22
```

A successful response confirms that **network communication** and **SSH port 22 connectivity** between the Jump Server and Application Instance 
are working. 

### Step 5 – Store the SSH Private Key on Jump Server

**Create a directory:**
```
mkdir keys
```

**Navigate to it:**

```
cd keys
```

**Create a private key file:**

```
vi privatekey.pem
```

Paste the required **SSH private key** into the file and save it. 

**Set secure permissions:**

```
chmod 600 /root/keys/privatekey.pem
```

The **600 permission** ensures that the private key is not accessible to other users. 

### Step 6 – SSH to Application Instance

From the **Jump Server**, use the private key and the Application Instance's private IP:

```
ssh -i <key_path> [opc@<server_ip>](mailto:opc@10.0.0.190)
```

If the connection is successful, we are logged in to the **Application Instance through the Jump Server.** 

## Interview Questions & Scenario

### Q1. What is a Jump Server?

**Answer:**

A Jump Server is an intermediate server used to securely access servers that are not directly accessible from the internet.
In this setup, the Jump Server is placed in a **Public Subnet**, while the Application Instance is placed in a **Private Subnet**.

### Q2. Why do we use a Jump Server for a Private Instance?

**Answer:**

A Private Instance does not have a Public IP and should not be directly exposed to the internet.


I use a **Jump Server in the Public Subnet** as an intermediate access point.
The access flow is:

```
User → Public IP → Jump Server → Private IP → Application Instance
```

This provides a controlled approach for accessing private OCI instances.

### Q3. Does the Application Instance require a Public IP?

**Answer:**

No.

The Application Instance can remain in the **Private Subnet with only a Private IP**.

The user first connects to the Jump Server using its Public IP and then connects from the Jump Server to the Application Instance using its 
Private IP.



### Q4. What is the basic connectivity flow from a user to a Private Instance?

**Answer:**

The basic connectivity flow explains how an authorized user accesses an OCI instance that is deployed in a **Private Subnet without a Public IP**.

The user first connects to the **Jump Server** using its **Public IP**. Once connected to the Jump Server, the user establishes an SSH connection 
to the **Application Instance using its Private IP**.

The complete flow is:

```
User → Public IP → Jump Server → Private IP → Application Instance → SSH Port 22
```

This approach allows the Application Instance to remain in the **Private Subnet** while providing controlled SSH access through the Jump Server. 


### Q5. What are the prerequisites for accessing a Private Instance through a Jump Server?

**Answer:**

Before establishing access, I would verify that the required **VCN, Public Subnet, and Private Subnet** are available.

The **Jump Server** should have both a **Public IP and Private IP**, so the user can connect to it using the Public IP. The **Application 
Instance** should have a **Private IP**, which will be used for the SSH connection from the Jump Server.

I would also verify that the required **Security List/NSG rules** are configured to allow communication between the Jump Server and the Private 
Instance.

The prerequisite flow is:

```
VCN → Public Subnet → Private Subnet → Jump Server Public/Private IP → Application Instance Private IP → Security List/NSG Rules
```

### Q6. How would you configure the Private Subnet for SSH access from the Jump Server?

**Answer:**

To allow SSH access from the Jump Server to the Application Instance, I would configure the **Security List associated with the Private Subnet** 
to allow traffic from the **Public Subnet CIDR**.

For SSH connectivity, I would allow:

```
TCP → Destination Port 22
```

If I also need to validate connectivity using Ping, I would allow the required **ICMP traffic** as well.

The key point is that the **Private Subnet must allow the required inbound traffic from the Jump Server's network**, so that the Jump Server can establish SSH connectivity to the Application Instance on **TCP port 22**. 

### Q7. What egress configuration would you verify on the Public Subnet?

**Answer:**

In the Security List associated with the Public Subnet, I would allow outbound traffic toward the **Private Subnet CIDR**.

For this connectivity, I would verify:

```

ICMP → For Ping

TCP Port 22 → For SSH
```

### Q8. How would you verify connectivity from the Jump Server to the Private Instance?

**Answer:**

From the Jump Server, I would first test the Application Instance's Private IP:

```
ping <server_ip>
```

If Ping succeeds, I would test SSH port 22:

```
telnet <server_ip> 22
```

If both tests are successful, I would attempt SSH using the private IP.


### Q9. How would you SSH from the Jump Server to the Private Instance?

**Answer:**

From the Jump Server, I would use the Application Instance's **Private IP** and the required SSH private key:

```
ssh -i <key_path> opc@<server_ip>
```

If the connection is successful, I am logged into the Application Instance through the Jump Server.


### Q10. Why is the Application Instance accessed using its Private IP?

**Answer:**

The Application Instance is deployed in a **Private Subnet** and does not have a Public IP.
Therefore, once I log in to the Jump Server, I use the Application Instance's **Private IP** for internal communication.

### Q11. What is the role of the Security List in this architecture?

**Answer:**

The Security List controls the traffic allowed between the Jump Server and the Private Application Instance.

For SSH access, I verify that:

```
Private Subnet Ingress → TCP 22 from required source
```

and the corresponding outbound traffic is permitted from the Public Subnet.



### Q12. What is the difference between Ping and SSH in this setup?

**Answer:**


```
Ping → ICMP

SSH → TCP Port 22
```

Ping is used to validate basic network connectivity, while SSH validates connectivity to the SSH service on TCP port 22.

### Q13. Scenario: Private Instance Cannot Be Accessed Directly

**Question:**

An Application Instance is deployed in a Private Subnet and does not have a Public IP. The support team needs SSH access. How would you handle it?

**Answer:**

I would not expose the Application Instance directly to the internet.

I would use a **Jump Server in the Public Subnet**.

First, I would connect to the Jump Server using its **Public IP**. Then, from the Jump Server, I would connect to the Application Instance using 
its **Private IP and SSH port 22**.

I would also verify the required **Security List or NSG rules**.



### Q14. Scenario: Ping to Private Instance Fails

**Question:**

You are logged into the Jump Server, but Ping to the Private Application Instance fails. What would you check?

**Answer:**

Since I am already connected to the Jump Server, I would troubleshoot the connectivity between the **Jump Server and the Private Application 
Instance**.

I would verify the following layers:

```
Private Subnet Security List/NSG → Public Subnet Egress → Route Configuration → ICMP Rules
```

First, I would check whether the **Private Subnet's Security List/NSG** allows the required ICMP traffic from the Jump Server's network. Then I 
would verify the corresponding **egress rule on the Public Subnet** and confirm that the required route is available.

Finally, I would verify that **ICMP is allowed in the required direction** and retest Ping.
This helps me determine whether the Ping failure is caused by **security rules, routing, or ICMP configuration**. 


### Q15. Scenario: Ping Works but SSH Port 22 Fails

**Question:**

Ping from the Jump Server to the Private Instance is successful, but Telnet to port 22 fails. What would you check?

**Answer:**

Since Ping works, basic network connectivity is available.

I would check:

```
Private Subnet TCP 22 Ingress → Public Subnet Egress → SSH Service on Application Instance
```

I would verify that TCP port 22 is allowed and that SSH is running on the Application Instance.



### Q16. Scenario: Telnet 22 Works but SSH Fails

**Question:**

Telnet to port 22 is successful, but the SSH command fails. What would you check?

**Answer:**

Since Telnet is successful, TCP port 22 is reachable.

I would move to the SSH authentication layer and check:

```
SSH Private Key → Username → Key Permissions → SSH Configuration
```


### Q17. Scenario: Permission Denied for Private Key

**Question:**

SSH is failing because of a private key permission issue. What would you check?

**Answer:**

I would verify the private key file permissions.

For example:

```
chmod 600 /root/keys/privatekey.pem
```

The **600 permission** ensures that the private key is not accessible to other users.


### Q18. Scenario: Connection Timeout

**Question:**

The Jump Server is unable to connect to the Private Instance and the connection is timing out. What would you check?

**Answer:**

If the connection is timing out, I would treat it as a **network connectivity issue** and troubleshoot the path between the Jump Server and the 
Private Instance layer by layer.

I would verify:

```
Route Table → Security List/NSG → Firewall Rules
```

First, I would confirm that the **required route** is available between the Jump Server and the Private Instance. Then I would verify that the 
**Security List/NSG** allows the required traffic from the Jump Server.

After that, I would check the **OS firewall** on the Private Instance to ensure that the required traffic is not being blocked.

Once I identify and correct the blocking layer, I would **retest the connectivity from the Jump Server**.

This approach helps me determine whether the timeout is caused by **routing, OCI security rules, or the server-side firewall**. 




### Q19. Scenario: Connection Refused

**Question:**

The Jump Server can reach the Private Instance, but SSH returns Connection Refused. What would you check?

**Answer:**

Connection Refused generally indicates that the server is reachable, but the SSH service may not be listening on **Port 22**.

I would check the SSH service on the Application Instance.



### Q20. What is your general troubleshooting flow for Jump Server to Private Instance connectivity?

**Answer:**

I follow a **layer-by-layer troubleshooting approach** to identify exactly where the connectivity is failing.

I first verify that the **Jump Server can reach the Private Instance's Private IP**. Then I test basic connectivity using **Ping** and verify 
**TCP port 22** for SSH connectivity.

If the port is not reachable, I check the **Security List/NSG and Route configuration**. If the network path is correct, I move to the Private 
Instance and verify whether the **SSH service is running**.

If TCP 22 is reachable but SSH login still fails, I check the **SSH private key, username, key permissions, and authentication configuration**.

The complete troubleshooting flow is:

```
Jump Server → Private IP → Ping → TCP 22 → Security List/NSG → Route → SSH Service → SSH Key / Authentication
```

This approach helps me isolate whether the issue is related to **network connectivity, security rules, SSH service, or authentication**. 

### Q21. How would you identify whether the issue is network-related or SSH-related?

**Answer:**

I would first separate the troubleshooting into **network connectivity** and **SSH connectivity**.

First, I would test basic network reachability from the Jump Server:

```
ping <private-ip>
```

If Ping is successful, I would test whether **TCP port 22** is reachable:

```
telnet <private-ip> 22
```

If Telnet fails, I would focus on the **network and security layers**, such as the Route, Security List/NSG, and firewall rules.

If Telnet succeeds but the SSH connection still fails, it indicates that **TCP port 22 is reachable**, so I would move to the SSH layer and check 
the **SSH private key, username, key permissions, and SSH configuration**.

This approach helps me clearly determine whether the issue is with the **network path or the SSH authentication/configuration layer**. 



### Q22. Why don't you assign a Public IP to the Application Instance?

**Answer:**

The Application Instance is intended to remain in a **Private Subnet**, so I avoid exposing it directly to the internet.

Instead, I use the **Jump Server as a controlled access point**.



### Q23. Why is the Jump Server placed in a Public Subnet?

**Answer:**

The Jump Server needs to be reachable by the authorized user from outside the VCN.

Therefore, it is placed in a **Public Subnet** and has a **Public IP**, while the Application Instance remains private.



### Q24. What are the main differences between the Jump Server and Application Instance?

**Answer:**

**Jump Server:**

•	Public Subnet

•	Public IP

•	Acts as an access point

**Application Instance:**

•	Private Subnet

•	Private IP

•	No Public IP required

•	Accessed through the Jump Server



### Q25. Explain this architecture in interview?

**Answer:**

I would explain that the Application Instance is deployed in a **Private Subnet without a Public IP** to avoid direct internet exposure.

For administrative access, I use a **Jump Server in the Public Subnet**. The user first connects to the Jump Server using its Public IP. From the 
Jump Server, I connect to the Application Instance using its **Private IP and TCP port 22**.

I ensure the required **Security List/NSG and routing configuration** is in place, validate connectivity using Ping and TCP port testing, and then 
establish SSH access.

The overall flow is:

```
User → Public IP → Jump Server → Private IP → Application Instance → SSH Port 22
```


##  Important Interview Point

The Application Instance does **not require a Public IP.**

The access path is: **User → Public IP → Jump Server → Private IP → Application Instance**

This is a common and secure approach for accessing **private OCI instances.** 

**Quick Revision**


**Jump Server →** Public Subnet

**Application Server →** Private Subnet

**Jump Server →** Public IP

**Application Server →** Private IP

**Ping →** ICMP

**SSH →** TCP 22

**Private Key →** Stored securely on Jump Server

**Key Permission →** 600

**Access Flow → Public IP → Jump Server → Private IP → Application Instance**


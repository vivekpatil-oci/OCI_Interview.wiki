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

## Real-Time Scenario – Private Server Access

### Scenario

An application server is deployed in a **Private Subnet** and does not have a public IP. The support team needs SSH access to it.

**Interview Answer**

I would not expose the application server directly to the internet. I would use a **Jump Server in the Public Subnet**. First, I would connect to the Jump Server using its public IP. From the Jump Server, I would connect to the application server using its **private IP and SSH port 22**. I would make sure the required **Security List or NSG rules** allow the communication.

## Troubleshooting

**Ping to Private Instance Fails**

I check the Private Subnet Security List/NSG, Public Subnet egress rules, route configuration, and whether ICMP is allowed.

**Ping Works but Telnet Port 22 Fails**

I check the TCP 22 ingress rule on the Private Subnet and the corresponding egress rule from the Public Subnet. I also verify that SSH is running 
on the Application Instance.

**Telnet 22 Works but SSH Fails**

I check the SSH private key, username, key permissions, and SSH configuration.

**Permission Denied for Private Key**

I verify the key file permissions:

```
chmod 600 /root/keys/privatekey.pem
```

**Connection Timeout**

I focus on the network path, Route Table, Security List/NSG, and firewall rules.

**Connection Refused**

The server is reachable, but the SSH service may not be listening on port 22. I check the SSH service on the Application Instance.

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


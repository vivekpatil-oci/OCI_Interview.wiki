# Hub-and-Spoke Connectivity Using DRG and Custom Image Software Validation

## Objective

In an OCI environment, I establish **Hub-and-Spoke connectivity using a Dynamic Routing Gateway (DRG)** and validate communication between the Hub public subnet and the Spoke private subnet.

After establishing network connectivity, I configure **SSH connectivity from the Hub Bastion Server to the Spoke private instance** and validate the software available on the instance created from a custom image.

## Dynamic Routing Gateway (DRG)

A **Dynamic Routing Gateway (DRG)** is a virtual router in Oracle Cloud Infrastructure (OCI) that provides a centralized connectivity point 
between **Virtual Cloud Networks (VCNs), on-premises networks, and other supported network environments.**

In a **Hub-and-Spoke architecture**, the DRG acts as the central connectivity point through which traffic can be routed between the Hub VCN and multiple Spoke VCNs.

The DRG uses **DRG Route Tables** to determine how traffic is forwarded between its attachments, while **VCN Route Tables** determine when traffic should be sent to the DRG.

**Key Benefits**

```
•	Centralized network connectivity

•	Private communication between connected networks

•	Scalable Hub-and-Spoke architecture

•	Centralized routing management
```

## DRG Attachment

A **DRG Attachment** connects a VCN to a Dynamic Routing Gateway.

Once a VCN is attached to a DRG, the VCN can use the DRG as a routing point for communication with other networks connected to the same DRG.

Each VCN requires a separate attachment to connect it to the DRG.

```
Hub VCN
   ↓
DRG Attachment
   ↓
DRG

Spoke VCN
   ↓
DRG Attachment
   ↓
DRG
```

A single DRG can have multiple VCN attachments, allowing multiple VCNs to communicate through a centralized routing architecture.


## DRG Routing

A **DRG Route Table** contains routes that determine the next hop for traffic received by the DRG.

Routes can be:

```
•	Static

•	Dynamically learned through configured route distributions and attachments
```

The overall traffic path is:

```
Source VCN
     ↓
VCN Route Table
     ↓
DRG Attachment
     ↓
DRG Route Table
     ↓
Destination VCN Attachment
     ↓
Destination VCN
```

For successful two-way communication, the required routing and security rules must be available for **both forward and return traffic paths.**


**Network Architecture**

```
                         Hub VCN
                       10.0.0.0/24
                            |
                     Public Subnet
                      10.0.0.0/25
                            |
                     Bastion Server
                            |
                   Hub DRG Attachment
                            |
                           DRG
                        hub_drg
                            |
                 Spoke DRG Attachment
                            |
                       Spoke VCN
                       10.0.1.0/24
                            |
                    Private Subnet
                     10.0.1.0/25
                            |
                    Private Instance
```


## Network Configuration

**Hub VCN**

```
VCN CIDR        : 10.0.0.0/24

Public Subnet   : 10.0.0.0/25

Private Subnet  : 10.0.0.128/25
```

**Spoke VCN**

```
VCN CIDR        : 10.0.1.0/24

Private Subnet  : 10.0.1.0/25
```

## Phase 1 – Establish Hub-and-Spoke Connectivity

### 1. Verify Existing Hub and Spoke VCNs

Verify the existing Hub and Spoke VCNs in the OCI Console.

**Hub VCN**

```
VCN CIDR        : 10.0.0.0/24

Public Subnet   : 10.0.0.0/25

Private Subnet  : 10.0.0.128/25
```

**Spoke VCN**

```
VCN CIDR        : 10.0.1.0/24

Private Subnet  : 10.0.1.0/25
```

### 2. Create the Dynamic Routing Gateway

Navigate to: **OCI Console → Networking → Dynamic Routing Gateways → Create DRG**

Create the DRG.

**DRG Name:** hub_drg

Verify that the DRG is in the **Available** state.


### 3. Attach the Hub VCN to the DRG

Navigate to: **Hub VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the DRG and create the attachment.

Verify:

**Attachment State:** Attached

### 4. Attach the Spoke VCN to the DRG

Navigate to: **Spoke VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the **same DRG** and create the attachment.

Verify:

**Attachment State:** Attached

**At this point:**

```
Hub VCN
   ↓
Hub DRG Attachment
   ↓
hub_drg
   ↑
Spoke DRG Attachment
   ↑
Spoke VCN
```

### 5. Verify the Hub-and-Spoke Topology

Navigate to: **OCI Console → Network Visualizer**

Under **Showing Resources in**, select the required root compartment.

Enable: **Include child compartments**

Verify:

```
•	Hub VCN

•	Spoke VCN

•	DRG

•	Hub DRG Attachment

•	Spoke DRG Attachment
```

The purpose is to verify that the expected Hub-and-Spoke topology is established.


### 6. Configure the Hub Security List

Navigate to the Security List associated with the **Hub Public Subnet.**

Add an **Egress Rule:**

```
Protocol        : ICMP

Destination CIDR: 10.0.1.0/25
```

This permits ICMP traffic from the Hub Public Subnet toward the Spoke Private Subnet.

### 7. Configure the Hub Route Table

Navigate to the Route Table associated with the **Hub Public Subnet.**

Add:

```
Destination CIDR : 10.0.1.0/25

Target Type      : Dynamic Routing Gateway

Target           : hub_drg
```

This tells the Hub subnet to send traffic destined for the Spoke subnet through the DRG.

### 8. Configure the Spoke Security List

Navigate to the Security List associated with the **Spoke Private Subnet.**

Add an **Ingress Rule:**

```
Protocol    : ICMP

Source CIDR : 10.0.0.0/25
```

This permits ICMP traffic originating from the Hub Public Subnet.


### 9. Configure the Spoke Route Table

Navigate to the Route Table associated with the **Spoke Private Subnet.**

Add:

```
Destination CIDR : 10.0.0.0/25

Target Type      : Dynamic Routing Gateway

Target           : hub_drg
```

This provides the **return path** from the Spoke Private Subnet to the Hub subnet.


### 10. Validate Hub-to-Spoke Connectivity

Log in to the **Bastion Server** located in the Hub Public Subnet.

Run:

```
ping <private_server_ip_address>
```

Verify that the ping is successful.

**The traffic flow is:**

```
Bastion Server
      ↓
Hub VCN Route Table
      ↓
Hub DRG Attachment
      ↓
DRG
      ↓
DRG Route Table
      ↓
Spoke DRG Attachment
      ↓
Spoke VCN Route Table
      ↓
Spoke Private Instance
```

The return traffic must also have the appropriate route back through the DRG.


## Phase 2 – SSH Connectivity and Custom Image Validation

### 11. Configure SSH Key on the Private Instance

When creating the private instance, add the required **SSH public key** under the **SSH Keys** section.

Verify that the instance is created with the required public key.


### 12. Configure SSH Key on the Bastion Server

Copy the corresponding SSH private key from the local machine to the Bastion Server.

**Store the key under:**

```
~/.ssh/<key_name>.pem
```

**If required:**

```
vi ~/.ssh/<key_name>.pem
```

Paste the private key and save it.

**Set the appropriate permissions:**

```
chmod 600 ~/.ssh/<key_name>.pem
```

**Verify:**

```
ls -l ~/.ssh/<key_name>.pem
```


### 13. Configure SSH Security Rules

In the **Spoke Security List**, add an SSH ingress rule:

```
Protocol          : TCP

Source CIDR       : 10.0.0.0/25

Destination Port  : 22
```
Ensure that the required outbound SSH traffic is allowed from the Hub side.

### 14. SSH from Bastion Server to the Private Instance

From the Bastion Server:

```
ssh -i ~/.ssh/<key_name>.pem opc@<app_server_ip_address>
```

Use the appropriate username for the custom image.

Verify that the SSH connection is successful.


### 15. Validate the Custom Image Software

After logging in to the private instance, verify that the required software included in the custom image is available.
Check the service:

```
systemctl status <service-name>
```

Or verify the package:

```
rpm -q <software_name>
```

Verify that the expected software is installed and functioning correctly.


## Real-Time Troubleshooting

### 1. Hub Cannot Reach Spoke Private Instance

**What I Check**

I verify:

```
1.	DRG is in Available state.

2.	Hub VCN is attached to the DRG.

3.	Spoke VCN is attached to the same DRG.

4.	Hub Route Table has the Spoke CIDR route.

5.	Spoke Route Table has the Hub CIDR return route.

6.	Hub Security List allows ICMP egress.

7.	Spoke Security List allows ICMP ingress.

8.	DRG routing is forwarding traffic between the required attachments.
```

**Interview Explanation**

For a Hub-to-Spoke connectivity issue, I first verify the DRG and both VCN attachments. Then I check the forward route from the Hub to the Spoke 
and the return route from the Spoke back to the Hub. Finally, I verify the security rules and DRG routing.


### 2. DRG Attachment Is Not Working

**What I Check**

```
•	DRG state

•	Hub DRG Attachment

•	Spoke DRG Attachment

•	Attachment state

•	Whether both VCNs are attached to the same DRG
```

**Expected state:** Attached

**Interview Explanation**

If DRG connectivity is not working, I first verify that both VCNs are attached to the same DRG and that both attachments are in the Attached state.

### 3. Request Reaches Spoke but Response Does Not Return

**Problem**

The Hub sends the ICMP request, but the response does not come back.

**What I Check**

I check the **Spoke Route Table.**

It should contain:

```
Destination : 10.0.0.0/25

Target      : hub_drg
```

I also verify the DRG routing between the attachments.

**Root Cause**

A missing or incorrect return route.

**Interview Explanation**

If the request reaches the Spoke but there is no response, I check the return path first. I verify that the Spoke Route Table has a route for the Hub subnet pointing to the DRG.

### 4. SSH Connection Times Out

**What I Check**


```
•	Private instance state

•	Hub Route Table

•	Spoke Route Table

•	DRG attachments

•	DRG routing

•	Spoke Security List

•	TCP port 22

•	SSH service
```

**Expected SSH rule:**

```
Protocol      : TCP

Source        : 10.0.0.0/25

Destination   : Port 22
```

**Interview Explanation**

For an SSH timeout, I first verify the network path between the Hub and Spoke. Then I check TCP port 22 in the Spoke Security List, verify the return route and DRG routing, and finally check the SSH service on the private instance.


### 5. SSH Permission Denied

**What I Check**

```
•	Correct private key

•	Correct username

•	Private key permissions

•	Corresponding public key on the instance
```

**Verify:**

```
chmod 600 ~/.ssh/<key_name>.pem
```

**Interview Explanation**

If the network connection is successful but SSH authentication fails, I verify the correct private key, username, public key and private key permissions.


### 6. Custom Image Software Is Missing

**What I Check**

Verify the package:

```
rpm -q <software_name>
```

Then check the service:

```
systemctl status <service-name>
```

**Possible Root Cause**

The expected software may not be available in the custom image or the service may not be configured correctly.

**Interview Explanation**

After connecting to the private instance, I validate the expected software using the package manager and then check the corresponding service status.


## Troubleshooting Flow

```
Hub → Spoke Connectivity Issue
            ↓
Check DRG
            ↓
Check DRG Attachments
            ↓
Check DRG Route Table
            ↓
Check Hub Route Table
            ↓
Check Spoke Route Table
            ↓
Check Security Lists
            ↓
Validate ICMP
            ↓
Validate SSH Port 22
            ↓
Check SSH Key / Username
            ↓
Validate Custom Image Software
```

## Interview Questions

**What is a DRG?**


A Dynamic Routing Gateway is a virtual router in OCI that provides a centralized connectivity point between VCNs, on-premises networks and other supported network environments.

**What is the role of DRG in a Hub-and-Spoke architecture?**

The DRG acts as the central connectivity point through which traffic can be routed between the Hub VCN and multiple Spoke VCNs.

**What is a DRG Attachment?**

A DRG Attachment connects a VCN to a DRG. Each VCN requires a separate attachment to use the DRG as a routing point.

**What is the difference between a VCN Route Table and a DRG Route Table?**

The VCN Route Table determines when traffic should be sent to the DRG. The DRG Route Table determines how traffic received by the DRG is forwarded between its attachments.

**Why are routes required on both Hub and Spoke?**

Because communication requires both forward and return paths. The Hub needs a route toward the Spoke, and the Spoke needs a route back toward the Hub.

**What happens if the forward route exists but the return route is missing?**

The request may reach the destination, but the response cannot return to the source. This results in one-way or failed communication.

**How do you troubleshoot Hub-to-Spoke connectivity?**

I check the DRG, both DRG attachments, DRG routing, the Hub Route Table, the Spoke Route Table and the required Security List rules. I verify both forward and return paths.

**How do you troubleshoot SSH timeout to a private instance?**

I verify the network path through the DRG, check the Route Tables, verify TCP port 22 in the Spoke Security List, confirm the return path and then check the SSH service.

**How do you validate software installed through a custom image?**

After connecting to the instance, I verify the package using rpm -q and check the corresponding service using systemctl status.

## Interview-Ready Explanation

In our OCI environment, I use a Dynamic Routing Gateway to establish centralized Hub-and-Spoke connectivity. A DRG acts as a virtual router and provides a centralized connectivity point between the Hub and Spoke VCNs. I create the DRG and attach both VCNs using separate DRG Attachments.

The VCN Route Tables determine when traffic should be sent to the DRG, while the DRG Route Table determines how the traffic is forwarded between the DRG attachments. Therefore, I make sure both the forward and return paths are available.

For the Hub-to-Spoke communication, I configure the Hub Route Table with the Spoke CIDR pointing to the DRG and the Spoke Route Table with the Hub CIDR pointing back to the DRG. I also configure the required ICMP security rules.

After validating connectivity from the Bastion Server, I configure SSH access to the private instance by placing the required private key on the Bastion Server and allowing TCP port 22 from the Hub subnet.

Once connected to the private instance, I validate the software included in the custom image using rpm -q and verify the service using systemctl status.

During troubleshooting, I follow the complete traffic path from the source VCN to the destination VCN and then validate the return path. I check the DRG, attachments, DRG Route Table, VCN Route Tables, Security Lists, SSH configuration and finally the software or service running on the target instance.


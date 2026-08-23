# Point-to-Point Connectivity Troubleshooting

## Scenario

A user was able to access an **OCI Instance** successfully until yesterday. Today, all login attempts are failing and the server is not reachable.
The immediate requirement is to identify whether the issue is related to **OCI Networking, Firewall Configuration, or the User's Local Environment.** 

### Step 1 – Understand the Issue

Before troubleshooting, I collect the basic incident details:

```
•	Last successful login 

•	Whether the issue affects one user or multiple users 

•	Exact error message 

•	Any recent network changes 
```

**Common errors:**
```
Connection Timed Out

Host Unreachable

Connection Refused 
```

### Step 2 – Gather Connectivity Details

**I collect:**

```
•	User Public IP 

•	OCI Instance IP 

•	OCI Region 

•	Access Method – Public IP, VPN, or Bastion 
```

I also confirm whether the user is connecting through a **Public IP, VPN, or Bastion Host.** 

### Step 3 – Confirm Instance Availability

**In the OCI Console, I verify:**

```
Instance State = Running

VNIC = Properly Attached

Public IP = Assigned, if required.
```

I also verify that there is no relevant **OCI regional outage.**

### Step 4 – Test Basic Connectivity

**From the source machine:**

```
ping <instance-ip>
```


If **ping succeeds**, the basic network path is reachable.

If **ping fails**, ICMP may be blocked, so I continue with **port connectivity testing** rather than immediately concluding that the server is 
down. 

### Step 5 – Test Port Connectivity

I test the required service port.

**Common ports:**

```
SSH → 22

HTTP → 80

HTTPS → 443
```

**For SSH:**

```
telnet <instance-ip> 22
```

If it connects, the **port is reachable.**

If it fails, I move to the **OCI security and routing checks.**

### Step 6 – Check Security List

I check the **Security List associated with the subnet.**

**For SSH, I verify:**

```
Source: User IP / Allowed CIDR

Protocol: TCP

Port: 22
``` 

For egress, I verify that the required **destination and outbound traffic** are allowed.

I mainly confirm that the **source is allowed**, the **required port is open**, and there is no restrictive rule blocking the traffic. 

### Step 7 – Check NSG

If the instance is associated with an **NSG**, I verify:

```
Ingress Rule → Required port is allowed

Egress Rule → Return traffic is allowed

Source IP → User's source is permitted
```

This confirms that the **NSG is not blocking connectivity.** 

### Step 8 – Check Route Table

I check the **Route Table attached to the subnet.**

**For public connectivity:**

```
0.0.0.0/0 → Internet Gateway
```

**I verify that:**

```
•	The correct route exists 

•	The correct gateway is selected 

•	The Route Table is associated with the subnet 
```

### Step 9 – Check OS Firewall

If OCI networking is correct, I check the **server's OS firewall.**


**Check firewall status:**

```
systemctl status firewalld
```

**Check active rules:**

```
firewall-cmd --list-all
```

**Check allowed ports:**

```
firewall-cmd --list-ports
```

I verify that the **required application/service port is allowed** through the OS firewall. 

### Step 10 – Check Client-Side Connectivity

If the OCI and server-side configuration is correct, I investigate the user's local environment.

**I check for:**

```
Corporate Firewall Restrictions

Local Machine Firewall

VPN Issues

ISP Restrictions

Security Software Blocking Outbound Traffic 
```

**Working Flow**

```
User Reports Connectivity Issue
            ↓
Understand the Error
            ↓
Collect Source & Destination Details
            ↓
Verify Instance Status
            ↓
Test Ping
            ↓
Test Required Port
            ↓
Check Security List
            ↓
Check NSG
            ↓
Check Route Table
            ↓
Check OS Firewall
            ↓
Check Client Network
            ↓
Identify Root Cause
```

This is the complete troubleshooting sequence from the source material. 

**Real-Time Interview Answer**

If a user reports that an OCI instance was accessible yesterday but is unreachable today, I first collect the **source IP, destination IP, access 
method, and exact error.** Then I verify the **instance status, VNIC, and IP configuration**. After that, I test **ping and the required service port**. If the port is not reachable, I check the **Security List, NSG, and Route Table**. If OCI networking is correct, I check the **OS firewall**. Finally, I investigate the user's **local firewall, VPN, corporate network, or ISP restrictions**. This helps me isolate whether the issue is on the **OCI side, server side, or client side.** 

**Quick Revision**



**Instance →** Running

**VNIC →** Attached

**IP →** Correct

**Ping →** Basic Reachability

**Telnet →** Port Connectivity

**Security List →** Ingress / Egress

**NSG →** Ingress / Egress

**Route Table →** Network Path

**firewalld →** OS-Level Firewall

**Client Network →** VPN / Local Firewall / Corporate Network

**Final Goal →** Identify Root Cause



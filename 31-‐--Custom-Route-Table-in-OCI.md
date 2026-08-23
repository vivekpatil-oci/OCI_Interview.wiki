# Custom Route Table in OCI

## What is a Route Table?

A **Route Table** is a collection of routing rules that determines where network traffic should be forwarded.

**Each route rule contains:**

```
•	Destination CIDR Block – Where the traffic needs to go 

•	Target / Next Hop – Where OCI should forward the traffic 
```

OCI uses these rules to determine the **next hop for network traffic.** 

## What is a Custom Route Table?

A **Custom Route Table** is a user-created route table that allows us to define specific routing rules and associate them with particular subnets based on the **network and security requirements.**

**Default Route Table vs Custom Route Table**

**Default Route Table**

•	Automatically created with the **VCN** 

•	Provides basic routing 

•	Can be associated with multiple subnets 

**Custom Route Table**

•	Created **manually** 

•	Provides **customized routing** 

•	Allows different routing policies for different subnets 

•	Provides greater **control over traffic flow** 

## Why Do We Use Custom Route Tables?

I use Custom Route Tables when different subnets require **different traffic paths.**

**Common use cases:**

```
•	Network segmentation 

•	Security control 

•	Separate routing for public and private subnets 

•	Traffic steering through firewalls 

•	DRG-based hybrid connectivity 

•	Different routing policies for different workloads 
```

**Common Route Targets**

**Internet Gateway →** Public internet connectivity

**NAT Gateway →** Outbound internet access for private subnets

**Service Gateway →** Private access to supported OCI services

**DRG →** Connectivity to on-premises networks or other VCNs

**Private IP →** Forward traffic through a firewall or network appliance 

## Real-Time Example

**Public Subnet – Web Server**

```
Destination: 0.0.0.0/0

Target: Internet Gateway
```

This provides a route towards the **internet.**

**Private Subnet – Database Server**

```
Destination: 0.0.0.0/0

Target: NAT Gateway
```

This provides **outbound internet access** for updates and patches without directly exposing the private server to inbound internet traffic. 

**Working Flow**

```
Instance
↓
Subnet
↓
Route Table
↓
Destination CIDR Match
↓
Route Target / Next Hop
↓
Destination
```

## Practical Steps

Go to: **Networking → Virtual Cloud Networks → Select VCN → Routing → Route Tables**

Click **Create Route Table.**

**Provide:**

```
Name

Compartment
```

Click **Create.** 

**Add Route Rule**

Open the newly created **Custom Route Table.**

Go to **Route Rules → Add Route Rules.**

**Configure the required:**

```
Destination CIDR Block

Target Type

Target
```

**For example, for internet routing:**

```
Destination: 0.0.0.0/0

Target: Internet Gateway
```

Then **add** the route rule. 

**Associate wit Subnet**

Go to the required **Subnet.**

Click **Edit.**

Select the newly created **Custom Route Table.**

Click **Save Changes.** 

## Real-Time Scenario – Different Routing for Public and Private Subnets

### Scenario

I have a **Web Server** in a public subnet and a **Database Server** in a private subnet. Both require different network paths.

**Interview Answer**

I would create separate **Custom Route Tables** and associate them with the respective subnets. For the public subnet, I would use an **Internet 
Gateway**, while for the private subnet I would use a **NAT Gateway** for outbound internet connectivity.

## Real-Time Scenario – Traffic Must Pass Through a Firewall

### Scenario

The security team requires application traffic to pass through a **firewall or network appliance** before reaching the destination.

**Interview Answer**

I would configure a **Custom Route Table** with the appropriate **Private IP as the next hop,** so that traffic is steered through the firewall or 
network appliance.

## Troubleshooting

**Instance Cannot Reach the Destination**

I check the subnet's associated Route Table, the destination CIDR, and the configured route target.

**Internet Connectivity Not Working**

I verify whether the route has the correct 0.0.0.0/0 destination and whether the appropriate Internet Gateway or NAT Gateway is being used.

**Private Instance Cannot Access Internet**

I check whether the private subnet's route table has a route to the NAT Gateway and verify the required egress/security rules.

**Route Exists but Traffic Takes the Wrong Path**

I check for multiple matching routes, the destination CIDR, and the route precedence / longest-prefix match behavior.

Custom Route Table Not Taking Effect

I verify that the correct Custom Route Table is actually associated with the subnet.

**Important Interview Point**

A Route Table does not itself provide connectivity. It defines **where OCI should send the traffic**. Actual connectivity also depends on the 
**gateway, security rules, network path, and destination configuration.**

## Interview Answer – What is a Custom Route Table?

A **Custom Route Table** allows me to define specific routing rules for a subnet. I use it when different workloads require different traffic 
paths, such as routing public traffic through an **Internet Gateway**, private outbound traffic through a **NAT Gateway**, or traffic through a 
**firewall or DRG.**


**Quick Revision**

**Route Table →** Controls Traffic Direction

**Destination CIDR →** Where Traffic Goes

**Target →** Next Hop

**Internet Gateway →** Public Internet

**NAT Gateway →** Private Outbound Internet


**Service Gateway →** OCI Services

**DRG →** On-Prem / Other VCN Connectivity

**Private IP →** Firewall / Network Appliance

**Custom Route Table →** Customized Routing



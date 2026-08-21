# Lab — CIDR and IP Subnetting with MXToolbox

## 1. Objective

In this lab, we will understand **CIDR notation, subnet masks, IP address calculation**, and **IP subnetting** using the **MXToolbox Subnet Calculator**.

We will also understand how subnetting is used while designing OCI VCNs and subnets.

## 2. What is CIDR?

**CIDR (Classless Inter-Domain Routing)** is a method of allocating IP addresses using a flexible **prefix-length notation** instead of the traditional Class A, Class B and Class C approach. 

CIDR is represented as:

IP Address / Prefix Length

Example:

```
192.168.1.0/24
```

Here:

```
/24 → 24 bits are Network bits
Remaining 8 bits → Host bits
```

## 3. What Does /24 Mean?

An IPv4 address contains **32 bits.**

For:

```
192.168.1.0/24
```

The /24 means:

```
Network bits = 24
Host bits    = 32 - 24 = 8
```

Therefore:

```
2⁸ = 256 total IP addresses
```

So:

```
192.168.1.0/24 contains 256 total IP addresses.
```


## 4. CIDR Prefix and Subnet Mask

Some commonly used CIDR prefixes are:

**CIDR** | **Subnet   Mask** | **Total   IPs**
-- | -- | --
**/24** | 255.255.255.0 | 256
**/25** | 255.255.255.128 | 128
**/26** | 255.255.255.192 | 64
**/27** | 255.255.255.224 | 32
**/28** | 255.255.255.240 | 16

The original lab provides the same prefix-to-mask mapping and total IP counts. 

## 5. CIDR Host Calculation

For an IPv4 network:

```
Total IP Addresses = 2^(32 - Prefix Length)
```

Example 1

```
10.0.0.0/26
```

Host bits:

```
32 - 26 = 6
```

Therefore:

```
2⁶ = 64 IP addresses
```

Example 2

```
192.168.1.0/24
```

Host bits:

```
32 - 24 = 8
```

Therefore:

```
2⁸ = 256 IP addresses
```


## 6. What is IP Subnetting?

**IP Subnetting** means dividing a larger network into multiple smaller **sub-networks**, or subnets.

Subnetting helps with:

•	**IP address management**

•	**Network organization**

•	**Traffic segmentation**

•	**Security design**

•	**Efficient IP allocation**

The original lab describes subnetting as dividing a larger network into smaller networks for performance, security and IP management. 



## 7. Basic Subnetting Example

Consider:


```
10.0.0.0/24
```

This contains:

```
256 total IP addresses
```

Now suppose we divide it into /26 networks.

We are moving:

```
/24 → /26
```

That means we borrowed:

```
26 - 24 = 2 bits
```

Number of subnets:

```
2² = 4 subnets
```

Each subnet contains:

```
2⁶ = 64 total IP addresses
```

So:

```
10.0.0.0/24
       ↓
   /26 /26 /26 /26
```

The original lab uses exactly this /24 → /26 example. 

8. Subnetting Result

When:

```
10.0.0.0/24
```

is divided into /26 subnets, the result is:


**Subnet** | **Network   Address** | **Host   Range** | **Broadcast** | **Total   IPs**
-- | -- | -- | -- | --
1 | 10.0.0.0/26 | 10.0.0.1 –   10.0.0.62 | 10.0.0.63 | 64
2 | 10.0.0.64/26 | 10.0.0.65 –   10.0.0.126 | 10.0.0.127 | 64
3 | 10.0.0.128/26 | 10.0.0.129 –   10.0.0.190 | 10.0.0.191 | 64
4 | 10.0.0.192/26 | 10.0.0.193 –   10.0.0.254 | 10.0.0.255 | 64

## 9. How Did We Get These Subnets?

The /26 subnet mask is:

```
255.255.255.192
```

The block size is:

```
256 - 192 = 64
```

Therefore the networks increase by **64:**

```
0
64
128
192
```

So the four networks are:

```
10.0.0.0/26
10.0.0.64/26
10.0.0.128/26
10.0.0.192/26
```

**Interview Tip**

**If an interviewer gives you:**

10.0.0.0/24 divided into /26

**You should immediately say:**

2 bits are borrowed, giving 4 subnets, with 64 total IP addresses per subnet.


## 10. Generic IPv4 Usable IPs

In traditional IPv4 subnetting, the first and last addresses are generally not assigned to hosts:

•	**Network Address →** identifies the subnet 

•	**Broadcast Address →** used for broadcast 

Therefore, for a typical /26:

```
Total IPs = 64
Usable host IPs = 64 - 2 = 62
```

For example:

```
10.0.0.0/26

Network    → 10.0.0.0
Usable     → 10.0.0.1 – 10.0.0.62
Broadcast  → 10.0.0.63
```

This is why the original lab shows **62 usable addresses** for each /26. 

## 11. Important OCI Difference

For **OCI subnet planning**, don't blindly use the generic Total IPs - 2 rule.

OCI reserves **three IP addresses in each subnet**, so the number of IPs available for VNIC assignment is generally:

**Total IPs - 3**

For example, a:

```
10.0.0.0/26
```
has:

```
64 total IP addresses
```

But in OCI:

```
64 - 3 = 61
```

So the subnet has **61 addresses available for VNIC assignment.**

**Interview Point**

For generic IPv4 subnetting, /26 has 62 usable host addresses. In OCI, subnet capacity must account for OCI-reserved addresses, so a /26 subnet provides 61 assignable IP addresses.


## 12. Perform the Subnetting Exercise

**Use:**

Network:

```
10.0.0.0/24
```

Then divide it into:

```
/26
```

Verify that the calculator produces:

```
10.0.0.0/26
10.0.0.64/26
10.0.0.128/26
10.0.0.192/26
```

**Also verify the:**

•	Network address 

•	Host range 

•	Broadcast address 

•	Subnet mask 


## 13. Apply This Concept to OCI

This is where the subnetting concept becomes important for **OCI VCN design.**

Suppose we have:

**VCN:**

```
10.0.0.0/24
```

We need separate subnets for different workloads.

We can divide the address space into smaller CIDRs.

**For example:**

```
VCN: 10.0.0.0/24

       ├── Subnet-1
       │   10.0.0.0/26
       │
       ├── Subnet-2
       │   10.0.0.64/26
       │
       ├── Subnet-3
       │   10.0.0.128/26
       │
       └── Subnet-4
           10.0.0.192/26
```

This gives us a structured IP allocation plan.


## 14. CIDR Planning in OCI

Before assigning CIDRs to VCNs and subnets, we should consider:

**1. Required number of IPs**

Estimate how many VNICs/resources the subnet may need.

**2. Future growth**

Reserve enough address space for future resources.

**3. Network connectivity**

Check the CIDRs of:

•	Other VCNs 

•	On-premises networks 

•	Connected networks 

**4. Avoid overlapping CIDRs**

For example:

```
Existing VCN:
10.0.0.0/16

New VCN:
10.0.0.0/16
```

This is an **overlap.**

A non-overlapping range should be selected instead.


## 15. CIDR Size Selection

The prefix length determines the size of the network.

For example:

```
/24 → 256 total IPs
/25 → 128 total IPs
/26 → 64 total IPs
/27 → 32 total IPs
/28 → 16 total IPs
```

**Important Relationship**

**Larger prefix number = smaller network**

For example:

```
/24
 ↓
/25
 ↓
/26
 ↓
/27
```

The network gets **smaller** as the prefix length increases.

## 16. Common Interview Calculation

**How many IP addresses are available in a /27 network?**

Answer:

```
Host bits = 32 - 27
          = 5

Total IPs = 2⁵
          = 32
```

For generic IPv4:

```
Usable = 32 - 2
       = 30
```

For an OCI subnet, remember that **OCI reserves three addresses**, so the VNIC-assignable capacity is generally **29.**


## 17. Another Interview Calculation

**How many /26 subnets can you create from a /24 network?**

Calculation:

```
/26 - /24 = 2 borrowed bits


Number of subnets = 2²
                  = 4
```

Answer:

```
4 /26 subnets.
```


## 18. Interview Questions & Answers

### Q1. What is CIDR?

CIDR stands for Classless Inter-Domain Routing. It is a flexible method of allocating IP addresses using prefix-length notation such as /24 or /26.

### Q2. What does /24 mean?

It means the first 24 bits are used for the network portion and the remaining 8 bits are available for hosts.

### Q3. How many IP addresses are in a /24?

256 total IP addresses.

### Q4. How many IP addresses are in a /26?

64 total IP addresses.

### Q5. How many /26 subnets can be created from a /24?

4 subnets.

### Q6. How do you calculate the number of IP addresses?

Total IPs = 2^(32 - prefix length).

### Q7. What is subnetting?

Subnetting is the process of dividing a larger IP network into smaller subnetworks.

### Q8. Why do we use subnetting?

For better IP address management, network segmentation, security and efficient resource allocation.

### Q9. What happens when you change /24 to /26?

We borrow 2 host bits, creating 4 smaller subnets, with 64 total IP addresses in each subnet.

### Q10. What is the difference between /24 and /26?

A /24 has 256 total IP addresses, while a /26 has 64 total IP addresses. Therefore, /26 represents a smaller network.

### Q11. How do you identify the next /26 subnet?

A /26 has a block size of 64, so the network addresses increment by 64: 0, 64, 128, and 192 in the last octet.

### Q12. Why is CIDR planning important in OCI?

Because we need sufficient IP capacity for current and future resources and must avoid CIDR overlap with other VCNs or connected on-premises 
networks.

### Q13. What is the difference between generic IPv4 usable IP calculation and OCI subnet capacity?

In generic IPv4 subnetting, we normally subtract the network and broadcast addresses. OCI additionally reserves three addresses in each subnet, so 
OCI's assignable IP capacity is different.



## 24. Scenario-Based Interview Questions

### Scenario 1

**You have a VCN with 10.0.0.0/24 and need four equal-sized subnets. What CIDR would you use?**

I would use /26, because a /24 can be divided into four /26 subnets.



## Scenario 2

**Your application requires around 50 IP addresses. Which subnet would you consider between /24 and /26?**

I would consider a **/26**, because it provides **64 total IP addresses**. However, for OCI I would also check the actual assignable capacity and 
keep sufficient room for growth.



## Scenario 3

**You have an existing network using 10.0.0.0/16 and you are creating a new VCN. Can you use the same CIDR?**

I would avoid it if the networks need to communicate because **overlapping CIDRs can cause routing and connectivity issues.**



## Scenario 4

**An interviewer asks you to divide 10.0.0.0/24 into /27 networks. How many subnets will you get?**

We borrow **3 bits** because /27 - /24 = 3. Therefore, **2³ = 8 subnets**, with **32 total IP addresses per subnet**.



**One-line Interview Answer**

CIDR defines the network size using a prefix length, while subnetting uses that address space to create smaller networks for better IP management, 
segmentation and scalable network design.



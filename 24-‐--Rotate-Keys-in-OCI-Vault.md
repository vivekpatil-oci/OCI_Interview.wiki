# Rotate Keys in OCI Vault

## What is Key Rotation?

**Key Rotation** means creating a **new version** of an existing encryption key while keeping the same **key resource** active.

Instead of deleting the old key, OCI maintains multiple key versions:

```
Version 1
↓
Version 2
↓
Version 3
```

Each version belongs to the same **master key resource.**

**Purpose of Key Rotation**

Key rotation is used to:

```
•	Improve security 

•	Reduce long-term key exposure 

•	Protect against compromised keys 

•	Meet compliance requirements 

•	Follow enterprise security standards 
```

**How Key Rotation Works**

OCI Vault uses **key versioning.**

**When rotation occurs:**

```
•	OCI creates a new key version 

•	The newest version becomes active 

•	Older versions remain available for decryption 
```

**Working Flow**

```
Application
↓
OCI Vault
↓
Key Version 1 → Old Data
Key Version 2 → New Data
↓
Encrypted Storage
```

**Key Versioning**

OCI Vault does not normally replace the old key during rotation.

**Instead:**

```
•	Multiple key versions are maintained 

•	New encryption uses the latest key version 

•	Old encrypted data continues to use the previous key versions 
```

**This helps maintain:**

```
•	No data loss 

•	No application downtime 

•	Backward compatibility 
```


**Types of Key Rotation**

**1. Manual Key Rotation**

In manual rotation, the **administrator manually rotates the key.**

**The administrator:**

```
•	Opens the Vault 

•	Selects the required Master Encryption Key 

•	Creates a new key version 
```

**Advantages**

```
•	Full administrative control 

•	Suitable for planned maintenance 

•	Useful for sensitive environments 
```

**Disadvantages**

```
•	Requires manual effort 

•	Risk of human error 

•	Rotation may be forgotten 
```

**2. Automatic Key Rotation**

In automatic rotation, OCI **automatically rotates the key based on a configured schedule.**

**Example:**

```
Every 90 Days
↓
OCI creates a new key version
```

**Advantages**

```
•	Reduces manual effort 

•	Improves consistency 

•	Helps with compliance 

•	Provides better security practice 
```

**Disadvantages**

```
•	Less manual control 

•	Requires proper monitoring 
```

**OCI Services That Use Key Rotation**

OCI Vault can integrate with services such as:

```
•	Block Volume 

•	Boot Volume 

•	Object Storage 

•	Databases 

•	File Storage 

•	Kubernetes Secrets 

•	OCI Functions 
```

**What Happens After Rotation?**

**Existing Data**

Old encrypted data continues to use the **old key version for decryption.**

**New Data**

New encryption operations use the **newest key version.**

**Example**

```
Version 1
→ Used for existing encrypted data

Version 2
→ Used for new encryption operations
```
**Common Key Rotation Schedule**

Organizations may rotate keys according to their security policy, for example:

```
•	30 days 

•	60 days 

•	90 days 

•	180 days 

•	Annually 
```

The actual rotation period depends on the organization's **security policy and compliance requirements.**

**Difference Between Key Rotation and New Key Creation**

**Key Rotation**

```
•	Creates a new key version 

•	Uses the same key resource 

•	Maintains compatibility 

•	Used for regular security updates 
```

**New Key Creation**

```
•	Creates a completely new key 

•	Creates a different key resource 

•	May require application updates 

•	Commonly used for new workloads 
```

##Practical Steps – Manual Key Rotation

### Step 1

Open the required **Vault.**

### Step 2

•	Go to **Master Encryption Keys.**

•	Select the **key** that you want to rotate.

•	Click the **three dots (…)** next to the key.

•	Select **Rotate Key.**

•	Click **Confirm Rotate Key.**

### Step 3

OCI creates a **new key version.**

Verify that the **latest key version** is available and its status is **Enabled.**

**Final Result**

The same **key resource** now contains a **new key version**, while the previous version remains available for handling existing encrypted data.

## Real-Time Scenario – Security Team Requests Key Rotation

**Scenario**

The security team asks me to rotate an encryption key because the key has been used for a long period.

**Approach**

I verify the existing **Master Encryption Key**, perform the **key rotation**, and verify that the **new key version is enabled.**

**Interview Answer**

I would rotate the existing encryption key by creating a **new key version** while keeping the same key resource. I would then verify that the 
**latest version is enabled** and that existing encrypted data can continue to be handled using the previous version.

## Real-Time Scenario – Compromised Key

**Scenario**

The security team suspects that an encryption key may have been compromised.

**Approach**

I follow the organization's **key rotation process**, create a **new key version**, verify that the new version is active, and ensure that 
applications and OCI resources continue to work as expected.

**Interview Answer**

If a key is suspected to be compromised, I would follow the security team's rotation procedure and create a **new key version**. I would verify 
the new version and monitor the dependent resources for any issues.

## Troubleshooting – Key Rotation

### Key Rotation Fails

I check the **Vault**, selected **Master Encryption Key, key state**, required **permissions**, and the error displayed during rotation.

### New Key Version is Not Available

I verify the **key status**, refresh the key details, and check whether the rotation operation completed successfully.

### New Key Version is Not Enabled

I verify the **key version status** and confirm that the newly created version has reached the expected **Enabled** state.

### Application Has an Issue After Rotation

I verify which **key version** the application or OCI resource is using, check the **key configuration**, and verify the required **IAM permissions.**

### Existing Data Cannot Be Decrypted

I verify whether the required **previous key version** is still available and check the resource's **key configuration and permissions.**

## Interview Cross Questions

### Q: What is key rotation?

Key rotation means creating a **new version of an existing encryption key** while keeping the same key resource.

### Q: Does key rotation delete the old key?

No. The previous **key version remains available** so that existing encrypted data can continue to be handled.

### Q: What happens to new data after rotation?

New encryption operations use the **latest key version.**

### Q: What happens to existing encrypted data?

Existing encrypted data continues to use the **previous key version for decryption.**

### Q: What is the difference between key rotation and creating a new key?

Key rotation creates a **new version of the same key resource**, while creating a new key creates a **completely separate key resource.**

### Q: Why do organizations rotate keys?

To **reduce long-term key exposure**, improve security, protect against compromised keys, and meet **security and compliance requirements.**



## Quick Revision

**Key Rotation →** New Version

**Same Key Resource →** Multiple Versions

**New Data →** Latest Key Version

**Existing Data →** Previous Key Version

**Manual Rotation →** Administrator

**Automatic Rotation →** Scheduled Rotation

**Key Rotation ≠ New Key Creation**





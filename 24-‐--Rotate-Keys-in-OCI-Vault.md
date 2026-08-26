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

## Interview Question & Scenario 

### Q1. What is Key Rotation in OCI Vault?

**Answer:**

Key Rotation means creating a new version of an existing encryption key while keeping the same key resource active. The previous key versions are 
maintained for handling existing encrypted data.

### Q2. Why do organizations rotate encryption keys

**Answer:**

Key rotation is used to improve security, reduce long-term key exposure, protect against compromised keys, and meet security and compliance 
requirements.

### Q3. What happens when a key is rotated?

**Answer:**

OCI creates a new key version, and the newest version becomes active. Older key versions remain available for decrypting existing encrypted data.

### Q4. Does key rotation delete the old key?

**Answer:**

No. Key rotation creates a new version of the same key resource. The previous key version remains available so that existing encrypted data can 
continue to be handled.

### Q5. What happens to new data after key rotation?

**Answer:**

New encryption operations use the latest key version.

### Q6. What happens to existing encrypted data after key rotation?

**Answer:**

Existing encrypted data continues to use the previous key version for decryption.



### Q7. What is the key versioning concept in OCI Vault?

**Answer:**

OCI Vault maintains multiple versions of the same key resource. During rotation, a new version is created instead of replacing the existing key. 
New encryption uses the latest version, while older versions remain available for existing encrypted data.

### Q8. What is the difference between Key Rotation and New Key Creation?

**Answer:**

Key Rotation creates a new version of the same key resource, while New Key Creation creates a completely separate key resource.

Key rotation is generally used for regular security updates, while a new key may be created for a new workload or separate requirement.

### Q9. What are the types of Key Rotation?

**Answer:**

The document covers:

•	Manual Key Rotation — performed manually by an administrator.

•	Automatic Key Rotation — performed automatically according to a configured schedule.

### Q10. What is Manual Key Rotation?

**Answer:**

In manual rotation, the administrator opens the Vault, selects the required Master Encryption Key, and creates a new key version.

### Q11. What is Automatic Key Rotation?


**Answer:**

Automatic rotation creates a new key version automatically based on a configured schedule, reducing the need for manual intervention.

### Q12. What are the advantages of Automatic Key Rotation?

**Answer:**

It reduces manual effort, improves consistency, helps with compliance, and supports better security practices.

### Q13. What factors determine the key rotation frequency?

**Answer:**

The rotation period depends on the organization's security policy and compliance requirements. Examples may include 30, 60, 90, 180 days, or 
annually.



### Q14. How would you manually rotate a key in OCI Vault?

**Answer:**

I would:

1.	Open the required Vault.

2.	Go to Master Encryption Keys.

3.	Select the required key.

4.	Click the three dots (…) next to the key.

5.	Select Rotate Key.

6.	Confirm the rotation.

7.	Verify that the new key version is created and Enabled.

### Q15. How do you verify that key rotation was successful?

**Answer:**

I verify that a new key version has been created and that its status is Enabled. I also verify that the previous version remains available for 
existing encrypted data.


### Q16. What is the impact of key rotation on existing and new data?

**Answer:**

Key rotation does not normally replace the old key version. New encryption operations use the latest key version, while existing encrypted data 
continues to rely on the previous key version for decryption.

This allows key rotation without requiring all existing encrypted data to be immediately re-encrypted.

### Q17. Does key rotation require application downtime?

**Answer:**

The document describes key versioning as maintaining compatibility so that existing encrypted data can continue to be handled using previous 
versions. Therefore, key rotation is designed to avoid unnecessary application downtime, although dependent applications and resources should 
still be verified after rotation.

### Q18. Why is key versioning important?

**Answer:**

Key versioning allows OCI to maintain old and new key versions under the same key resource. This allows new encryption operations to use the 
latest version while existing encrypted data can continue to use previous versions for decryption.

### Q19. When would you create a completely new key instead of rotating an existing key?

**Answer:**

I would create a new key when I need a completely separate key resource, such as for a new workload or a different security requirement. If I only 
need a regular security update to an existing key, I would use key rotation.



### Q20. Scenario: Security Team Requests Key Rotation

**Question:**

The security team asks you to rotate an encryption key because it has been used for a long period. How would you approach it?

**Answer:**

I would verify the existing Master Encryption Key, perform the key rotation, and verify that the new key version is created and Enabled.

I would also confirm that the previous key version remains available so that existing encrypted data can continue to be handled.

### Q21. Scenario: Key Is Suspected to Be Compromised

**Question:**

The security team suspects that an encryption key may have been compromised. What would you do?

**Answer:**

I would follow the organization's security and key-rotation procedure, create a new key version, verify that the new version is active, and 
monitor the dependent applications and OCI resources for any issues.

### Q22. Scenario: Key Rotation Fails

**Question:**

A key rotation operation fails. How would you troubleshoot it?

**Answer:**

I would check the Vault, selected Master Encryption Key, key state, required permissions, and the error displayed during the rotation operation.

### Q23. Scenario: New Key Version Is Not Available

**Question:**

You performed key rotation, but the new key version is not visible. What would you check?

**Answer:**

I would verify the key status, refresh the key details, and confirm whether the rotation operation completed successfully.

### Q24. Scenario: New Key Version Is Not Enabled

**Question:**

The new key version was created, but it is not in the Enabled state. What would you check?

**Answer:**

I would verify the key version status and confirm whether the newly created version has reached the expected Enabled state before relying on it 
for new encryption operations.

### Q25. Scenario: Application Has an Issue After Rotation

**Question:**

An application starts experiencing issues after key rotation. How would you troubleshoot it?

**Answer:**

I would verify which key version the application or OCI resource is using. Then I would check the key configuration and required IAM permissions 
to determine whether the application is able to use the expected key version.

### Q26. Scenario: Existing Data Cannot Be Decrypted

**Question:**

Existing encrypted data cannot be decrypted after key rotation. What would you check?

**Answer:**

I would verify whether the required previous key version is still available. Then I would check the resource's key configuration and required 
permissions to confirm that the application or resource can access the required key version.



### Q27. What is your general troubleshooting approach for OCI Vault key rotation?

**Answer:**

I would troubleshoot the rotation process layer by layer. First, I verify the Vault and Master Encryption Key, then check the key state and 
required permissions. If the rotation operation fails, I review the displayed error.

After rotation, I verify that the new key version exists and is Enabled. If dependent applications have issues, I verify the key version being 
used, key configuration, and IAM permissions.

Vault → Master Encryption Key → Key State → IAM Permissions → Rotation Operation → New Key Version → Key Version Status → Dependent 
Resource/Application.

### Q28. What would you verify after every production key rotation?

**Answer:**

I would verify:

New Key Version Created → Version Enabled → Previous Version Available → Key Configuration → Dependent Application/OCI Resource

This confirms that the new version is ready while existing encrypted data can still be handled using the previous version.



### Q29. Does key rotation create a new key resource?

**Answer:**

No. Key rotation creates a new version of the existing key resource.

### Q30. Can multiple key versions exist under the same key resource?

**Answer:**

Yes. OCI Vault maintains multiple key versions under the same master key resource.

### Q31. Which key version is used for new encryption?

**Answer:**

The latest key version is used for new encryption operations.

### Q32. Which key version is used for existing encrypted data?

**Answer:**

Existing encrypted data continues to use the previous key version for decryption.

### Q33. Does key rotation mean re-encrypting all existing data?

**Answer:**

Not necessarily. The document describes key versioning where new encryption uses the latest version while existing encrypted data continues to use 
previous versions for decryption.

### Q34. What is the key difference between Key Rotation and New Key Creation?

**Answer:**

Key Rotation → New version of the same key resource

New Key Creation → Completely separate key resource

### Q35. How would you explain Key Rotation in a 3.5-year experience interview?

**Answer:**

Key rotation means creating a new version of an existing encryption key while keeping the same key resource. After rotation, new encryption 
operations use the latest key version, while previous key versions remain available to handle existing encrypted data.

I would also verify the new version is Enabled and monitor dependent resources after the rotation.



## Quick Revision

**Key Rotation →** New Version

**Same Key Resource →** Multiple Versions

**New Data →** Latest Key Version

**Existing Data →** Previous Key Version

**Manual Rotation →** Administrator

**Automatic Rotation →** Scheduled Rotation

**Key Rotation ≠ New Key Creation**





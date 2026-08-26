# Encrypt Block Volume with Customer-Managed Keys

## What is Customer-Managed Encryption?

Encrypting a **Block Volume with Customer-Managed Keys** means protecting the OCI Block Volume using an encryption key created and controlled by the customer through **OCI Vault.**

Instead of using **Oracle-Managed Keys**, the customer selects their own **Vault encryption key** for better control, security, and compliance. 

**Purpose**

```
•	Protect stored Block Volume data 

•	Provide customer control over encryption keys 

•	Improve security and compliance 

•	Support centralized key management through OCI Vault 
```

**Benefits**

```
•	Full customer control 

•	Better security and compliance 

•	Key rotation support 

•	Centralized key management 


•	Secure storage protection 
```

**Working Flow**

```
OCI Compute Instance
        ↓
Block Volume
        ↓
Encrypted using Customer-Managed Key
        ↓
OCI Vault
        ↓
Customer-Managed Encryption Key
```

OCI securely retrieves the **Vault key** whenever the Block Volume is accessed. 

## Practical Steps

### Step 1 – Open Block Volume

Go to: **Storage → Block Storage → Block Volumes**

Select the required **existing Block Volume.**

### Step 2 – Assign Encryption Key

Inside the Block Volume, locate **Encryption Key.**

Click **Assign.** 

### Step 3 – Select Customer-Managed Key

Inside **Assign Master Encryption Key:**

```
Select the required:

•	Vault 

•	Master Encryption Key 
```

Click **Assign.** 

The **customer-managed encryption key is successfully assigned to the Block Volume.**

## Interview Question & Answer 


### Q1. What is Customer-Managed Encryption for a Block Volume?

**Answer:**

Customer-managed encryption means protecting an OCI Block Volume using an encryption key that is **created and controlled by the customer through 
OCI Vault**, instead of using Oracle-managed keys.

### Q2. Why would you use a Customer-Managed Key for a Block Volume?

**Answer:**

I would use it when the organization requires greater **control over encryption keys, security, compliance, and centralized key management** 
through OCI Vault.

### Q3. What are the main benefits of Customer-Managed Encryption?

**Answer:**

The main benefits are **customer control, better security and compliance, key rotation support, centralized key management, and secure storage 
protection**.

### Q4. Where is the Customer-Managed Encryption Key stored?

**Answer:**

The encryption key is managed through **OCI Vault**.

### Q5. What is the difference between Oracle-Managed and Customer-Managed encryption?

**Answer:**

With **Oracle-managed keys**, OCI manages the encryption key. With **customer-managed keys**, the customer controls the key through OCI Vault.

### Q6. What is the basic encryption flow for a Block Volume using a Customer-Managed Key?

**Answer:**

The Block Volume is associated with a customer-managed encryption key that is managed through OCI Vault.

```
OCI Compute Instance → Block Volume → Customer-Managed Encryption → OCI Vault → Customer-Managed Encryption Key.
```

### Q7. How do you assign a Customer-Managed Key to an existing Block Volume?

**Answer:**

I go to:

```
Storage → Block Storage → Block Volumes
```

Then I select the required Block Volume, open the **Encryption Key** option, click **Assign**, select the required **Vault and Master Encryption 
Key**, and click **Assign**.

### Q8. What do you select while assigning the Master Encryption Key?

**Answer:**

I select the required:

```
•	Vault

•	Master Encryption Key
```

### Q9. What happens after successfully assigning the Customer-Managed Key?

**Answer:**

The selected customer-managed encryption key is assigned to the Block Volume, and OCI uses the Vault key when the Block Volume is accessed.

### Q10. When would you choose Customer-Managed Encryption for a Block Volume?

**Answer:**

I would choose it when the workload contains **sensitive data** and the organization requires customer control over encryption key management for 
security, compliance, or organizational policies.

### Q11. What would you check if Customer-Managed Key assignment fails?

**Answer:**

I would verify the **selected Vault, Master Encryption Key, key status, and the permissions required to use the key**.

### Q12. What would you check if the Master Encryption Key is not available?

**Answer:**

I would verify the selected **Vault, key availability, and whether the key is in the required state**.

### Q13. What would you check if the key assignment is not successful?

**Answer:**

I would verify the **Block Volume configuration, Vault key, and required IAM permissions**.

### Q14. Scenario: Sensitive Block Volume Data

**Question:**

An application stores sensitive data in a Block Volume and the security team requires the volume to use a Customer-Managed Encryption Key. How 
would you approach it?

**Answer:**

I would open the **Block Volume**, go to the **Encryption Key** option, select the required **Vault and Master Encryption Key**, and assign it to 
the volume.

### Q15. Scenario: Encryption Key Assignment Fails

**Question:**

You try to assign a Customer-Managed Key to a Block Volume, but the operation fails. How would you troubleshoot it?

**Answer:**

I would check the **selected Vault, Master Encryption Key, key status, and required permissions** to use the key.

### Q16. Scenario: Master Encryption Key Is Not Available

**Question:**

The required Master Encryption Key is not available for selection. What would you check?

**Answer:**

I would verify the **selected Vault, key availability, and key state** to ensure that the required key is available in the expected state.

### Q17. Scenario: Key Assignment Is Not Successful

**Question:**

The key appears to be selected, but the Block Volume encryption configuration is not successful. What would you check?

**Answer:**

I would verify the **Block Volume configuration, Vault key, and IAM permissions** required for the operation.

### Q18. What is your general troubleshooting approach for Block Volume Customer-Managed Encryption?

**Answer:**

I would troubleshoot the configuration layer by layer. First, I verify the **Block Volume configuration**, then the selected **Vault and Master 
Encryption Key**. After that, I check the **key status and required IAM permissions**.

```
Block Volume → Vault → Master Encryption Key → Key Status → IAM Permissions → Encryption Key Assignment
```

This helps me identify whether the issue is related to the **volume configuration, Vault key, key state, or permissions**.

### Q19. Why would you use a Customer-Managed Key instead of an Oracle-Managed Key?

**Answer:**

Customer-managed keys provide greater control over encryption key management, which can be required for **security, compliance, and organizational 
policies**.

### Q20. Does Customer-Managed Encryption mean the key is stored inside the Block Volume?

**Answer:**

No. The encryption key is managed through **OCI Vault**, while the Block Volume uses that key for its encryption configuration.

### Q21. What is the main advantage of Customer-Managed Encryption?

**Answer:**

The main advantage is **greater customer control over encryption and key management**.

### Q22. Does Customer-Managed Encryption support key rotation?

**Answer:**

Yes. The document identifies **key rotation support** as one of the benefits of customer-managed encryption.

### Q23. How would you explain Customer-Managed Block Volume Encryption in a 3.5-year experience interview?

**Answer:**

If a Block Volume contains sensitive data and the organization requires customer-controlled encryption, I would use a **Customer-Managed 
Encryption Key from OCI Vault**. I would select the required Vault and Master Encryption Key from the Block Volume's Encryption Key option and 
assign it.

If the assignment fails, I would troubleshoot the **Vault, Master Encryption Key, key status, Block Volume configuration, and IAM permissions**.



## Quick Revision

**Block Volume →** Storage

**Customer-Managed Key →** OCI Vault

**Encryption Key →** Master Encryption Key

**Oracle-Managed →** OCI controls the key

**Customer-Managed →** Customer controls the key

**Main Benefit →** More contol over encryption and key management


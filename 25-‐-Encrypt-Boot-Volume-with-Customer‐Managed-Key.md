# Encrypt Boot Volume with Customer-Managed Key

## Boot Volume

A **Boot Volume** is the primary storage disk attached to a **Compute Instance.**

**It contains:**

```
•	Operating System 

•	System files 

•	Installed applications 

•	Boot data 
```

OCI allows the Boot Volume to be encrypted using a **customer-managed encryption key stored in OCI Vault.** 

### Why Encrypt Boot Volume Using OCI Vault?

•	Improve data security 

•	Protect operating system files 

•	Centralized encryption key management 

•	Better access control using IAM policies 

•	Support key rotation and auditing 

•	Meet enterprise security requirements 

**Working Flow**

```
Compute Instance
        ↓
Boot Volume
        ↓
Encrypted using Vault Key
        ↓
OCI Vault
        ↓
Customer-Managed Encryption Key
```

When the instance boots, OCI accesses the required encryption key and the **Boot Volume is decrypted securely**, allowing the instance to start normally. 

## Practical Steps

### Step 1 – Open Boot Volume

Open the required **Compute Instance.**

Go to: **Storage → Boot Volume**

### Step 2 – Assign Encryption Key

Inside the **Boot Volume**, locate **Encryption Key** and click **Assign.** 

### Step 3 – Select Master Encryption Key

Under **Assign Master Encryption Key:**

**Select the required:**

```
•	Vault 

•	Master Encryption Key 
```

If a **policy error** appears, the required IAM policy must be configured for the service. 

### Step 4 – Create IAM Policy

Go to: **Identity & Security → Policies**

Select the required **compartment** and click **Create Policy.**

**Provide:**

```
•	Name 

•	Description 

•	Compartment 
```

**Add the required policy:**

```
allow service blockstorage to use keys in compartment <COMPARTMENT_NAME>
```

Then click **Create.**

### Step 5 – Assign the Key Again

After creating the required policy, go back to the **Boot Volume.**

Select: **Assign Master Encryption Key**

**Then select:**

```
•	Vault 

•	Master Encryption Key 
```

Click **Assign.**

The **customer-managed encryption key is now assigned to the Boot Volume.**

## Interview Question & Scenario 

### Q1. What is a Boot Volume?

**Answer:**

A Boot Volume is the primary storage disk attached to a Compute Instance. It contains the **operating system, system files, installed 
applications, and boot data**.

### Q2. Can a Boot Volume be encrypted using a customer-managed key?

**Answer:**

Yes. OCI allows a Boot Volume to be encrypted using a **customer-managed encryption key stored in OCI Vault**.

### Q3. Why would you use a customer-managed key for Boot Volume encryption?

**Answer:**

It provides **better data security, centralized encryption key management, IAM-based access control, key rotation, auditing, and support for 
enterprise security requirements**.

### Q4. What is the basic flow of Boot Volume encryption using OCI Vault?

**Answer:**

The Boot Volume is associated with a customer-managed encryption key stored in OCI Vault.

```
Compute Instance → Boot Volume → Vault Key → OCI Vault → Customer-Managed Encryption Key.
```

### Q5. What happens when the Compute Instance boots?

**Answer:**

OCI accesses the required encryption key and securely decrypts the Boot Volume so that the instance can start normally.

### Q6. How do you assign a customer-managed key to a Boot Volume?

**Answer:**

I open the required Compute Instance and go to **Storage → Boot Volume**. In the Boot Volume, I select **Encryption Key → Assign**, then select 
the required **Vault and Master Encryption Key** and assign it.

### Q7. What would you do if a policy error appears while assigning the key?

**Answer:**

I would verify and configure the required **IAM policy for the Block Storage service** to allow it to use the customer-managed key. After creating 
the policy, I would return to the Boot Volume and assign the Vault key again.

### Q8. What IAM policy is required for Block Storage to use the key?

**Answer:**

```
allow service blockstorage to use keys in compartment <COMPARTMENT_NAME>
```

This allows the Block Storage service to use the customer-managed key.

### Q9. Why is IAM important when assigning a customer-managed key?

**Answer:**

The **Block Storage service must have permission to use the customer-managed key**. Without the required IAM policy, the key may not be assignable 
to the Boot Volume.

### Q10. What would you check if assigning a customer-managed key to a Boot Volume fails?

**Answer:**

I would verify the selected **Vault, Master Encryption Key, key status, and the IAM policy required for Block Storage to use the key**. The IAM 
policy is an important check because the Block Storage service requires permission to use the customer-managed key.

### Q11. What would you check if the policy error occurs while assigning the key?

**Answer:**

I would verify whether the required **Block Storage service policy** exists in the appropriate compartment.

The required policy is:

```
allow service blockstorage to use keys in compartment <COMPARTMENT_NAME>
```

After configuring the policy, I would retry assigning the Master Encryption Key.

### Q12. What would you check if the key is assigned but the configuration is not successful?

**Answer:**

I would verify the **key status, selected Vault, Master Encryption Key, and required service permissions**.

### Q13. Scenario: Boot Volume Requires Customer-Managed Encryption

**Question:**

The security team requires the operating system data of a Compute Instance to use a customer-managed encryption key. How would you approach it?

**Answer:**

I would open the **Boot Volume** and assign the required **Master Encryption Key** from OCI Vault. If the operation fails because of permissions, 
I would configure the required **Block Storage IAM policy** and then retry the key assignment.

The flow is:

```
Boot Volume → Assign Encryption Key → Vault → Master Encryption Key → IAM Permission → Assign Key.
```

### Q14. Scenario: Key Assignment Fails

**Question:**

You try to assign a customer-managed key to a Boot Volume, but the operation fails. How would you troubleshoot it?

**Answer:**

I would verify the **selected Vault, Master Encryption Key, key status, and IAM policy**. I would specifically check whether the Block Storage 
service has permission to use the selected key.

### Q15. Scenario: Policy Error During Key Assignment

**Question:**

You receive a policy error while assigning the Master Encryption Key. What would you do?

**Answer:**

I would verify whether the required **Block Storage service IAM policy** exists in the appropriate compartment. If it is missing, I would create 
the required policy and then retry the key assignment.

### Q16. Scenario: Key Is Assigned but Configuration Is Not Successful

**Question:**

The key appears to be assigned, but the configuration is not successful. What would you check?

**Answer:**

I would verify the **key status, selected Vault, Master Encryption Key, and service permissions** to confirm that the Block Storage service can 
use the key correctly.

### Q17. What is your general troubleshooting approach for Boot Volume customer-managed encryption?

**Answer:**

I would troubleshoot the configuration layer by layer. First, I verify the **Boot Volume and selected Vault**. Then I check the **Master 
Encryption Key and its status**.

After that, I verify the **IAM policy for the Block Storage service** and confirm that the service has permission to use the key. Finally, I retry 
the key assignment and verify the configuration.



```
Boot Volume → Vault → Master Encryption Key → Key Status → IAM Policy → Block Storage Permission → Key Assignment.

```

### Q18. What is the most important troubleshooting point in this configuration?



**Answer:**

The most important point is the **IAM policy**. The **Block Storage service must have permission to use the customer-managed key** before the key 
can be assigned to the Boot Volume.

### Q19. Does assigning a customer-managed key automatically give Block Storage permission to use it?

**Answer:**

No. The required **IAM policy** must allow the Block Storage service to use the customer-managed key.

### Q20. Which OCI service requires permission to use the key for Boot Volume encryption?

**Answer:**

The **Block Storage service** requires permission to use the customer-managed encryption key.

### Q21. What is the role of OCI Vault in Boot Volume encryption?

**Answer:**

OCI Vault stores and manages the **customer-managed encryption key** that is used to protect the Boot Volume.

### Q22. What is the difference between the Boot Volume and the Vault Key?

**Answer:**

The **Boot Volume** stores the operating system, system files, applications, and boot data. The **Vault Key** is the customer-managed encryption 
key used to protect the Boot Volume's stored data.

### Q23. How would you explain this configuration in a 3.5-year experience interview?

**Answer:**

If a Boot Volume requires customer-managed encryption, I assign a **Master Encryption Key from OCI Vault** to the Boot Volume. If the assignment 
fails because of permissions, I verify the IAM policy and ensure that the **Block Storage service is allowed to use keys in the required 
compartment**. After configuring the policy, I assign the Vault key again and verify the configuration.





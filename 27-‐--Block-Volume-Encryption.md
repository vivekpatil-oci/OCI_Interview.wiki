# Block Volume Encryption

## What is Block Volume Encryption?

OCI **Block Volumes** are encrypted at rest to protect the data stored on the volume.

**Encryption can be configured using:**

```
•	Oracle-Managed Keys 

•	Customer-Managed Keys 
```

With customer-managed encryption, the key is maintained in **OCI Vault.**

**Working Flow**

```
Compute Instance
↓
Block Volume
↓
Encryption
↓
Encrypted Data
↓
OCI Storage
```

If a **Customer-Managed Key** is used:

```
Block Volume
↓
OCI Vault
↓
Master Encryption Key
```

## Practical Step

### Step 1:Creating an Encrypted Block Volume

Go to: **OCI Console → Storage → Block Storage → Block Volumes → Create Block Volume**

**Select:**

```
•	Compartment 

•	Availability Domain 

•	Volume Name 

•	Volume Size 

•	Performance 
```

Under **Encryption**, select the required encryption option.

If customer-managed encryption is required, select the required **Vault** and **Master Encryption Key.**

Click **Create Block Volume.**

### Step 3: Attaching the Block Volume

Open the required **Compute Instance.**

Go to: **Resources → Attached Block Volumes**

Click **Attach Block Volume.**

Select the required **Block Volume** and configure the attachment according to the requirement.

Click **Attach.**

After attachment, verify that the volume is in the **Attached** state.

### Step 4: Linux Verification

After connecting to the Compute Instance, verify the attached disk:

```
lsblk
```
You can identify the newly attached block device from the output.

If required, format and mount the volume according to the application requirement.

**Important Point**

Encryption happens at the **OCI storage layer**. The application does not need to manually encrypt every block before writing data to the Block 
Volume.

## Interview Questions & Scenario 

### Q1. What is Block Volume Encryption?

**Answer:**

OCI Block Volumes are **encrypted at rest** to protect the data stored on the volume. Encryption can use either **Oracle-Managed Keys** or 
**Customer-Managed Keys**.

### Q2. What is the basic encryption flow for a Block Volume?

**Answer:**

The data written to the Block Volume is encrypted at the OCI storage layer and stored as encrypted data.

```
Compute Instance → Block Volume → Encryption → Encrypted Data → OCI Storage
```

### Q3. What is the difference between Oracle-Managed and Customer-Managed Keys?

**Answer:**

With **Oracle-Managed Keys**, OCI manages the encryption key. With **Customer-Managed Keys**, the key is maintained through **OCI Vault**, giving 
the customer greater control over key management.

### Q4. Does the application need to perform encryption before writing data to Block Volume?

**Answer:**

No. Encryption happens at the **OCI storage layer**, so the application does not need to manually encrypt every block before writing data to the 
Block Volume.

### Q5. How do you create an encrypted Block Volume?

**Answer:**

I go to: **OCI Console → Storage → Block Storage → Block Volumes → Create Block Volume**

I configure the required **Compartment, Availability Domain, Volume Name, Volume Size, and Performance**. Under **Encryption**, I select the 
required encryption option. If customer-managed encryption is required, I select the required **Vault and Master Encryption Key**, and then create 
the volume.

### Q6. How do you attach the encrypted Block Volume to a Compute Instance?

**Answer:**

I open the required Compute Instance and go to: **Resources → Attached Block Volumes → Attach Block Volume**

I select the required Block Volume, configure the attachment as required, and click **Attach**. Afterward, I verify that the volume is in the 
**Attached** state.

### Q7. How do you verify the attached Block Volume from Linux?

**Answer:**

After connecting to the Compute Instance, I use:

```
lsblk
```

This allows me to identify the newly attached block device. If required, I then format and mount the volume according to the application 
requirement.

### Q8. What is the flow when using a Customer-Managed Key?

**Answer:**

When customer-managed encryption is used, the Block Volume uses the required key managed through OCI Vault.

```
Block Volume → OCI Vault → Master Encryption Key
```

### Q9. How would you handle a Block Volume that contains sensitive application data?

**Answer:**

I would create the Block Volume with the required **encryption configuration**, attach it to the Compute Instance, and verify that the volume is 
available to the operating system.

If customer-managed encryption is required, I would use the appropriate **Vault Master Encryption Key**.

### Q10. Can an existing Block Volume be changed from default encryption to Customer-Managed Encryption?

**Answer:**

I would first verify whether the existing Block Volume supports the required **encryption-key change**. If supported, I would assign the required 
customer-managed key.

If the operation is not supported, I would follow the approved migration approach, such as **creating a new encrypted volume and migrating the 
data**.

### Q11. What would you check if a Customer-Managed Key cannot be selected?

**Answer:**

I would verify the **Vault, Master Encryption Key, key state, and required IAM permissions**.

### Q12. What would you check if a Block Volume cannot be created?

**Answer:**

I would check the selected **Compartment, Availability Domain, volume configuration, capacity availability, and any error returned by OCI**.

### Q13. What would you check if a Block Volume cannot be attached?

**Answer:**

I would verify the **instance state, Availability Domain, attachment configuration, and whether the volume is already attached where applicable**.

### Q14. Scenario: Application Data Requires Encryption

**Question:**

An application requires a separate Block Volume to store sensitive data. How would you approach it?

**Answer:**

I would create the Block Volume with the required **encryption configuration**, attach it to the Compute Instance, and verify that the volume is 
available to the operating system.

If customer-managed encryption is required, I would use the appropriate **Vault Master Encryption Key**.

### Q15. Scenario: Existing Block Volume Requires Customer-Managed Encryption

**Question:**

An existing Block Volume is using the default encryption configuration, but the security team requires a Customer-Managed Key. What would you do?

**Answer:**

I would first verify whether the existing volume supports changing its encryption key. If supported, I would assign the required customer-managed 
key.

If it is not supported, I would create a **new Block Volume with the required customer-managed encryption** and migrate the data according to the 
approved procedure.

### Q16. Scenario: Application Cannot Access the Attached Volume

**Question:**

The Block Volume is attached to the Compute Instance, but the application cannot access it. How would you troubleshoot it?

**Answer:**

I would first check whether the volume appears at the OS level using:

```
lsblk
```

Then I would verify the **mount point, filesystem, permissions, and application configuration**.

### Q17. Scenario: Application Has I/O Issues After Volume Attachment

**Question:**

An application starts reporting I/O issues after a Block Volume is attached. What would you check?

**Answer:**

I would check the **OS device, filesystem, mount configuration, volume attachment, and application-level errors** to identify where the I/O 
problem is occurring.

### Q18. Scenario: Vault Key Is Disabled

**Question:**

What can happen if the Vault key used by a dependent resource is disabled?

**Answer:**

The dependent resource may not be able to perform operations that require the encryption key. I would check the **key state** and restore the key 
to the required state according to the organization's security procedure.

### Q19. What is your general troubleshooting approach for Block Volume issues?

**Answer:**

I troubleshoot the issue layer by layer. First, I verify the **Block Volume**, then the **attachment**, followed by the **OS-level device and 
filesystem**. If encryption is involved, I verify the **Vault key, key state, and IAM permissions**.

The general flow is:

```
Block Volume → Attachment → OS Device → Filesystem/Mount → Encryption Key → IAM → Application
```

This helps me isolate whether the problem is with the **volume, attachment, operating system, encryption configuration, or application**.

### Q20. What is your general troubleshooting approach for Block Volume encryption?

**Answer:**

I would verify the **Block Volume encryption configuration**, then check the **Vault, Master Encryption Key, key state, and IAM permissions**.

```
Block Volume → Encryption Configuration → Vault → Master Encryption Key → Key State → IAM Permissions
```

### Q21. Is Block Volume encrypted at rest?

**Answer:**

Yes. OCI Block Volume provides **encryption at rest**.

### Q22. Can we use our own encryption key for Block Volume?

**Answer:**

Yes. We can use a **Customer-Managed Key from OCI Vault** where supported.

### Q23. Where is the Customer-Managed Key maintained?

**Answer:**

The Customer-Managed Key is maintained through **OCI Vault**.

### Q24. What is the benefit of Customer-Managed Keys?

**Answer:**

They provide greater control over **encryption key management**, including key lifecycle and rotation.

### Q25. What are the main areas you check when troubleshooting a Block Volume issue?

**Answer:**

I troubleshoot a Block Volume issue **layer by layer**. First, I verify the **Block Volume** itself, including its configuration and state. Then I 
check whether the volume is correctly **attached** to the Compute Instance.

After that, I verify the **OS-level device and filesystem** to confirm that Linux can detect and use the volume. If encryption is involved, I 
check the **Encryption Key, Vault, and key state**. Finally, I verify the required **IAM permissions**.

The troubleshooting flow is:

```
Volume → Attachment → OS → Encryption Key → IAM
```

This approach helps me identify whether the issue is related to the **volume, attachment, operating system, encryption configuration, or access 
permissions**. 

### Q26. How would you explain Block Volume Encryption in a 3.5-year experience interview?

**Answer:**

OCI Block Volumes are encrypted at rest. We can use either **Oracle-Managed Keys or Customer-Managed Keys**. If customer-managed encryption is 
required, I use a **Master Encryption Key from OCI Vault**.

From an operational perspective, I would create the encrypted volume, attach it to the Compute Instance, verify it at the OS level using lsblk, 
and troubleshoot issues across the **volume, attachment, OS, encryption key, and IAM layers**.



## Quick Revision

**Block Volume →** Encrypted at Rest

**Oracle-Managed Key →** OCI manages the key

**Customer-Managed Key →** OCI Vault

**Master Encryption Key →** Protects the encryption process

**Compute →** Uses the Block Volume

**lsblk →** Verify the attached disk

**Main Troubleshooting Areas →** Volume, Attachment, OS, Encryption Key, IAM


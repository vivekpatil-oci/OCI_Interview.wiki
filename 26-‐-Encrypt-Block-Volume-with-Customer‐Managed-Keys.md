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

## Real-Time Scenario – Sensitive Block Volume Data

**Scenario**

An application stores sensitive data in a Block Volume and the security team requires the volume to use a **customer-managed encryption key.**

**Approach**

I open the **Block Volume**, go to the **Encryption Key** option, select the required **Vault and Master Encryption Key**, and assign it to the 
volume.

**Interview Answer**

"If a Block Volume contains sensitive data and customer-managed encryption is required, I assign the required **Vault Master Encryption Key** to 
the Block Volume."

## Troubleshooting

**Encryption Key Assignment Fails**

I check the selected **Vault, Master Encryption Key, key status**, and the permissions required to use the key.

**Master Encryption Key is Not Available**

I verify the selected **Vault**, key availability, and whether the key is in the required state.

**Key Assignment is Not Successful**

I verify the **Block Volume configuration, Vault key**, and required **IAM permissions.**

## Interview Cross Question

### Q: Why would you use a customer-managed key instead of an Oracle-managed key?

"Customer-managed keys provide greater control over encryption key management, which can be required for security, compliance, and organizational 
policies."

### Q: Where is the customer-managed encryption key stored?

"The encryption key is managed through OCI Vault."

### Q: What is the main difference between Oracle-managed and customer-managed encryption?

"Oracle-managed keys are managed by OCI, while customer-managed keys are controlled by the customer through OCI Vault."

## Quick Revision

**Block Volume →** Storage

**Customer-Managed Key →** OCI Vault

**Encryption Key →** Master Encryption Key

**Oracle-Managed →** OCI controls the key

**Customer-Managed →** Customer controls the key

**Main Benefit →** More contol over encryption and key management


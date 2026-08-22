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

## Real-Time Scenario – Boot Volume Requires Customer-Managed Encryption

**Scenario**

The security team requires the operating system data of a Compute Instance to use a **customer-managed encryption key.**

**Approach**

I open the **Boot Volume**, assign the required **Master Encryption Key**, and if I receive a policy error, I configure the required **Block 
Storage IAM policy**. After that, I assign the Vault key to the Boot Volume.

**Interview Answer**

"If a Boot Volume needs customer-managed encryption, I assign the required **Vault Master Encryption Key** to the Boot Volume. If the operation 
fails because of permissions, I configure the required **IAM policy for the Block Storage service** and then assign the key."

## Troubleshooting

**Key Assignment Fails**

I check the selected **Vault, Master Encryption Key**, and the **IAM policy** required for Block Storage to use the key.

**Policy Error While Assigning Key**

I verify whether the required **Block Storage service policy** exists in the appropriate compartment.

**Key is Assigned but Configuration is Not Successful**

I verify the **key status**, selected **Vault, Master Encryption Key**, and the required **service permissions.**

**Important Interview Point**

The important troubleshooting point here is the **IAM policy**. The **Block Storage service must have permission to use the customer-managed key** 
before the key can be assigned to the Boot Volume.






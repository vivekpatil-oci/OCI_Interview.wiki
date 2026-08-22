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

## Real-Time Scenario – Application Data Requires Encryption

**Scenario**

An application requires a separate Block Volume to store sensitive data.

**Approach**

I create the Block Volume with the required **encryption configuration**, attach it to the Compute Instance, and verify that the volume is 
available to the operating system.

**Interview Answer**

I create the Block Volume with the required **encryption configuration** and attach it to the Compute Instance. If customer-managed encryption is 
required, I use the appropriate **Vault Master Encryption Key.**

## Real-Time Scenario – Existing Block Volume Needs Customer-Managed Encryption

**Scenario**

An existing Block Volume is using the default encryption configuration, but the security team requires a **customer-managed key.**

**Approach**

I first verify whether the existing volume supports the required encryption-key change. If supported, I assign the required **customer-managed 
key**. If the operation is not supported for the existing volume, I follow the organization's migration approach, such as creating a new encrypted 
volume and migrating the data.

**Interview Answer**

I first verify whether the existing Block Volume supports changing its encryption key. If it is not supported, I create a new volume with the 
required **customer-managed encryption** and migrate the data according to the approved procedure.

## Troubleshooting

**Block Volume Cannot Be Created**

I check the selected **Compartment, Availability Domain, volume configuration, capacity availability**, and any error returned by OCI.

**Block Volume Cannot Be Attached**

I check the **instance state, availability domain**, attachment configuration, and whether the volume is already attached where applicable.

**Application Cannot Access the Attached Volume**

I check whether the volume appears at the OS level using **lsblk**, then verify the **mount point**, filesystem, permissions, and application 
configuration.

**Encryption Key Cannot Be Selected**

I check the **Vault, Master Encryption Key, key state**, and required **IAM permissions.**

**Application Has I/O Issues After Volume Attachment**

I check the **OS device**, filesystem, mount configuration, volume attachment, and application-level errors.

## Interview Cross Questions

### Q: Is Block Volume encrypted at rest?

Yes. OCI Block Volume provides encryption at rest.

### Q: Can we use our own encryption key?

Yes. We can use a customer-managed key from OCI Vault where supported.

### Q: Does the application need to perform the encryption?

No. OCI handles the storage-level encryption.

### Q: What happens if the Vault key is disabled?

The dependent resource may not be able to perform operations that require the encryption key. I would check the key state and restore the key to 
the required state according to the organization's security procedure.

### Q: What is the benefit of customer-managed keys?

It provides greater control over encryption key management, including key lifecycle and rotation.

## Quick Revision

**Block Volume →** Encrypted at Rest

**Oracle-Managed Key →** OCI manages the key

**Customer-Managed Key →** OCI Vault

**Master Encryption Key →** Protects the encryption process

**Compute →** Uses the Block Volume

**lsblk →** Verify the attached disk

**Main Troubleshooting Areas →** Volume, Attachment, OS, Encryption Key, IAM


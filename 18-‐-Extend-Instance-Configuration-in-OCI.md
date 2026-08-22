# Extend Instance Configuration in OCI


## 1. Instance Configuration

An **Instance Configuration** is a reusable template that stores the configuration of a Compute Instance.

**It can contain:**

•	**Shape** — OCPU and memory 

•	**Image / OS** 

•	**Networking**

•	**SSH keys**

•	**Boot volume settings**

•	**Metadata / user-data**

•	**Block volume configuration**

It is mainly used when creating **identical Compute Instances or Instance Pools.**

**Important Interview Point**

Instance Configuration is a template. Updating the configuration does not automatically modify existing running instances. The changes are used 
for instances created from that configuration. 



## 2. What Can Be Changed?

Depending on the configuration and supported options, **I can modify:**

```
•	Shape

•	OCPU 

•	Memory 

•	Boot Volume Size 

•	Image / OS 

•	Metadata / User-data 

•	Network Settings 

•	Attached Block Volumes 
```

**For example:**

```
VM.Standard.E5.Flex
        ↓
Increase OCPU

2 OCPU → 3 OCPU

or:

Boot Volume

50 GB → 100 GB
```

## 3. Important Checks Before Changing Configuration

**IAM Permissions**

**The user/group should have the required permissions for:**

•	Compute 


•	Boot Volumes 

•	Block Volumes 

•	Networking 

**The source specifically mentions permissions such as:**

* manage instance-family

* manage volume-family

Without the required permissions, options such as **Edit** or **Change Shape** may not be available. 

**Backup**

**Before making storage or compute changes, take the required backups:**

•	Boot Volume Backup 

•	Block Volume Backup 

•	Important application/configuration backup 

This provides a recovery option if the change causes an issue. 

**Current Resource Usage**

Before increasing resources, check the current utilization.

```
top

free -h

For disk:

df -h

For block devices:

lsblk
```
## 4. Check Shape Type

**Flex Shape**

Flex shapes allow CPU and memory to be adjusted according to the requirement.

**Examples from the source:**

```
•	VM.Standard.E4.Flex 

•	VM.Standard3.Flex 
```

**For these shapes, I can increase:**

```
•	OCPU 

•	Memory 
```

**Fixed Shape**

Fixed shapes do not provide the same independent CPU/memory customization.

In such cases, a **shape change** may be required. 

**Interview Answer**

For a Flex shape, I can adjust OCPU and memory based on the requirement. With fixed shapes, I generally need to select another supported shape rather than independently customizing CPU and memory.


## 5. Check Filesystem Before Storage Extension

If the change involves increasing storage, first identify the filesystem.

```
df -Th
```

**Common filesystems include:**

```
XFS

EXT4
```
The filesystem type is important because the commands used to extend the filesystem can differ. 

## 6. Check LVM Configuration

If the storage uses LVM, verify the current **LVM structure:**

```
pvs

vgs

lvs
```

**This helps identify the existing:**

```
Physical Volume
      ↓
Volume Group
      ↓
Logical Volume
```

## 7. Check OCI Service Limits

Before increasing OCPU, memory, or storage, verify that the tenancy has sufficient service limits.

Check:**Governance & Administration → Limits, Quotas and Usage**

**The source specifically mentions:**

•	OCPU limits 

•	Memory limits 

•	Storage quota 

If the required limit is unavailable, the resize/change may fail.




## 8. Downtime Planning

Some changes may require the instance to be stopped.

**The source specifically identifies examples such as:**

•	Shape change 


•	CPU increase 

•	Memory increase 

**Before stopping the instance:**

•	Inform the application/team 

•	Plan a maintenance window 

•	Confirm backup availability 

## 9. Practical Configuration Steps

### Step 1: Open the Compute Instance

Go to:**OCI Console → Compute → Instances**

Select the required Compute Instance. 



### Step 2: Stop the Instance if Required

Select:**More Actions → Stop**

Do this only when the required configuration change needs the instance to be stopped.



### Step 3: Edit / Create Instance Configuration

From the instance actions, use the applicable option:

```
•	Actions → More Actions → Edit 

•	Create Instance Configuration from Existing 
```

The source recommends creating a configuration from the existing setup when you want to preserve the existing configuration as a template before 
making changes. 

### Step 4: Modify Required Settings

**Modify the required settings such as:**

```
•	Shape 

•	OCPU 

•	Memory 

•	Boot Volume Size 

•	Image 

•	Metadata / User-data 

•	Network 

•	Block Volumes 
```

**Example:**

```
VM.Standard.E5.Flex
OCPU: 2 → 3


Boot Volume:
50 GB → 100 GB
```
Then save the configuration. 

## 10. Working Flow

```
Existing Compute Configuration
          ↓
Check IAM Permissions
          ↓
Take Required Backup
          ↓
Check CPU / RAM / Disk Usage
          ↓
Check Shape Compatibility
          ↓
Check OCI Service Limits
          ↓
Plan Downtime if Required
          ↓
Edit / Create Instance Configuration
          ↓
Modify Required Settings
          ↓
Save Configuration
          ↓
Use Updated Configuration for New Instance / Instance Pool
```

**Important**

```
Instance Configuration
        ↓
Updated Template
        ↓
New Instance
        OR
Instance Pool
```

Existing running instances do not automatically inherit the updated configuration. 


## 11. Real-Time Troubleshooting

### Scenario 1: Edit / Change Shape Option Is Not Available

I first verify the **IAM permissions** assigned to the user or group.

I check whether the required Compute and Volume permissions are available.

If the required permissions are missing, the required configuration options may not be available. 



### Scenario 2: Shape Change Fails

**I verify:**

```
•	Current shape type 

•	Whether the target shape is supported 

•	Available OCPU/memory limits 

•	Tenancy service limits 

•	Instance state 
```

For Flex shapes, I verify the requested OCPU and memory values are within the supported configuration and available limits. 


### Scenario 3: Storage Extension Is Not Reflected in Linux

**I verify the storage at the OS level:**

```
lsblk
```

**Then check:**

```
df -h
```

**If LVM is being used:**

```
pvs

vgs

lvs
```

**I also identify the filesystem type:**

```
df -Th
```

The source specifically highlights filesystem type and LVM configuration as important checks after storage changes. 

### Scenario 4: Resize Fails Because of Resource Limits

I check: **Governance & Administration → Limits, Quotas and Usage**

**I verify the available:**

```
•	OCPU 

•	Memory 

•	Storage 
```

If the required capacity exceeds the available service limit, the limit needs to be addressed before retrying the change.

### Scenario 5: Instance Does Not Come Back Properly After Change

I first verify the instance state from the OCI Console.

**Then I verify access:**

```
•	SSH 

•	Application availability 

•	OS status 
```

If SSH is unavailable, **OCI Serial Console** can be useful for troubleshooting when network-based access is not working. The source specifically 
recommends having serial console access available before making changes. 


## 12. Real-Time Scenario

### Scenario

Application team requires more CPU and memory for an existing workload.

**Answer**

First, I check the current CPU and memory utilization and identify the current shape. If it is a Flex shape, I verify the required OCPU and memory 
increase. Before making the change, I check IAM permissions, service limits, backup requirements and downtime. If the change requires the instance to be stopped, I coordinate a maintenance window. I then update the required configuration and verify the instance and application after the change.


### Scenario

The boot volume size was increased, but Linux still shows the old usable filesystem size.

**Answer**

I first verify the block device using lsblk and check the filesystem using df -Th. Then I determine whether LVM is being used using pvs, vgs and 
lvs. Based on the partition, LVM and filesystem structure, I extend the required storage layers and finally verify the usable filesystem capacity.

## 13. Interview Questions

### Q1. What is an Instance Configuration?

It is a reusable template that stores Compute Instance configuration such as shape, image, networking, SSH keys and storage settings.

### Q2. Why do we use Instance Configuration?

It helps create consistent Compute Instances and can be used with Instance Pools.

### Q3. Does modifying Instance Configuration change an existing running instance?

No. Updating the configuration changes the template. Existing running instances do not automatically update.

### Q4. What can you configure in an Instance Configuration?

Shape, OCPU, memory, image, networking, SSH keys, boot volume, metadata and block volume settings.

### Q5. What is the difference between Flex and Fixed shapes?

Flex shapes allow OCPU and memory to be adjusted, while fixed shapes have predefined CPU and memory combinations.

### Q6. What do you check before increasing CPU or memory?

I check current utilization, shape compatibility, IAM permissions, available OCI service limits and whether downtime is required.

### Q7. What do you check before increasing storage?

I check the current disk layout, filesystem type, LVM configuration and take the required backup.



## 14. Cross Questions

### Q: If I increase OCPU, will the application automatically use the additional CPU?

The Compute resource becomes available, but application and OS-level behavior should be verified after the change.

### Q: Why do you check df -Th before storage extension?

To identify the filesystem type because the filesystem extension procedure depends on the filesystem.

### Q: Why do you check pvs, vgs and lvs?

To determine whether LVM is being used and understand the relationship between the physical volume, volume group and logical volume.

### Q: Why do you take a backup before resizing?

To reduce the risk of data loss and provide a recovery option if the change causes an issue.

### Q: What if the required OCPU is not available?

I check the tenancy's OCPU service limits and available capacity. If the required limit is not available, I address the limit before proceeding.



## 15. Quick Revision

**Instance Configuration**

```
Template
  ↓
Shape

Image

Network

SSH

Storage

Metadata
```

**Before Change**

```
IAM
 ↓
Backup
 ↓
Usage
 ↓
Shape
 ↓
Filesystem / LVM
 ↓
Service Limits
 ↓
Downtime
```

**Flex Shape**

```
OCPU ↑

Memory ↑
```

**Storage**

```
OCI Volume
    ↓
Block Device
    ↓
Partition
    ↓
LVM
    ↓
Filesystem
    ↓
Usable Storage
```

**Most Important Interview Point**

Instance Configuration is a reusable template. Changes made to the configuration are used for new instances or instance pools; existing running 
instances do not automatically get updated. 

**One-Line Revision**

Before updating an instance configuration, I verify permissions, backups, current resource usage, shape compatibility, filesystem/LVM, service limits and downtime requirements, then modify the required compute, storage or network settings and verify the result.


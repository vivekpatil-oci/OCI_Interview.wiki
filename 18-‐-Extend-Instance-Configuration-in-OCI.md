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


## 11.Interview Questions & scenario 

### Q1. What is an Instance Configuration?

**Answer:**

It is a reusable template that stores Compute Instance configuration such as shape, image, networking, SSH keys, and storage settings.

### Q2. Why do we use Instance Configuration?

**Answer:**

It helps create consistent Compute Instances and can be used with Instance Pools.

### Q3. Does modifying Instance Configuration change an existing running instance?

**Answer:**

No. Updating the configuration changes the template. Existing running instances do not automatically update.

### Q4. What can you configure in an Instance Configuration?

**Answer:**

We can configure the **shape, OCPU, memory, image, networking, SSH keys, boot volume, metadata, and block volume settings**.

### Q5. What is the difference between Flex and Fixed shapes?

**Answer:**

Flex shapes allow OCPU and memory to be adjusted, while Fixed shapes have predefined CPU and memory combinations.



### Q6. What do you check before increasing CPU or memory?

**Answer:**

I check the **current resource utilization, shape compatibility, IAM permissions, available OCI service limits, and whether downtime is 
required**.

### Q7. What do you check before increasing storage?

**Answer:**

I check the **current disk layout, filesystem type, LVM configuration, and required backups** before making the storage change.

### Q8. What is a Flex Shape?

**Answer:**

A Flex Shape allows CPU and memory resources to be adjusted according to the workload requirement. For example, OCPU can be increased from 2 to 3 
without necessarily selecting a completely different fixed shape.

### Q9. What would you check before changing an Instance Configuration?

**Answer:**

I would verify **IAM permissions, required backups, current CPU/RAM/disk utilization, shape compatibility, filesystem/LVM configuration if storage 
is involved, OCI service limits, and downtime requirements**.

### Q10. Why do you check current resource utilization before increasing resources?

**Answer:**

I check the current CPU, memory, and disk utilization to understand the actual resource requirement before making a capacity change.

### Q11. Why do you check OCI service limits before increasing resources?

**Answer:**

Because the tenancy must have sufficient limits for the requested OCPU, memory, or storage. If the required limit is unavailable, the resize or 
configuration change may fail.

### Q12. Why can a configuration change require downtime?

**Answer:**

Some changes, such as certain shape, CPU, or memory changes, may require the instance to be stopped. Therefore, I plan the change during an 
appropriate maintenance window.



### Q13. How would you approach increasing CPU and memory for a production Compute Instance?

**Answer:**

I first check the current CPU and memory utilization and identify the current shape. If it is a Flex Shape, I verify the required OCPU and memory 
increase.

Before making the change, I check **IAM permissions, service limits, backup requirements, and downtime requirements**. If stopping the instance is 
required, I coordinate a maintenance window. After the change, I verify the instance and application.

### Q14. What would you check if the Change Shape option is not available?

**Answer:**

I would first verify the **IAM permissions** assigned to the user or group. I would check whether the required Compute and Volume permissions are 
available because missing permissions can prevent configuration options such as Edit or Change Shape from being available.

### Q15. What would you check if a Shape Change fails?

**Answer:**

I would check the **current shape type, target shape compatibility, available OCPU and memory limits, tenancy service limits, and instance 
state**. For Flex shapes, I would also verify that the requested OCPU and memory values are supported and available.

### Q16. What would you check if a storage extension is not reflected in Linux?

**Answer:**

I would first check the block device using lsblk and the filesystem using df -h.

If LVM is being used, I would check:

```
pvs

vgs

lvs
```

I would also identify the filesystem type using:

```
df -Th
```

This helps me determine whether the issue is at the disk, LVM, or filesystem layer.

### Q17. How would you troubleshoot a resource change that fails because of limits?

**Answer:**

I would check **Governance & Administration → Limits, Quotas and Usage** and verify the available OCPU, memory, and storage limits. If the 
requested capacity exceeds the available service limit, I would address the limit before retrying the change.

### Q18. Why is backup important before changing Compute or storage configuration?

**Answer:**

Before making storage or compute changes, I take the required Boot Volume, Block Volume, and important application/configuration backups. This 
provides a recovery option if the change causes an issue.



### Q19. Scenario: Edit / Change Shape Option Is Not Available

**Question:**

The application team asks you to increase the Compute Instance resources, but the **Change Shape** option is not available. What would you check?

**Answer:**

I would first verify the **IAM permissions** assigned to the user or group. I would check whether the required Compute and Volume permissions are 
available. If the permissions are missing, I would address the access issue before proceeding with the configuration change.

### Q20. Scenario: Shape Change Fails

**Question:**

You attempt to change the Compute Instance shape, but the operation fails. How would you troubleshoot it?

**Answer:**

I would verify the **current shape type, target shape compatibility, available OCPU and memory limits, tenancy service limits, and instance 
state**.

If it is a Flex Shape, I would also verify that the requested OCPU and memory values are within the supported configuration and available limits.

### Q21. Scenario: Storage Extension Is Not Reflected in Linux

**Question:**

The boot volume size was increased, but Linux still shows the old usable filesystem size. How would you troubleshoot it?

**Answer:**

I first verify the block device using lsblk and check the filesystem using df -Th. Then I determine whether LVM is being used using pvs, vgs, and 
lvs.

Based on the partition, LVM, and filesystem structure, I extend the required storage layers and finally verify the usable filesystem capacity.

### Q22. Scenario: Instance Does Not Come Back Properly After Change

**Question:**

After a Compute configuration change, the instance does not come back properly. What would you check?

**Answer:**

I first verify the instance state from the OCI Console. Then I verify **SSH connectivity, application availability, and OS status**.

If SSH is unavailable, I can use OCI Serial Console for troubleshooting when network-based access is not working.

### Q23. Scenario: Production CPU and Memory Increase

**Question:**

The application team requires more CPU and memory for an existing production workload. How would you handle the change?

**Answer:**

I first check current CPU and memory utilization and identify the current shape. If it is a Flex Shape, I verify the required OCPU and memory 
increase.

Before making the change, I verify **IAM permissions, service limits, backups, and downtime requirements**. If the instance needs to be stopped, I 
coordinate a maintenance window. After the change, I verify the instance and application.



### Q24. If I increase OCPU, will the application automatically use the additional CPU?

**Answer:**

The Compute resource becomes available, but application and OS-level behavior should be verified after the change.

### Q25. Why do you check df -Th before storage extension?

**Answer:**

To identify the filesystem type because the filesystem extension procedure depends on the filesystem.

### Q26. Why do you check pvs, vgs, and lvs?

**Answer:**

To determine whether LVM is being used and understand the relationship between the **Physical Volume, Volume Group, and Logical Volume**.

### Q27. Why do you take a backup before resizing?

**Answer:**

To reduce the risk of data loss and provide a recovery option if the change causes an issue.

### Q28. What if the required OCPU is not available?

**Answer:**

I check the tenancy's OCPU service limits and available capacity. If the required limit is not available, I address the limit before proceeding.

### Q29. Does changing an Instance Configuration automatically update an existing running instance?

**Answer:**

No. The Instance Configuration is a reusable template. Changes made to it are used for new instances or Instance Pools; existing running instances 
do not automatically inherit the updated configuration.

### Q30. What is your general pre-change checklist for an OCI Compute configuration change?

**Answer:**

Before making any Compute configuration change, I first verify that I have the required **IAM permissions** and take the necessary **backups**. 
Then I check the current **CPU, memory, and disk utilization** to understand the resource requirement.

If the change involves compute resources, I verify **shape compatibility** and available **OCI service limits**. If storage is involved, I check 
the **filesystem and LVM configuration**. Finally, I determine whether the change requires **downtime** and plan a maintenance window if needed.



After completing the change, I verify the **instance status and application availability**.

I verify:

```
IAM Permissions → Backup → Current Resource Usage → Shape Compatibility → Filesystem/LVM → Service Limits → Downtime

```

## 12. Quick Revision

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


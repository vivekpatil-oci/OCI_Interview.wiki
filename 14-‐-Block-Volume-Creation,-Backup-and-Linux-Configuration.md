# Block Volume Creation, Backup and Linux Configuration

## 1.What is OCI Block Volume?

OCI **Block Volume** is a persistent block-level storage service that can be attached to a Compute Instance.

I use Block Volume when I need additional persistent storage for applications, databases, logs, or other data.

The volume is independent of the Compute Instance, so it can be detached and attached to another compatible instance when required.


## 2. Important Block Volume Concepts

**Block Volume**

The actual persistent storage volume created in OCI.

**Volume Attachment**

The connection between the Block Volume and a Compute Instance.

**iSCSI**

A protocol used to connect the Linux server to the Block Volume over the network.

**Paravirtualized**

An alternative attachment type that allows the instance to access the Block Volume without the same iSCSI connection process.

**Backup**

A point-in-time copy of the Block Volume that can be used for recovery.



## 3. Availability Domain

When attaching a Block Volume to a Compute Instance, the **Availability Domain** is important.

I generally create the Block Volume in the **same Availability Domain as the target Compute Instance** so that it can be attached to the instance.



## 4. Block Volume Backup

I can protect Block Volume data using either **policy-based backups** or **manual backups.**

**Policy-Based Backup**

A backup policy automatically creates backups according to a defined schedule.

**Common policies include:**

```
•	Bronze – Monthly full backups
•	Silver – Weekly incremental backups with monthly full backup
•	Gold – Daily incremental backups with weekly/monthly full backups
```

I can also use a **User Defined Policy** when the business requirement needs a custom backup schedule or retention.

**Manual Backup**

A manual backup is useful when I need a one-time backup.

**I can create:**

```
•	Full Backup
•	Incremental Backup
```

## 5. Full Backup vs Incremental Backup

**Full Backup**

A full backup contains the complete data required to restore the volume.

**Incremental Backup**

An incremental backup contains the changes since the previous backup.

**Easy way to remember**

```
Full → Complete backup
Incremental → Only changes
```

## 6. Block Volume Working Flow

```
OCI Console
     │
     ▼
Create Block Volume
     │
     ▼
Configure Backup Policy
     │
     ▼
Attach to Compute Instance
     │
     ▼
iSCSI Connection
     │
     ▼
Linux Disk
     │
     ▼
Partition
     │
     ▼
Physical Volume
     │
     ▼
Volume Group
     │
     ▼
Logical Volume
     │
     ▼
Filesystem
     │
     ▼
Mount Point
     │
     ▼
/etc/fstab
     │
     ▼
Persistent Mount
```

**Short Flow**

```
Block Volume → Attach → iSCSI → Disk → Partition → PV → VG → LV → Filesystem → Mount
```

## 7. Create Block Volume

1.	Log in to the OCI Console.

2.	Go to: **Menu → Storage → Block Storage → Block Volumes**

3.	Click **Create Block Volume.**

4.	Enter the required volume name.

5.	Select the required **Compartment.**

6.	Select the **Availability Domain.**

7.	Select the required volume size and performance.



8.	Configure the required **Backup Policy.**

9.	Click **Create Block Volume.**

**For example:**

```
Volume Name: Bastion_Block

Size: 50 GB
```

## 8. Configure Backup Policy

While creating the Block Volume, select the required backup policy.

**Bronze**

Used when monthly full backups are sufficient.

**Silver**


Used when weekly incremental backups and monthly full backups are required.


**Gold**

Used when more frequent protection is required, such as daily incremental backups.

**User Defined**

Used when the application has a specific backup schedule or retention requirement.



## 9. Create Manual Backup

When I need an immediate backup of a Block Volume:

1.	Open the **Block Volume Details** page.

2.	Select **Create Manual Backup.**

3.	Select **Full** or **Incremental.**

4.	Configure encryption if required.

5.	Click **Create.**

OCI-managed encryption keys can be used by default, or I can use a **Vault key** when the requirement is to control the encryption key.



## 10. Attach Block Volume to Compute Instance

I can attach the volume either from the Block Volume page or from the Compute Instance.

**From Block Volume**

1.	Open the Block Volume.

2.	Click **Attach to Instance.**

3.	Select the target **Compute Instance.**


4.	Select the attachment type.

5.	For iSCSI, configure the required access type.

6.	Click **Attach.**

**From Compute Instance**

1.	Open: **Compute → Instances**

2.	Select the required instance.

3.	Open **Attached Block Volumes.**

4.	Click **Attach Block Volume.**

5.	Select the required Block Volume.

6.	Select **iSCSI** or **Paravirtualized.**

7.	Click **Attach.**



## 11. What is iSCSI?

**iSCSI (Internet Small Computer Systems Interface)** is a protocol used to access block-level storage over an IP network.

When I attach an OCI Block Volume using iSCSI, OCI provides the required iSCSI commands to establish the connection from the Linux instance to the 
Block Volume.



## 12. Connect the iSCSI Volume

After attaching the Block Volume:

1.	Open the **Attached Block Volumes** section.

2.	Open the volume's menu.

3.	Select: **iSCSI Commands & Information**

4.	Copy the provided commands.

5.	SSH into the Compute Instance.

6.	Execute the iSCSI commands.

**Then verify:**

```
lsblk
```

**Should see the newly attached disk, for example:**

```
/dev/sdb
```


## 13. Verify the Disk


**First check the existing disks:**

```
lsblk
```

**After connecting the Block Volume through iSCSI, run:**

```
lsblk
```

again.

The newly attached disk should be visible.

**I can also check:**

```
df -h
```

At this stage, the new disk may not appear in ```df -h``` because it is not yet formatted and mounted.


## 14. Linux Storage Configuration

Once the disk is visible, I configure it for application use.
**The storage configuration flow is:**

```
Disk → Partition → PV → VG → LV → Filesystem → Mount
```

## 15. Create Partition

**First identify the disk:**

```
lsblk
```

**For example:**

```
/dev/sdb
```

**Create a partition:**

```
fdisk /dev/sdb
```

**Inside fdisk:**


1.	Enter n to create a new partition.

2.	Select p for primary partition.

3.	Enter the partition number.

4.	Press Enter for the default first sector.

5.	Press Enter for the default last sector.

6.	Enter w to write the changes.

**Verify:**

```
lsblk
```

**The partition should appear as:**

```
/dev/sdb1
```

## 16. Create Physical Volume

**Initialize the partition for LVM:**

```
pvcreate /dev/sdb1
```

**Verify:**

```
pvdisplay /dev/sdb1
```

A **Physical Volume (PV)** is the storage layer used by LVM.



## 17. Create Volume Group

**Create a Volume Group:**


```
vgcreate vg_u01 /dev/sdb1
```

**Verify:**

```
vgdisplay vg_u01
```

A **Volume Group (VG)** acts as a storage pool from which Logical Volumes can be created.


## 18. Create Logical Volume

**Create the Logical Volume:**

```
lvcreate -l 12799 -n lv_u01 vg_u01
```

**Here:**

```

•	lv_u01 → Logical Volume name

•	vg_u01 → Volume Group

•	12799 → Number of extents allocated

```

**Verify:**

```
lsblk
```

**You can also verify:**

```
ls -l /dev/mapper/vg_u01-lv_u01
```


## 19. What is LVM?

**LVM (Logical Volume Manager)** provides flexible Linux storage management.

**The structure is:**

```
Physical Volume
       │
       ▼
 Volume Group
       │
       ▼
Logical Volume
       │
       ▼
 File System
```

**Easy way to remember**

```

PV → Physical storage

VG → Storage pool

LV → Logical storage
```

## 20. Create Filesystem

**Create an ext4 filesystem:**

```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```

The filesystem allows the operating system to store and manage files on the Logical Volume.

## 21. Create Mount Point

**Create the required mount directory:**

```
mkdir /u01
```


## 22. Mount the Logical Volume

**Mount the filesystem:**

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

**Verify:**

```
df -h
```

The /u01 filesystem should now be visible.

## 23. Configure Persistent Mount

A normal mount command does not automatically persist after reboot.

**To make the mount persistent, edit:**

```
vi /etc/fstab
```

**Add:**

```
/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
```


Save the file.

## 24. Validate /etc/fstab

**Before rebooting, test the configuration:**

```
mount -a
```

**If there is no error, verify:**

```
df -h
```

This confirms that the ```/etc/fstab``` entry is working.

## 25. Reboot Validation

After configuring ```/etc/fstab```, reboot the server.

**After the server comes back:**

```
df -h
```

**Verify that:**

```
/u01
```

is automatically mounted.


## 26. Complete Storage Flow

```
OCI Block Volume
       │
       ▼
Attach to Instance
       │
       ▼
iSCSI Connection
       │
       ▼
/dev/sdb
       │
       ▼
/dev/sdb1
       │
       ▼
Physical Volume
       │
       ▼
Volume Group
       │
       ▼
Logical Volume
       │
       ▼
ext4 Filesystem
       │
       ▼
/u01
       │
       ▼
/etc/fstab
       │
       ▼
Persistent After Reboot
```

## 27. Interview Questions & Scenario 

### Q1. What is OCI Block Volume?

**Answer:**

OCI Block Volume is a persistent block-level storage service that can be attached to Compute Instances to provide additional storage for 
applications, databases, logs, and other data.

### Q2. What is the difference between Boot Volume and Block Volume?

**Answer:**

A **Boot** **Volume** contains the operating system and is used to boot the Compute Instance, while a **Block** **Volume** provides additional 
persistent storage for applications and data.

### Q3. What is Volume Attachment?

**Answer:**

Volume Attachment is the connection between an OCI Block Volume and a Compute Instance.

### Q4. What is iSCSI?

**Answer:**

iSCSI is a protocol used to access block-level storage over an IP network. In OCI, it can be used to connect a Block Volume to a Linux Compute 
Instance.

### Q5. What is Paravirtualized attachment?

**Answer:**

Paravirtualized is an alternative Block Volume attachment type that allows the Compute Instance to access the volume without the same iSCSI 
connection process.

### Q6. What is a Block Volume Backup?

**Answer:**

A Block Volume Backup is a point-in-time copy of a Block Volume that can be used for recovery.

### Q7. What is the difference between Full Backup and Incremental Backup?

**Answer:**

A **Full** **Backup** contains the complete data required to restore the volume, while an **Incremental** **Backup** contains changes since the 
previous backup.

### Q8. What is LVM?

**Answer:**

LVM, or Logical Volume Manager, provides flexible Linux storage management using **Physical** **Volumes****,** **Volume** **Groups****,** **and** 
**Logical** **Volumes**.

### Q9. What is a Physical Volume?

**Answer:**

A Physical Volume is a disk or partition initialized for use by LVM.

### Q10. What is a Volume Group?

**Answer:**

A Volume Group is a storage pool created from one or more Physical Volumes, from which Logical Volumes can be created.

### Q11. What is a Logical Volume?

**Answer:**

A Logical Volume is a logical storage volume created from a Volume Group.

### Q12. Why do we use /etc/fstab?

**Answer:**

/etc/fstab is used to configure filesystems that should be automatically mounted after a server reboot.


### Q13. Why is the Availability Domain important when attaching a Block Volume?

**Answer:**

The Block Volume needs to be created in the appropriate Availability Domain so that it can be attached to the target Compute Instance. In this 
lab, the volume is created in the same Availability Domain as the target instance.

### Q14. What happens after attaching an iSCSI Block Volume?

**Answer:**

OCI provides the required iSCSI connection commands. After executing them on the Linux instance, the Block Volume becomes visible as a block 
device, which can then be configured for application use.

### Q15. Why does a newly attached volume appear in lsblk but not in df -h?

**Answer:**

lsblk displays block devices, while df -h displays mounted filesystems. The volume must be partitioned or configured, formatted with a filesystem, 
and mounted before it appears as usable filesystem storage in df -h.

### Q16. What is the Linux storage configuration flow after attaching a Block Volume?

**Answer:**

After attaching a Block Volume to a Linux Compute Instance, the storage needs to be configured in multiple layers before it can be used by 
applications.

First, Linux detects the **Disk**. The disk can then be **partitioned** if required. For LVM-based configuration, the partition is initialized as 
a **Physical** **Volume** **(PV)**. One or more PVs are combined into a **Volume Group (VG)**, from which a **Logical Volume (LV)** is created.

A filesystem is then created on the Logical Volume, and the filesystem is **mounted to a Mount Point** so that applications can access the 
storage.



The storage is configured through the following layers:

```
Disk → Partition → PV → VG → LV → Filesystem → Mount Point.
```

### Q17. Why do you create a partition before creating a PV?

**Answer:**

In this configuration, the partition such as /dev/sdb1 is initialized as the LVM Physical Volume.

### Q18. Can you create an LVM Physical Volume directly on a disk?

**Answer:**

Yes. LVM can be configured on a whole disk or on a partition, depending on the storage design.

### Q19. Why do you use LVM?

**Answer:**

I use LVM because it provides flexible Linux storage management through the **PV **→ **VG **→ **LV ** structure.

### Q20. Why do you create a filesystem on the Logical Volume?

**Answer:**

The filesystem provides the structure required by the operating system to store and manage files on the Logical Volume.

### Q21. Why is /etc/fstab required after mounting the filesystem?

**Answer:**

A normal mount command does not automatically persist after reboot. /etc/fstab allows the filesystem to be configured for automatic mounting after 
the server restarts.

### Q22. Why do you use mount -a?

**Answer:**

I use mount -a to test the filesystem entries configured in /etc/fstab before rebooting the server.

### Q23. Why is _netdev used in an /etc/fstab entry?

**Answer:**

_netdev indicates that the filesystem depends on network availability, which is relevant for network-attached storage such as iSCSI.



### Q24. A Block Volume is attached in OCI, but Linux cannot see it. How would you troubleshoot it?

**Answer:**

I would first verify the Block Volume attachment status in OCI. Then I would verify the iSCSI connection commands and establish the connection on 
the Linux instance. After that, I would run lsblk to check whether the operating system detects the new block device.

### Q25. A Block Volume is visible in lsblk, but the application cannot use the storage. What would you check?

**Answer:**

I would check whether the disk has been partitioned, configured with LVM if required, formatted with a filesystem, and mounted. I would use lsblk 
and df -h to verify the storage configuration.

### Q26. /dev/sdb is visible, but /dev/sdb1 is not available. What would you check?

**Answer:**

I would verify whether the partition was created correctly. I would check the disk using lsblk and inspect it with fdisk /dev/sdb if required.

### Q27. An LVM Logical Volume is not available. How would you troubleshoot it?

**Answer:**

I would check the complete LVM hierarchy:

```
PV → VG → LV
```

I would use pvdisplay, vgdisplay, and lvdisplay to identify whether the issue is at the Physical Volume, Volume Group, or Logical Volume layer.

### Q28. The mount command fails. What would you check?

**Answer:**

I would verify the Logical Volume path, filesystem type, mount point, and whether the filesystem exists. I would also check the disk and 
filesystem information using appropriate Linux commands.

### Q29. The filesystem was mounted successfully, but it disappears after reboot. What would you check?

**Answer:**

I would check /etc/fstab to verify that the correct filesystem entry exists. Then I would run mount -a and correct any errors before rebooting 
again.

### Q30. How would you validate an /etc/fstab change before rebooting a production server?

**Answer:**

I would run mount -a and verify that it completes without errors. Then I would use df -h to confirm that the filesystem is mounted correctly.


### Q31. Why should you validate /etc/fstab before rebooting?

**Answer:**

Because an incorrect filesystem entry can cause mounting problems during boot. I would use mount -a to identify configuration errors before 
rebooting the server.

### Q32. How would you troubleshoot a storage issue layer by layer?

**Answer:**

I would troubleshoot the storage configuration from the OCI layer to the Linux filesystem layer. First, I would verify the **OCI Block Volume 
attachment and iSCSI connectivity**. Then I would check whether the disk is visible in Linux and verify the **partition and LVM configuration**.

After that, I would verify the **filesystem and mount point**. Finally, if the storage should persist after reboot, I would check the 
**/etc/fstab** configuration.



I would follow the storage path:

```
OCI Attachment → iSCSI → Disk → Partition → LVM → Filesystem → Mount → /etc/fstab
```

This helps me identify the exact layer where the storage configuration is failing.



### Q33. What backup options are available for OCI Block Volume?

**Answer:**

I can use **policy-based backups** for scheduled protection or **manual backups** for one-time backup requirements.

### Q34. When would you use a Manual Backup?

**Answer:**

I would use a Manual Backup when I need a one-time backup of the Block Volume, for example before a significant change or maintenance activity.

### Q35. What are Bronze, Silver, and Gold backup policies?

**Answer:**

They are predefined backup policy options with different backup frequencies:

•	**Bronze:** Monthly full backups

•	**Silver:** Weekly incremental backups with monthly full backup

•	**Gold:** Daily incremental backups with weekly/monthly full backups

A **User Defined** policy can be used when a custom schedule or retention requirement is needed.

### Q36. When would you use a User Defined Backup Policy?

**Answer:**

I would use it when the application has a specific backup frequency or retention requirement that does not match the predefined policies.

### Q37. How would you choose between Full and Incremental Backup?

**Answer:**

I would select the backup type based on the recovery and backup requirement. A **Full Backup** provides the complete backup data, while an 
**Incremental Backup** captures changes since the previous backup.



### Q38. Scenario: Block Volume Attached but Storage Not Available

**Question:**

You attached a 50 GB Block Volume to a Linux production server, but the application team says the storage is not available. How would you 
troubleshoot it?

**Answer:**

I would first verify the Block Volume attachment status in OCI. Then I would run lsblk on the server to check whether the disk is visible.

If the disk is visible, I would check the **partition, LVM configuration, filesystem, and mount point**. I would use df -h to confirm that the 
filesystem is mounted.

Finally, if the storage should remain available after reboot, I would verify /etc/fstab.

### Q39. Scenario: Volume Attached but Not Visible

**Question:**

The Block Volume shows as attached in OCI, but /dev/sdb is not visible on Linux. What would you do?

**Answer:**

I would verify the OCI attachment status first. Then I would check the iSCSI attachment information and execute the required iSCSI commands on the 
Linux server. After establishing the connection, I would run lsblk again to verify whether the operating system detects the disk.

### Q40. Scenario: Disk Visible but df -h Does Not Show It

**Question:**

lsblk shows /dev/sdb, but df -h does not show the new storage. What is your approach?

**Answer:**

I would understand that the operating system detects the block device, but it is not yet available as a mounted filesystem. I would check whether 
it has been **partitioned, formatted, and mounted**.

### Q41. Scenario: Volume Disappears After Reboot

**Question:**

The Volume filesystem was working before reboot, but after reboot it is no longer mounted. What would you check?

**Answer:**

I would check /etc/fstab for the correct filesystem entry. I would then run mount -a to validate the configuration and identify any errors. If required, I would correct the entry and verify the mount again.

### Q42. Scenario: LVM Issue

**Question:**

The disk is visible, but the application Logical Volume is not available. How would you troubleshoot it?

**Answer:**

I would troubleshoot the LVM configuration layer by layer. First, I would verify that the **Physical Volume (PV)** is available and correctly 
recognized. Then, I would check the **Volume Group (VG)** to confirm that it is available and has the expected storage. Finally, I would verify 
that the required **Logical Volume (LV)** exists and is available.

I would use pvdis

I would check the LVM hierarchy:

```
PV → VG → LV
```

I would use pvdisplay, vgdisplay, and lvdisplay to identify where the problem exists.

### Q43. Scenario: Production Change Requires Backup

**Question:**

You are going to perform a significant storage change on a production Block Volume. What would you do before the change?

**Answer:**

I would verify the existing backup configuration and, if a one-time recovery point is required before the change, create a Manual Backup of the 
Block Volume. The backup type would depend on the recovery requirement.

### Q44. Scenario: Mount Command Failed

**Question:**

You created the Logical Volume and filesystem, but the mount command fails. How would you troubleshoot?

**Answer:**

I would verify the Logical Volume path, filesystem type, mount point, and whether the filesystem was successfully created. I would use lsblk and 
other appropriate filesystem checks to identify the issue.



### Q45. Why can a Block Volume be detached from one Compute Instance and attached to another?

**Answer:**

Block Volume is persistent storage independent of the Compute Instance, so it can be detached and attached to another compatible instance when 
required.

### Q46. If the Block Volume is attached in OCI, does that mean the application can immediately use it?

**Answer:**

No. For an iSCSI attachment, the Linux server must establish the iSCSI connection, detect the disk, and then the storage must be configured with 
the required partitioning, filesystem/LVM, and mount point.

### Q47. What is the difference between lsblk and df -h?

**Answer:**

lsblk shows block devices and their storage hierarchy, while df -h shows mounted filesystems and their disk usage.

### Q48. What is the difference between PV, VG, and LV?

**Answer:**

**PV** is the LVM physical storage layer, **VG** is the storage pool created from PVs, and **LV** is the logical storage created from the VG.

### Q49. Why would you use LVM instead of directly formatting the disk?

**Answer:**

I would use LVM when flexible Linux storage management is required because it provides the PV, VG, and LV abstraction for managing storage.

### Q50. What is your complete troubleshooting approach for an OCI Block Volume issue?

**Answer:**

I follow the storage path from **OCI attachment → iSCSI connection → disk visibility → partition → LVM → filesystem → mount → /etc/fstab**. This 
helps me isolate the exact layer causing the issue before making changes.



## 28. Quick Revision

**OCI Storage Flow**

```
Block Volume → Attach → iSCSI → Linux Disk
```

**Linux Storage Flow**

```
Disk → Partition → PV → VG → LV → Filesystem → Mount Point
```


**Important Commands**

```
lsblk

fdisk /dev/sdb

pvcreate /dev/sdb1

vgcreate vg_u01 /dev/sdb1

lvcreate -l 12799 -n lv_u01 vg_u01


mkfs.ext4 /dev/mapper/vg_u01-lv_u01

mkdir /u01

mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01

df -h

mount -a

```


**Backup**


**Bronze →** Monthly Full

**Silver →** Weekly Incremental + Monthly Full

**Gold →** Daily Incremental + Weekly/Monthly Full


## 29. 30-Second Interview Answer

"I create an OCI **Block Volume** with the required size and **backup policy**, and attach it to the Compute Instance using **iSCSI**. On Linux, I 
verify the disk using **lsblk**, create the partition, and configure **LVM using PV, VG, and LV**. I then create the **filesystem**, mount it to 
the required mount point such as /u01, and configure **/etc/fstab** for persistent mounting after reboot. For troubleshooting, I check the complete flow from **OCI attachment → iSCSI connection → disk visibility → partition → LVM → filesystem → mount → fstab.**"


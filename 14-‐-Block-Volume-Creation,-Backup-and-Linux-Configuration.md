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

OCI Block Volume is a persistent block-level storage service used to provide additional storage to Compute Instances.

I can use it for application data, database files, logs, and other persistent data. The volume remains independent of the Compute Instance, so I 
can detach it from one instance and attach it to another compatible instance when required.

________________________________________

### Q2.  What is the difference between Boot Volume and Block Volume?

**Answer:**

A **Boot Volume** contains the operating system and is used to boot the Compute Instance.

A **Block Volume** is additional persistent storage that I can attach to a Compute Instance for application and data requirements.

________________________________________

### Q3. What is Volume Attachment?

**Answer:**

Volume Attachment is the OCI resource that connects a Block Volume to a Compute Instance.

OCI supports different attachment types, mainly **iSCSI** and **Paravirtualized**.

________________________________________

### Q4. What is iSCSI?

**Answer:**

iSCSI is a storage protocol that allows block-level storage to be accessed over an IP network.

In OCI, when I attach a Block Volume using iSCSI, I need to establish the iSCSI connection from the Compute Instance before the volume can be 
used.

________________________________________

### Q5. What is Paravirtualized Attachment?

**Answer:**

Paravirtualized is a Block Volume attachment type where the volume is presented to the VM through virtualization rather than requiring the normal 
manual iSCSI login process.

After attaching the volume, it is connected automatically. This makes the configuration simpler compared with iSCSI.

________________________________________

### Q6. What is a Block Volume Backup?

**Answer:**

A Block Volume Backup is a point-in-time backup of a Block Volume that can be used to restore the data later.

Backups can be created manually or automatically using a backup policy.

________________________________________

### Q7. What is the difference between Full Backup and Incremental Backup?

**Answer:**

A **Full Backup** contains all the data required from the volume for that backup.

An **Incremental Backup** contains changes since the previous backup.

In OCI, I can create either Full or Incremental backups manually, and User-Defined Backup Policies can be configured with the required backup 
type.

________________________________________

### Q8. What is LVM?

Answer:

LVM stands for **Logical Volume Manager**.

It provides flexible Linux storage management using:

**PV → VG → LV**

It allows me to manage storage more flexibly than directly formatting a disk.

________________________________________

### Q9. What is a Physical Volume?

Answer:

A **Physical Volume (PV)** is a disk, partition, or other block device initialized for use by LVM.

Example:

/dev/sdb1

can be initialized as an LVM Physical Volume.

________________________________________

### Q10. What is a Volume Group?

**Answer:**

A **Volume Group (VG)** is a storage pool created from one or more Physical Volumes.

Logical Volumes are created from the available space in the Volume Group.

________________________________________

### Q11. What is a Logical Volume?

**Answer:**

A **Logical Volume (LV)** is a logical storage device created from a Volume Group.

I can create a filesystem on the LV and mount it to a directory such as /u01 or /data.

________________________________________

### Q12. Why do we use /etc/fstab?

**Answer:**

/etc/fstab contains filesystem mount configuration that can be used to automatically mount filesystems during system boot.

For production systems, I normally use a stable identifier such as **UUID** or an OCI-supported consistent device path instead of depending only 
on /dev/sdb, because device names can change.

**Field-by-field explanation**




| Field | Example | Meaning |
|---|---|---|
| 1. Device / Filesystem | `UUID=abcd-1234` | Identifies the filesystem or device to be mounted |
| 2. Mount Point | `/u01` | Directory where the filesystem will be mounted |
| 3. Filesystem Type | `xfs` | Specifies the filesystem type, such as `xfs` or `ext4` |
| 4. Mount Options | `defaults,_netdev` | Defines how the filesystem should be mounted |
| 5. Dump | `0` | Controls whether the filesystem is considered by the legacy `dump` backup utility |
| 6. fsck Order | `2` | Defines the filesystem check order during system boot |

_________________________________

### Q13. Why is Availability Domain important when attaching a Block Volume?



**Answer:**



A Block Volume can be attached only to a Compute Instance in the **same Availability Domain**.

Therefore, when creating a volume for an existing instance, I make sure that the Block Volume and Compute Instance are in the same AD.

If I need the data in another AD, I can use mechanisms such as **backup restore or Block Volume replication**, depending on the requirement.

________________________________________

### Q14. What happens after attaching an iSCSI Block Volume?

**Answer:**

First, OCI creates the volume attachment.

For an iSCSI attachment, OCI provides the required iSCSI connection information and commands.

I establish the iSCSI connection from the Linux server. After successful login, the operating system detects the volume as a block device.

Then I configure the disk according to the application requirement.

OCI can also use the Oracle Cloud Agent to automatically connect iSCSI volumes when that option is enabled.
________________________________________

### Q15. Why does a newly attached volume appear in lsblk but not in df -h?

**Answer:**

lsblk shows block devices, while df -h shows mounted filesystems.

So if the volume appears in lsblk but not in df -h, the OS can see the disk, but the filesystem may not yet be created or mounted.

I would check:

**Disk → Partition/LVM → Filesystem → Mount Point**

________________________________________

### Q16. What is the Linux storage configuration flow after attaching a Block Volume?

**Answer:**

My typical Linux storage flow is:

**Disk → Partition (if required) → PV → VG → LV → Filesystem → Mount Point**

Partitioning is optional. For example, LVM can also be configured directly on a whole disk.

Once the filesystem is created, I mount it to the required mount point and configure /etc/fstab if persistent mounting is required.

________________________________________

### Q17. Why do you create a partition before creating a PV?

**Answer:**

Creating a partition before the PV is a **storage design choice**, not a mandatory LVM requirement.

I can configure LVM either on a partition, such as /dev/sdb1, or directly on the whole disk, such as /dev/sdb.

In production, I follow the organization's storage standard.

________________________________________

### Q18. Can you create an LVM Physical Volume directly on a disk?

**Answer:**

Yes.

LVM can be configured directly on a whole disk or on a partition.

For example:

pvcreate /dev/sdb

or:

pvcreate /dev/sdb1

depending on the storage design.

________________________________________

### Q19. Why do you use LVM?

**Answer:**

I use LVM when flexible storage management is required.

It provides the **PV → VG → LV** abstraction and makes it easier to allocate and manage storage.

For example, if more space is required, I can extend the Logical Volume and then grow the filesystem, depending on the filesystem type.

________________________________________

### Q20. Why do you create a filesystem on the Logical Volume?

**Answer:**

A filesystem provides the structure required by Linux to store and manage files.

For example, after creating an LV, I can create an ext4 or xfs filesystem on it and then mount it to a directory.

________________________________________

### Q21. Why is /etc/fstab required after mounting the filesystem?

**Answer:**

A manual mount command does not automatically make the mount persistent after reboot.

So, if the filesystem must automatically mount after a server restart, I configure the appropriate entry in /etc/fstab.

________________________________________

### Q22. Why do you use mount -a?

**Answer:**

I use:

mount -a

to test the filesystem entries configured in /etc/fstab without rebooting the server.

In production, I validate the output before rebooting because an incorrect fstab entry can create boot-time mounting problems.

________________________________________

### Q23. Why is _netdev used in an /etc/fstab entry?

**Answer:**

_netdev tells Linux that the filesystem depends on network availability.

This is particularly relevant for network-based storage such as iSCSI.

For OCI iSCSI volumes, I use the appropriate OCI-recommended fstab configuration and stable device identification. Oracle also documents _netdev 
for network-attached volumes.

________________________________________

### Q24. A Block Volume is attached in OCI, but Linux cannot see it. How would you troubleshoot it?

**Answer:**

I would troubleshoot from the OCI layer to the OS layer.

1.	Verify the Block Volume is in Available/attached state.

2.	Verify the volume attachment type.

3.	If it is iSCSI, verify the iSCSI connection information.

4.	Check the iSCSI session using iscsiadm.

5.	Check whether the OS detects the device using lsblk.

6.	Check system logs using journalctl or dmesg if required.

7.	If Oracle Cloud Agent automatic iSCSI connection is enabled, verify the relevant plugin status.

This helps me identify whether the problem is with the OCI attachment, iSCSI connection, or Linux device detection.

________________________________________

### Q25. A Block Volume is visible in lsblk, but the application cannot use the storage. What would you check?

**Answer:**

If lsblk shows the disk, I know the OS can see the block device.

I would then check:

**Partition → LVM → Filesystem → Mount Point → Permissions**

I would use commands such as:

lsblk

blkid

pvs

vgs

lvs

df -h

and verify that the application is using the correct mount point.

________________________________________

### Q26. /dev/sdb is visible, but /dev/sdb1 is not available. What would you check?

**Answer:**

I would first verify whether the partition actually exists.

I would check:

lsblk

and, if required:

fdisk -l /dev/sdb

If the partition does not exist, I would create it according to the approved storage procedure.

I would not assume that partitioning is required for every LVM configuration.





________________________________________

### Q27. An LVM Logical Volume is not available. How would you troubleshoot it?

**Answer:**

I would check the LVM hierarchy layer by layer:

**PV → VG → LV**

I would use:

pvs

vgs

lvs

or:

pvdisplay

vgdisplay

lvdisplay

I would identify exactly which layer is unavailable before making any change.

________________________________________

### Q28. The mount command fails. What would you check?

**Answer:**

I would check:

1.	Whether the LV/device exists.

2.	Whether the filesystem exists.

3.	Filesystem type using blkid.

4.	Whether the mount point exists.

5.	Whether the filesystem is already mounted.

6.	Relevant system logs.

For example:

lsblk

blkid

df -h

mount

journalctl

I would also check the exact error returned by the mount command.

________________________________________

### Q29. The filesystem was mounted successfully, but it disappears after reboot. What would you check?

**Answer:**

I would check /etc/fstab.

I would verify that the correct **UUID or stable device path**, filesystem type, mount point, and mount options are configured.

Then I would test the configuration using:

mount -a

If there is an error, I would correct it before performing another reboot.

________________________________________

### Q30. How would you validate an /etc/fstab change before rebooting a production server?

**Answer:**

I would not immediately reboot the production server.

First, I would validate the entry using:

mount -a

Then I would verify:

df -h

and confirm that the expected filesystem is mounted correctly.

I would also review any error returned by mount -a.

________________________________________

### Q31. Why should you validate /etc/fstab before rebooting?

**Answer:**

An incorrect fstab entry can prevent the expected filesystem from mounting during boot and, depending on the configuration, can contribute to boot 
or recovery issues.

Therefore, I always validate the configuration with mount -a before rebooting a production server.
________________________________________
### Q32. How would you troubleshoot a storage issue layer by layer?

**Answer:**

I follow the storage path from OCI to the application:

**OCI Volume → Volume Attachment → iSCSI/Paravirtualized Connection → Linux Disk → Partition/LVM → Filesystem → Mount Point → Application**

If persistence is required, I also verify:

**Mount Point → /etc/fstab**

This approach helps me isolate the exact layer where the issue is occurring.

________________________________________

### Q33. What backup options are available for OCI Block Volume?

**Answer:**

There are two main approaches:

1.	**Manual Backup** – for a one-time backup requirement.

2.	**Policy-Based Backup** – for scheduled and automated backups.

OCI supports both Full and Incremental backup types for manual backups, while User-Defined Backup Policies can be configured according to the 
required schedule and backup type.

________________________________________

### Q34. When would you use a Manual Backup?

**Answer:**

I would use a Manual Backup when I need a specific point-in-time recovery point.

For example, before a major production storage change, patching activity, or configuration change, I may create a manual backup after following 
the organization's change and backup procedure.

Before performing a significant production storage change, I follow the organization’s change-management process. I verify the existing backup and, if a specific recovery point is required, I take a manual Block Volume backup. I ensure the change has the required approvals and is performed during the approved maintenance window. After implementation, I validate the storage and application, and if the change fails, I follow the documented rollback plan. Finally, I update and close the change ticket with the implementation and validation details.
________________________________________

### Q35. What are Bronze, Silver, and Gold backup policies?

**Answer:**

Bronze, Silver, and Gold are **Oracle-defined backup policies**.

The current policies use **incremental backups**; they do **not** include scheduled Full Backups.

**Bronze**

•	Monthly incremental backup

•	Monthly backup retained for 12 months

•	Yearly incremental backup retained for 5 years

**Silver**

•	Weekly incremental backups retained for 4 weeks

•	Monthly incremental backups retained for 12 months

•	Yearly incremental backup retained for 5 years

**Gold**

•	Daily incremental backups retained for 7 days

•	Weekly incremental backups retained for 4 weeks

•	Monthly incremental backups retained for 12 months

•	Yearly incremental backup retained for 5 years

If the organization requires scheduled **Full Backups**, I would use a **User-Defined Backup Policy**.

________________________________________

### Q36. When would you use a User-Defined Backup Policy?

**Answer:**

I would use a User-Defined Backup Policy when the application's backup frequency, retention, backup type, or cross-region requirement does not 
match the Oracle-defined policies.

For example, if the requirement is:

**Full backup every Sunday + Incremental backup every 4 hours + specific retention**

I would configure a User-Defined Backup Policy.

User-defined policies support configurable frequency, retention, and optional cross-region copies.

________________________________________

### Q37. How would you choose between Full and Incremental Backup?

**Answer:**

I would choose based on the recovery, retention, compliance, and operational requirements.

A **Full Backup** contains all data for the volume.

An **Incremental Backup** captures changes since the previous backup.

If the requirement specifically needs scheduled Full Backups, I would use a User-Defined Backup Policy because Oracle-defined Bronze, Silver, and 
Gold policies currently use incremental backups.

________________________________________

## Real-Time Scenarios

### Q38. Scenario: Block Volume Attached but Storage Not Available

**Question:**

You attached a 50 GB Block Volume to a Linux production server, but the application team says the storage is not available. How would you 
troubleshoot it?

**Answer:**

I would troubleshoot it layer by layer.

First, I would verify the volume attachment in OCI.

Then I would check whether Linux can see the disk:

lsblk

If the disk is visible, I would verify the storage configuration:

**Partition/LVM → Filesystem → Mount Point**

I would use:

blkid

pvs

vgs

lvs

df -h

If the filesystem is mounted, I would also verify its permissions and whether the application is using the correct mount point.

Finally, if the mount should persist after reboot, I would verify /etc/fstab.

________________________________________

### Q39. Scenario: Volume Attached but Not Visible

**Question:**

The Block Volume shows as attached in OCI, but /dev/sdb is not visible on Linux. What would you do?

**Answer:**

I would first verify the attachment type in OCI.

If it is **iSCSI**, I would verify the iSCSI connection details and session.

I would check:

iscsiadm -m session

Then I would check:

lsblk

If required, I would review:

journalctl

and:

dmesg

I would also verify whether the Oracle Cloud Agent is configured to automatically connect the iSCSI volume.

________________________________________
### Q40. Scenario: Disk Visible but df -h Does Not Show It 

**Question:**

lsblk shows /dev/sdb, but df -h does not show the new storage. What is your approach?

**Answer:**

This means Linux can see the block device, but it is not currently being used as a mounted filesystem.

I would check whether the disk has:

**Partition → Filesystem/LVM → Mount Point**

For example, I would use:

lsblk

blkid

pvs

vgs

lvs

and:

df -h

If the filesystem exists but is not mounted, I would mount it to the required mount point after confirming the correct device.

________________________________________

### Q41. Scenario: Volume Disappears After Reboot

**Question:**

The Volume filesystem was working before reboot, but after reboot it is no longer mounted. What would you check?

**Answer:**

I would check /etc/fstab.

I would verify:

•	Correct UUID or stable device path

•	Correct mount point

•	Correct filesystem type

•	Correct mount options


•	_netdev where appropriate for network-attached storage

Then I would run:

mount -a

to identify any configuration issue.


________________________________________


### Q42. Scenario: LVM Issue

**Question:**

The disk is visible, but the application Logical Volume is not available. How would you troubleshoot it?

**Answer:**

I would troubleshoot the LVM hierarchy:

**PV → VG → LV**

First:

pvs

Then:

vgs

Then:

lvs

I would verify whether the PV is recognized, whether the VG is active and has sufficient free space, and whether the required LV exists.

If required, I would also use:

pvdisplay

vgdisplay

lvdisplay

This helps me identify exactly where the LVM problem exists.

________________________________________

### Q43. Scenario: Production Change Requires Backup

**Question:**
You are going to perform a significant storage change on a production Block Volume. What would you do before the change?

**Answer:**

First, I would review the approved change and backup requirement.

I would verify the existing backup policy and recent successful backup.

If a specific recovery point is required immediately before the change, I would create a **Manual Backup** of the Block Volume.

I would verify that the backup reaches the required lifecycle state before proceeding with the production change.

I would also ensure that the rollback plan is documented as part of the change process.

________________________________________

### Q44. Scenario: Mount Command Failed

**Question:**

You created the Logical Volume and filesystem, but the mount command fails. How would you troubleshoot?

**Answer:**

I would check the exact mount error first.

Then I would verify:

1.	LV exists.

2.	Filesystem exists.

3.	Filesystem type is correct.

4.	Mount point exists.

5.	Device is not already mounted.

6.	Filesystem is not corrupted.

7.	System logs do not show an underlying issue.

Useful commands include:

lsblk

blkid

lvs

df -h

mount

journalctl

I would correct the specific issue rather than making changes blindly.

________________________________________

### Q45. Why can a Block Volume be detached from one Compute Instance and attached to another?

**Answer:**

A Block Volume is persistent storage independent of the Compute Instance.

Therefore, after safely detaching it, I can attach it to another compatible Compute Instance.

However, the target instance must be in the **same Availability Domain**, and I must follow the correct detach procedure.

For an iSCSI volume, I would unmount and disconnect the iSCSI session before detaching to avoid data-loss risks.

________________________________________

### Q46. If the Block Volume is attached in OCI, does that mean the application can immediately use it?

**Answer:**

Not necessarily.

For an **iSCSI attachment**, the guest OS must establish the iSCSI connection before the volume is usable.

After that, the disk may still need filesystem/LVM configuration and mounting.

For a **Paravirtualized attachment**, the connection is automatic, but the filesystem still needs to be configured and mounted if the volume is 
intended for application use.

________________________________________

### Q47. What is the difference between lsblk and df -h?

**Answer:**

lsblk shows block devices and their storage hierarchy.

Example:

**Disk → Partition → LVM**

df -h shows mounted filesystems and their available/used space.

So:

**lsblk = Block device view**

**df -h = Mounted filesystem usage view**

________________________________________

### Q48. What is the difference between PV, VG, and LV?

**Answer:**

**PV – Physical Volume**

The physical storage device used by LVM.

**VG – Volume Group**

The storage pool created from one or more PVs.

**LV – Logical Volume**

The logical storage device created from the VG.

The relationship is:

**PV → VG → LV**

________________________________________

### Q49. Why would you use LVM instead of directly formatting the disk?

**Answer:**

I would use LVM when the application requires flexible storage management.

With LVM, I can manage storage through:

**PV → VG → LV**

For example, when additional capacity is required, I can extend the LV and then grow the filesystem, provided the filesystem supports online 
expansion.

For a simple storage requirement, directly creating a filesystem on the disk may also be appropriate.

________________________________________

### Q50. What is your complete troubleshooting approach for an OCI Block Volume issue?

**Answer:**

I follow a structured layer-by-layer approach.

**OCI Layer**

•	Verify Block Volume state.

•	Verify attachment.

•	Verify Availability Domain.

•	Verify attachment type.

**Connection Layer**

•	For iSCSI, verify iSCSI connectivity/session.

•	For Paravirtualized, verify that the device is presented to the OS.

**Linux Storage Layer**

•	Check lsblk.

•	Check partitioning if applicable.

•	Check PV/VG/LV using pvs, vgs, lvs.

•	Check filesystem using blkid.

**Mount Layer**

•	Verify mount point.

•	Check df -h.

•	Check /etc/fstab.

**Application Layer**

•	Verify permissions.

•	Verify the application is using the correct mount point.

•	Check application logs if storage is mounted but the application still cannot access it.



My overall troubleshooting flow is:



**OCI Volume → Attachment → iSCSI/Paravirtualized → Linux Disk → Partition/LVM → Filesystem → Mount → fstab → Application**

This helps me isolate the exact layer before making a production change.

________________________________________

### Quick Revision

**OCI Storage Flow**

**Block Volume → Volume Attachment → iSCSI/Paravirtualized → Linux Device**

**Linux Storage Flow**

**Disk → Partition (if required) → PV → VG → LV → Filesystem → Mount Point**

**Important Commands**

lsblk



fdisk -l

blkid



pvs

vgs

lvs



pvdisplay

vgdisplay

lvdisplay



mkfs.ext4 /dev/mapper/vg_u01-lv_u01



mkdir /u01



mount /dev/mapper/vg_u01-lv_u01 /u01



df -h



mount -a

For iSCSI troubleshooting:

iscsiadm -m session

For OS-level troubleshooting:

journalctl

dmesg

________________________________________

### Backup Quick Revision

**Oracle-Defined Policies**

**Bronze**

•	Monthly Incremental

•	12-month retention

•	Yearly Incremental

•	5-year retention

**Silver**

•	Weekly Incremental

•	Monthly Incremental

•	Yearly Incremental

**Gold**

•	Daily Incremental

•	Weekly Incremental

•	Monthly Incremental

•	Yearly Incremental

**Important:** Oracle-defined Bronze/Silver/Gold policies currently do **not** schedule Full Backups.

**User-Defined Policy**

Use when the organization needs a custom:

•	Backup frequency

•	Retention

•	Full/Incremental schedule

•	Cross-region backup requirement

________________________________________

### 30-Second Interview Answer

"I have experience working with OCI Block Volume for application and persistent storage requirements. I create the volume with the required size 
and backup configuration and attach it to the Compute Instance in the same Availability Domain. Depending on the requirement, I use iSCSI or Paravirtualized attachment. For iSCSI, I verify the connection and Linux device visibility using commands such as iscsiadm and lsblk. On Linux, I configure the storage using partitioning or LVM with PV, VG and LV, create the required filesystem, and mount it to the application mount point. For persistent mounting, I configure /etc/fstab using a stable device identifier such as UUID and validate it using mount -a. For troubleshooting, I follow the complete path from OCI attachment through the Linux storage and mount layers up to the application."


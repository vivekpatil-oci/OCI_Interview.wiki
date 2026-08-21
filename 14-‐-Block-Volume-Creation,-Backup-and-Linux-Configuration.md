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

## 27. Troubleshooting

### Scenario 1: Block Volume is Attached but Not Visible in Linux

I would first verify the **attachment status** from the OCI Console.

Then I would verify the **iSCSI connection commands** and execute them on the Compute Instance.

**After that I would run:**

```
lsblk
```

I am checking whether the operating system has detected the newly attached block device.


## Scenario 2: Volume is Visible in lsblk but Not in df -h

This means the operating system can see the block device, but it is not being used as a mounted filesystem.

**I would check whether the volume has been:**

```
Partitioned → Formatted → Mounted
```

**I would verify using:**

```
lsblk

and:

df -h
```

## Scenario 3: Partition is Not Available

If ```/dev/sdb1``` is not visible, I would check whether the partition was created correctly.

**I would verify:**

```
lsblk
```

and inspect the disk using:

```
fdisk /dev/sdb
```

## Scenario 4: LVM Logical Volume is Not Available

**I would check the complete LVM hierarchy:**

```
PV → VG → LV
```

**Commands:**

```
pvdisplay

vgdisplay

lvdisplay
```

This helps me identify whether the issue is at the Physical Volume, Volume Group, or Logical Volume layer.

## Scenario 5: Mount Command Fails

**I would verify:**

```
•	Logical Volume path

•	Filesystem type

•	Mount point

•	Filesystem existence
```

**For example:**

```
lsblk

df -h
```

I would also verify the filesystem using the appropriate filesystem utilities.


## Scenario 6: Volume is Mounted but Disappears After Reboot

**If /u01 was mounted before reboot but is not mounted after reboot, I would check:**

```
cat /etc/fstab
```

I would verify that the correct filesystem entry exists.

**Then I would test:**

```
mount -a
```

If mount -a returns an error, I would correct the ```/etc/fstab``` entry before rebooting again.


### 28. Real-Time Troubleshooting Scenario

**Scenario**

"I attached a 50 GB Block Volume to a Linux production server, but the application team says the storage is not available."

**Answer**

"I would first verify the **Block Volume attachment status** in OCI. Then I would check the server using **lsblk** to confirm whether the new disk is visible. If the disk is visible, I would verify the **partition, LVM configuration, filesystem, and mount point**. I would then use **df -h** to confirm that the filesystem is mounted. Finally, I would check **/etc/fstab** if the storage is expected to remain mounted after a reboot."


## 29. Interview Questions and Answers

### Q1. What is OCI Block Volume?

OCI Block Volume is a persistent block-level storage service that can be attached to Compute Instances for additional storage.



### Q2. What is the difference between Boot Volume and Block Volume?

A **Boot Volume** contains the operating system and is used to boot the instance.

A **Block Volume** provides additional persistent storage for applications and data.

### Q3. What is iSCSI?

**iSCSI** is a protocol used to access block-level storage over an IP network.



### Q4. What happens after attaching an iSCSI Block Volume?

OCI provides iSCSI connection commands. After executing them on the Linux instance, the attached Block Volume becomes visible as a block device.



### Q5. Why does the volume appear in lsblk but not in df -h?

lsblk displays block devices, while df -h displays mounted filesystems.

The volume must be **formatted and mounted** before it appears as usable filesystem storage in df -h.



### Q6. What is LVM?

**LVM stands for Logical Volume Manager.**

It provides flexible Linux storage management using:

**PV → VG → LV**



### Q7. What is a Physical Volume?

A **Physical Volume** is a disk or partition initialized for use by LVM.

**Example:**

```
pvcreate /dev/sdb1
```

### Q8. What is a Volume Group?

A **Volume Group** is a storage pool created from one or more Physical Volumes.

**Example:**

```
vgcreate vg_u01 /dev/sdb1
```

### Q9. What is a Logical Volume?

A **Logical Volume** is a logical storage volume created from a Volume Group.

**Example:**

```
lvcreate -l 12799 -n lv_u01 vg_u01
```


### Q10. Why do you use /etc/fstab?

I use /etc/fstab to configure filesystems that should be automatically mounted after a server reboot.



### Q11. What is the difference between Full and Incremental Backup?

A **Full Backup** contains the complete backup data.

An **Incremental Backup** contains the changes since the previous backup.



### Q12. Which backup policies can you use?

Depending on the requirement, I can use **Bronze, Silver, Gold, or a User Defined Policy.**



## 30. Follow-up / Cross Questions

### Q: Why should the Block Volume be in the same Availability Domain as the instance?

I create the Block Volume in the same Availability Domain as the target Compute Instance so that it can be attached to that instance.

### Q: What will you check if the volume is attached but Linux cannot see it?

I would check the OCI attachment status, verify the iSCSI commands, establish the iSCSI connection, and then check lsblk.

### Q: Why do you create a partition before creating a PV?

In this configuration, I use the partition /dev/sdb1 as the LVM Physical Volume.

### Q: Can you create an LVM PV directly on a disk?

Yes. LVM can be configured on a whole disk or a partition depending on the storage design.

### Q: Why do you use LVM?

I use LVM because it provides flexible management of Linux storage through **PV, VG, and LV.**

### Q: Why do you use mount -a?

I use mount -a to test the filesystem entries configured in /etc/fstab.

### Q: Why is _netdev used in the fstab entry?

_netdev indicates that the filesystem depends on network availability, which is relevant for network-attached storage such as iSCSI.

### Q: What happens if /etc/fstab is not configured?

The filesystem may not automatically mount after a server reboot, so it may require manual mounting.

## 31. Quick Revision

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


## 32. 30-Second Interview Answer

"I create an OCI **Block Volume** with the required size and **backup policy**, and attach it to the Compute Instance using **iSCSI**. On Linux, I 
verify the disk using **lsblk**, create the partition, and configure **LVM using PV, VG, and LV**. I then create the **filesystem**, mount it to 
the required mount point such as /u01, and configure **/etc/fstab** for persistent mounting after reboot. For troubleshooting, I check the complete flow from **OCI attachment → iSCSI connection → disk visibility → partition → LVM → filesystem → mount → fstab.**"


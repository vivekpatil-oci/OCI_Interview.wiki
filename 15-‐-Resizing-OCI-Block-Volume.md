# Resizing OCI Block Volume

## 1. Block Volume Resizing 

**Block Volume resizing** means increasing the capacity of an existing OCI Block Volume when additional storage is required.
The resize can be performed while the volume is attached to a running Compute Instance. However, increasing the volume size in OCI does not automatically make the additional space available to the application. The Linux storage layers also need to recognize and use the new capacity.

**The storage layers are:**

```
OCI Block Volume
       ↓
Disk
       ↓
Partition
       ↓
Physical Volume (PV)
       ↓
Volume Group (VG)
       ↓
Logical Volume (LV)
       ↓
Filesystem
```

The important point is that **each layer must be extended appropriately before the application can use the additional space.**

## 2. Important Commands

**Command** | **Purpose**
-- | --
lsblk | Check disk, partition and LVM sizes
growpart | Extend an existing partition
pvresize | Make additional space available to LVM
vgdisplay | Check free space in the Volume Group
lvextend | Increase Logical Volume size
resize2fs | Extend an EXT4 filesystem
xfs_growfs | Extend an XFS filesystem
df -h | Verify usable filesystem capacity

## 3. Resize Block Volume from OCI Console

1.	Go to **OCI Console → Block Volumes.**

2.	Select the required **Block Volume.**

3.	Click **Edit.**

4.	Enter the new required size in GB.

5.	Click **Save Changes.**

The Block Volume size is now increased at the OCI level.

The Linux server still needs to recognize and use this additional capacity.

## 4. Rescan the Disk

**First verify the current disk size:**

```
lsblk
```

**For the specific disk:**

```
lsblk -ap /dev/sdb | head -2
```

**Run the OCI-provided rescan commands:**

```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1

echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```

**Verify again:**

```
lsblk
```

The **disk size should now show the increased capacity.**

## 5. Extend the Partition

**Check the current partition:**

```
sudo parted /dev/sdb print
```

**If the partition still has the old size, extend it:**

```
sudo growpart /dev/sdb 1
```

**Verify:**

```
lsblk
```

The partition should now use the additional space available on the disk.

## 6. Check the Logical Volume

**Before extending the Logical Volume:**

```
lvdisplay -am /dev/mapper/vg_u01-lv_u01
```

At this stage, the Logical Volume may still show its previous size.

## 7. Resize the Physical Volume

**Run:**

```
pvresize /dev/sdb1
```

**Verify:**

```
pvdisplay /dev/sdb1
```

```pvresize``` makes the additional partition space available to the LVM layer.

## 8. Check Free Space in Volume Group

**Check the Volume Group:**

```
vgdisplay vg_u01
```

Verify that **Free PE** is available.

This free space can now be allocated to the Logical Volume.

## 9. Extend the Logical Volume

**Use the available free space:**

```
lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

**Verify:**

```
lsblk
```

The Logical Volume should now show the increased size.

At this stage, df -h may still show the old size because the **filesystem has not yet been extended.**


## 10. Resize the Filesystem

The command depends on the filesystem type.

**EXT4**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

**XFS**

```
xfs_growfs <mount_point>
```

The filesystem must be extended so that the additional Logical Volume capacity becomes usable by applications.

## 11. Verify the Final Size

**Run:**

```
df -h
```

The filesystem should now show the increased usable capacity.


## 12. Working Flow

```
Increase OCI Block Volume
          ↓
Rescan Disk
          ↓
Extend Partition
          ↓
pvresize
          ↓
Check Free PE in VG
          ↓
lvextend
          ↓
Resize Filesystem
          ↓
df -h
```

**Interview Explanation**

"When I increase a Block Volume, I first resize it from OCI and rescan the disk on Linux. Then I extend the partition, run pvresize to make the additional space available to LVM, check the free space in the Volume Group, extend the Logical Volume using lvextend, and finally resize the filesystem using resize2fs for EXT4 or xfs_growfs for XFS. I verify the final usable capacity using df -h."


## 13. Troubleshooting

### Scenario 1: OCI Volume is Increased but Linux Shows the Old Size

**I verify the Block Volume size in OCI and then check:**

```
lsblk
```

If the Linux disk still shows the old capacity, I perform the disk rescan and verify the size again.

### Scenario 2: Disk Size Increased but Partition Shows the Old Size

**I check:**

```
sudo parted /dev/sdb print
```

If the partition has not consumed the additional disk space, **I extend it:**

```
sudo growpart /dev/sdb 1
```

**Then verify:**

```
lsblk
```

### Scenario 3: Partition is Increased but LVM Does Not Show Free Space

**I run:**

```
pvresize /dev/sdb1
```

**Then verify:**

```
pvdisplay /dev/sdb1

and:

vgdisplay vg_u01
```

I confirm that **Free PE** is available in the Volume Group.

### Scenario 4: Logical Volume is Increased but df -h Shows the Old Size

**I verify the LV:**

```
lsblk
```

If the LV is already increased but df -h still shows the old filesystem size, I extend the filesystem.

**For EXT4:**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

**For XFS:**

```
xfs_growfs <mount_point>
```

**Then verify:**

```
df -h
```



### Scenario 5: lvextend Cannot Use the Additional Space

**I check the Volume Group:**

```
vgdisplay vg_u01
```

If there is no **Free PE**, I verify that ```pvresize``` was successfully performed and that the partition has actually been extended.


## 14. Real-Time Troubleshooting Scenario

**Scenario**

The application team requested additional storage, and the OCI Block Volume was increased, but the application server still shows the old capacity.

**Answer**

"First, I verify the increased Block Volume size in OCI. Then I check the Linux disk using lsblk. If the new capacity is not visible, I perform a disk rescan. Once the disk is updated, I check and extend the partition using growpart. Then I run pvresize and verify the available Free PE in the Volume Group. After that, I extend the Logical Volume using lvextend and resize the filesystem using the appropriate command. Finally, I verify the usable capacity using df -h."


## 15. Interview Questions

### Q1. What is Block Volume resizing?

"Block Volume resizing means increasing the capacity of an existing OCI Block Volume when additional storage is required."

### Q2. Does increasing the OCI Block Volume automatically increase the filesystem?

"No. The additional capacity must also be recognized at the Linux disk, partition, LVM, Logical Volume, and filesystem layers."

### Q3. Why do you perform a disk rescan?

"To make the Linux operating system recognize the newly increased disk capacity."

### Q4. Why do you use growpart?

"I use growpart to extend the existing partition and utilize the additional space available on the disk."


### Q5. Why do you use pvresize?

"I use pvresize to make the newly available partition space visible to LVM."

### Q6. Why do you check Free PE?

"Free PE represents unallocated space available in the Volume Group that can be assigned to the Logical Volume."

### Q7. Why do you use lvextend?

"I use lvextend to increase the Logical Volume using the available free space in the Volume Group."

### Q8. Why can df -h show the old size after lvextend?

"Because lvextend increases the Logical Volume, but the filesystem itself still needs to be extended."

### Q9. How do you resize an EXT4 filesystem?

resize2fs /dev/mapper/vg_u01-lv_u01

### Q10. How do you resize an XFS filesystem?

xfs_growfs <mount_point>


## 16. Cross Questions

### Q: How do you identify where the resize is stuck?

"I follow the storage hierarchy and compare the size at each layer: **Disk → Partition → PV → VG → LV → Filesystem**. This tells me exactly which layer has not recognized the additional capacity."

### Q: What if pvresize does not detect the new space?

"I first verify the partition size using lsblk or parted. If the partition still has the old size, I extend the partition before running pvresize 
again."

### Q: What if lvextend succeeds but the application still sees the old storage?

"I check the filesystem using df -h. If the LV is larger but the filesystem is still smaller, I extend the filesystem using the appropriate EXT4 or XFS command."

### Q: What is the final verification?

"I use df -h to confirm the final usable filesystem capacity."

## 17. Quick Revision

**Resize Sequence**

```
OCI Volume → Rescan → Partition → PV → VG → LV → Filesystem → Verify
```

**Commands**

```
lsblk

sudo growpart /dev/sdb 1

pvresize /dev/sdb1

vgdisplay vg_u01

lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```

**EXT4:**

```
resize2fs /dev/mapper/vg_u01-lv_u01
```

**XFS:**

```
xfs_growfs <mount_point>
```

**Final verification:**

```
df -h
```

**One-Line Revision**

```
Resize the OCI volume → rescan the disk → extend the partition → resize PV → extend LV → grow the filesystem → verify with df -h.
```

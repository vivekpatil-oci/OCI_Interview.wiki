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


## 13. Interview Question & Scenario

### Q1. What is Block Volume resizing?

**Answer:**

Block Volume resizing means increasing the capacity of an existing OCI Block Volume when additional storage is required. The resize can be performed while the volume is attached to a running Compute Instance.

### Q2. Does increasing the OCI Block Volume automatically increase the filesystem?

**Answer:**

No. Increasing the Block Volume at the OCI level does not automatically make the additional capacity usable by the application. The Linux storage 
layers must also be extended appropriately.

### Q3. Why do you perform a disk rescan?

**Answer:**

I perform a disk rescan to make the Linux operating system recognize the newly increased capacity of the Block Volume.

### Q4. Why do you use growpart?

**Answer:**

I use growpart to extend the existing partition and make the additional disk space available to the partition.

### Q5. Why do you use pvresize?

**Answer:**

I use pvresize to make the newly available partition space visible to the LVM layer.

### Q6. Why do you check Free PE?

**Answer:**

Free PE represents unallocated space available in the Volume Group that can be allocated to the Logical Volume.

### Q7. Why do you use lvextend?

**Answer:**

I use lvextend to increase the size of the Logical Volume using the available free space in the Volume Group.

### Q8. Why can df -h show the old size after lvextend?

**Answer:**

Because lvextend increases the Logical Volume, but the filesystem itself still needs to be extended before the additional capacity becomes usable.

### Q9. How do you resize an EXT4 filesystem?

**Answer:**

I use resize2fs to extend an EXT4 filesystem after increasing the Logical Volume.

### Q10. How do you resize an XFS filesystem?

**Answer:**

I use xfs_growfs to extend an XFS filesystem after increasing the Logical Volume.



### Q11. What is the complete Linux storage flow when resizing a Block Volume?

**Answer:**

After increasing the Block Volume capacity at the OCI level, the additional space needs to be recognized through the Linux storage layers. The 
disk first recognizes the new capacity, then the partition is extended if required. For LVM-based storage, the additional space is made available 
to the **Physical Volume (PV)**, then to the **Volume Group (VG)**, and finally allocated to the **Logical Volume (LV)**.

After the Logical Volume is extended, the **filesystem must also be resized** so that the application can use the additional capacity.



After increasing the Block Volume, the additional capacity needs to be propagated through the Linux storage layers:

```
Disk → Partition → PV → VG → LV → Filesystem
```

Each layer must recognize the additional space before the application can use it.

### Q12. What is the purpose of lsblk during Block Volume resizing?

**Answer:**

lsblk is used to verify the disk, partition, and LVM sizes at different stages of the resize operation.

### Q13. What is the purpose of vgdisplay during a resize operation?

**Answer:**

vgdisplay is used to check the Volume Group and verify whether free space, such as Free PE, is available for extending the Logical Volume.

### Q14. Why is the partition extended before pvresize?

**Answer:**

pvresize makes additional partition space available to LVM. Therefore, the partition must first be extended so that the new disk capacity becomes 
available to the Physical Volume.

### Q15. Why is the filesystem extended after the Logical Volume?

**Answer:**

The filesystem sits on top of the Logical Volume. Increasing the LV does not automatically increase the filesystem size, so the filesystem must be 
extended separately to use the additional LV capacity.

### Q16. Why do you use lvextend -l +100%FREE?

**Answer:**

It allocates all available free space in the Volume Group to the specified Logical Volume.

### Q17. What is the final verification after resizing the filesystem?

**Answer:**

I use df -h to verify the final usable filesystem capacity and confirm that the additional storage is available to the application.



### Q18. A Block Volume was increased from OCI, but Linux still shows the old disk size. What would you check?

**Answer:**

I would first verify the increased size in OCI. Then I would check the disk using lsblk. If Linux still shows the old capacity, I would perform 
the appropriate disk rescan and verify the disk size again.

### Q19. The disk size has increased, but the partition still shows the old size. What would you do?

**Answer:**

I would verify the partition using parted or lsblk. If the partition has not consumed the additional disk space, I would extend it using growpart 
and then verify the new partition size.

### Q20. The partition is increased, but LVM does not show free space. What would you check?

**Answer:**

I would run pvresize on the Physical Volume and then verify the PV and Volume Group using pvdisplay and vgdisplay. I would confirm that Free PE is 
now available.

### Q21. The Logical Volume is increased, but df -h still shows the old size. What would you check?

**Answer:**

I would verify the Logical Volume size using lsblk. If the LV is already increased, I would check the filesystem type and extend the filesystem 
using the appropriate command:

•	**EXT4 → resize2fs**

•	**XFS → xfs_growfs**

Then I would verify the final size using df -h.

### Q22. lvextend cannot use the additional space. How would you troubleshoot it?

**Answer:**

I would check the Volume Group using vgdisplay and verify whether Free PE is available. If there is no free space, I would verify that the 
partition was extended and that pvresize successfully made the additional space available to LVM.

### Q23. How would you identify at which layer a Block Volume resize is stuck?

**Answer:**

I would compare the storage capacity at each layer, starting from the **Disk** and moving through the **Partition, Physical Volume (PV), Volume 
Group (VG), Logical Volume (LV), and Filesystem**.

I would identify the first layer that still shows the old capacity. That indicates where the resize process has stopped, and I can then extend 
that specific layer before proceeding to the next one.



This allows me to identify the first layer that has not recognized the additional capacity.



### Q24. Scenario: OCI Volume Increased but Application Shows Old Capacity

**Question:**

The application team requested additional storage. The OCI Block Volume was successfully increased, but the application server still shows the old 
capacity. How would you troubleshoot it?

**Answer:**

I would first verify the increased Block Volume size in OCI and check the Linux disk using lsblk.

If the disk still shows the old size, I would perform a disk rescan. Then I would extend the partition using growpart, run pvresize, and verify 
Free PE in the Volume Group.

After that, I would extend the Logical Volume using lvextend and resize the filesystem using the appropriate command for EXT4 or XFS.

Finally, I would use df -h to verify the usable capacity.

### Q25. Scenario: Disk Increased but Partition Did Not

**Question:**

The Block Volume and Linux disk both show the increased capacity, but the partition still shows the old size. What would you do?

**Answer:**

I would verify the partition size using parted or lsblk. If the partition has not consumed the additional space, I would extend it using growpart 
and verify the result again.

### Q26. Scenario: No Free Space in Volume Group

**Question:**

The partition has been extended, but lvextend reports that there is not enough free space. What would you check?

**Answer:**

I would check the Physical Volume and Volume Group. I would run pvresize and then verify Free PE using pvdisplay and vgdisplay. If Free PE is 
still unavailable, I would verify that the partition actually contains the additional space.

### Q27. Scenario: LV Increased but Filesystem Still Shows Old Size

**Question:**

The Logical Volume size has increased successfully, but df -h still shows the old capacity. What is the likely issue?


**Answer:**

The Logical Volume has been extended, but the filesystem has not yet been extended. I would identify the filesystem type and use resize2fs for 
EXT4 or xfs_growfs for XFS, then verify the result using df -h.

### Q28. Scenario: Production Resize Request

**Question:**

The application team requests an increase in storage for a production server. How would you approach the change?

**Answer:**

I would first confirm the required new capacity and the affected Block Volume. After increasing the volume at the OCI level, I would verify each 
Linux storage layer sequentially: disk, partition, PV, VG, LV, and filesystem.

I would verify the final usable capacity with df -h and confirm that the application can use the additional storage.



### Q29. If the OCI Block Volume size is increased, why can't the application immediately use the new space?


**Answer:**

Because the OCI volume size is only the first layer. Linux must also recognize the additional disk space, and the partition, LVM layers, and filesystem must be extended appropriately before the application can use it.

### Q30. What if pvresize does not detect the new space?

**Answer:**

I would first verify the partition size using lsblk or parted. If the partition still has the old size, I would extend the partition before running pvresize again.

### Q31. What if lvextend succeeds but the application still sees the old storage?

**Answer:**

I would check the filesystem using df -h. If the Logical Volume is larger but the filesystem is still smaller, I would extend the filesystem using 
the appropriate command for EXT4 or XFS.

### Q32. What is the final verification after a Block Volume resize?

**Answer:**

I use df -h to confirm that the filesystem has recognized the increased capacity and that the additional storage is usable by the application.

### Q33. What is the complete resize sequence?

**Answer:**

The complete resize process starts by increasing the **Block Volume size at the OCI level**. The Linux operating system is then rescanned to 
recognize the additional disk capacity. After that, the **partition is extended**, and pvresize makes the additional space available to the LVM 
layer.

Next, I check the **Free PE in the Volume Group** and use lvextend to increase the Logical Volume. Finally, I extend the filesystem so that the 
additional Logical Volume capacity becomes usable, and use df -h to verify the final filesystem capacity.



The complete sequence is:

```
OCI Volume Resize → Disk Rescan → Partition Extension → pvresize → Check Free PE → lvextend → Filesystem Resize → df -h verification.
```

### Q34. How would you explain Block Volume resizing in a production interview?

**Answer:**

When I increase a Block Volume, I first resize it from OCI and rescan the disk on Linux. Then I extend the partition, run pvresize to make the additional space available to LVM, check the Free PE in the Volume Group, and extend the Logical Volume. Finally, I resize the filesystem using the appropriate command for EXT4 or XFS and verify the final usable capacity using df -h.



## 14. Quick Revision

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

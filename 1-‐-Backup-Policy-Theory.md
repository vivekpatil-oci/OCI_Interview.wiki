# What is a Backup Policy?

A **Backup Policy** in OCI is a predefined set of rules that automatically creates **scheduled backups of Block Volumes** at defined intervals and retains those backups for a specified period.

Instead of manually creating backups every time, we **assign a backup policy to a Block Volume**, and OCI automatically performs the backups according to the configured schedule and retention rules.

## Why do we use a Backup Policy?

The main purpose of a backup policy is to:

•	**Protect data** from accidental deletion or corruption. 

•	**Automate the backup process.**

•	Maintain multiple **restore points.**

•	Reduce the risk of **data loss.**

•	Define how frequently backups should be taken and **how long they should be retained.**

# Types of Backup Policies

OCI provides predefined backup policies such as:

•	**Bronze**

•	**Silver**

•	**Gold**

The major difference between them is the **backup frequency and retention requirements.**

## 1. Bronze Policy

**Bronze Policy** is designed for workloads where backups are required less frequently and the data does not change very often.

**Working Principle**

•	Takes backups at a **lower frequency** compared with Silver and Gold. 

•	Provides fewer restore points. 

•	Helps reduce backup storage requirements. 

•	Backups are retained according to the policy's configured retention period. 

**Purpose**

The main purpose is to provide **basic data protection while controlling backup cost.**

**Best suited for**

•	**Archive data**

•	**Logs**

•	**Less frequently changing data**

•	**Non-critical workloads**

If the data can tolerate a larger gap between recovery points, a lower-frequency backup policy can be considered.

## 2. Silver Policy

**Silver Policy** provides a balance between **data protection and backup cost.**

**Working Principle**

•	Takes backups more frequently than Bronze. 

•	Provides more **restore points.**

•	Provides better protection against data loss compared with a lower-frequency policy. 

•	Retention is based on the configured backup policy. 

**Purpose**

To provide **moderate data protection without the higher backup overhead of very frequent backups.**

**Best suited for**

•	**Business applications**

•	**Development environments**

•	**Moderately critical workloads**

•	**Applications where moderate recovery requirements are acceptable**

Silver can be considered when the business needs a **balance between recovery requirements and cost.**

## 3. Gold Policy


**Gold Policy** is designed for workloads that require **more frequent backups and stronger data protection.**

**Working Principle**

•	Takes backups at a **higher frequency** than lower-tier policies. 

•	Provides more frequent **restore points.**

•	Helps reduce the potential amount of data loss between backup points. 

•	Retention is based on the configured policy. 

**Purpose**

To provide **stronger data protection and lower potential data loss** for critical workloads.

**Best suited for**

•	**Production systems**

•	**Critical applications**

•	**Important business workloads**

•	**Systems where recovery requirements are more stringent**

A higher-frequency backup policy can help achieve a **lower RPO**, because backups are created more frequently.

### **RPO and RTO**

These two’s are very important in backup and disaster recovery discussions.

**RPO — Recovery Point Objective**

**RPO defines the maximum acceptable amount of data loss measured in time.**

**For example:**

If the RPO is **24 hours**, the business is prepared to potentially lose up to 24 hours of data in a failure scenario.

If backups are taken more frequently, the potential gap between the latest backup and the failure can be reduced.


**RTO — Recovery Time Objective**

**RTO defines the maximum acceptable time required to restore the system after a failure.**

**For example:**

If the RTO is **2 hours**, the system should be restored and available within approximately 2 hours.

## Full Backup and Incremental Backup

### **Full Backup**

A **Full Backup** contains the complete data required for that backup point.
It generally requires more storage compared with an incremental backup.

### **Incremental Backup**

An **Incremental Backup** stores data that has changed since the relevant previous backup.

This can help reduce:

•	**Backup storage consumption**

•	**Backup duration**

•	**Network/data transfer requirements**


### **Retention Period**

**Retention Period** defines how long a backup is kept according to the backup policy.

**For example:**

If a backup is configured with a **30-day retention period**, the backup is retained according to that policy for the specified duration.

After the retention period expires, older backups can be **automatically removed according to the policy.**

### **Why is retention important?**

Retention determines:

•	How many historical **restore points** are available. 

•	How far back we can recover data. 

•	The amount of **backup storage** that may be consumed. 


### **Backup Frequency vs Retention**

These are two different 

**Backup Frequency**

Defines **how often a backup is created.**

Example:

**Daily →** backup is created every day.

**Retention**

Defines **how long those backups are kept.**

Example:

**30 days retention →** backups are retained according to the configured retention period.

So:

**Frequency determines how often we create recovery points, while retention determines how long those recovery points are available.**


### **How do we choose a Backup Policy?**

We should not select Bronze, Silver or Gold simply because one is "better."

The policy should be selected based on:

1.	**Business criticality**

2.	**RPO requirement**

3.	**RTO requirement**

4.	**How frequently the data changes**

5.	**Required retention period**

6.	**Cost considerations**

7.	**Recovery requirements**

**Example**

For a **critical production database**, we would generally require stronger data protection and more frequent recovery points.

For **archive or less frequently changing data**, a lower-frequency backup strategy may be sufficient.


## Backup Policy — Key Comparison


**Policy** | **Backup   Frequency** | **Protection   Level** | **Typical   Use Case**
-- | -- | -- | --
**Bronze** | Lower   frequency | Basic | Archive /   less critical data
**Silver** | Medium   frequency | Moderate | Business   applications
**Gold** | Higher   frequency | Strong | Production /   critical workloads

### **Backup Policy vs Manual Backup**

**Backup Policy**

A **Backup Policy** automatically creates scheduled backups based on predefined rules.

**Manual / On-Demand Backup**

An **On-Demand Backup** is created manually when we need an immediate backup outside the normal schedule.

Example:

Suppose a production Block Volume normally has an automated backup policy.
Before performing a major application change, we may create an **On-Demand Backup** so that we have an additional recovery point before the change.

### **What happens if a Backup Policy is assigned to a Block Volume?**

Once the policy is assigned:

**Block Volume → Backup Policy → Scheduled Backup → Retention → Restore Point**

OCI automatically creates backups according to the configured schedule and manages them based on the retention rules.

## Interview Questions and Answers

### Q1. What is a Backup Policy in OCI?

**Answer:**

A Backup Policy in OCI is a predefined set of rules that automatically creates scheduled backups for Block Volumes and manages those backups according to the configured schedule and retention requirements.

Instead of manually creating backups every time, we assign a backup policy to the Block Volume and OCI automatically creates backups according to the policy.

### Q2. Why do we use a Backup Policy?

**Answer:**

We use a Backup Policy to:


•	Protect data from accidental deletion or corruption.

•	Automate the backup process.

•	Maintain multiple recovery points.

•	Reduce the risk of data loss.

•	Define backup frequency and retention.

•	Support business recovery requirements.

### Q3. What are Bronze, Silver and Gold Backup Policies?

**Answer:**

OCI provides predefined backup policies such as Bronze, Silver and Gold.

The main difference is the backup frequency and the level of data protection they provide.

•	Bronze – Lower backup frequency and suitable for less critical workloads.

•	Silver – Moderate backup frequency and suitable for workloads requiring balanced protection.


•	Gold – Higher backup frequency and suitable for critical workloads requiring stronger data protection.

The appropriate policy should be selected based on business requirements rather than simply choosing the highest tier.


### Q4. Is Gold always the best Backup Policy?

**Answer:**

No.

Gold is not automatically the best option for every workload.

I would first understand:

•	Business criticality

•	RPO

•	RTO

•	Data change rate

•	Retention requirement

•	Recovery requirements

•	Cost considerations

Then I would select the backup strategy that meets the actual business requirement.



### Q5. What is RPO?

**Answer:**

RPO stands for Recovery Point Objective.

It defines the maximum acceptable amount of data loss measured in time.

For example, if the business requires an RPO of 4 hours, the recovery strategy should ensure that the potential data-loss window is within the 
agreed 4-hour requirement.



### Q6. What is RTO?

**Answer:**

RTO stands for Recovery Time Objective.

It defines the maximum acceptable time required to restore the system or application after a failure.

For example, if the RTO is 2 hours, the recovery process should be designed so that the service can be restored within the required timeframe.



### Q7. What is the difference between RPO and RTO?

**Answer:**

The simple difference is:

•	RPO → How much data can we afford to lose?

•	RTO → How quickly do we need to recover?

RPO is related to data-loss tolerance, while RTO is related to recovery time.



### Q8. Why does Backup Frequency matter?

**Answer:**

Backup frequency determines how often recovery points are created.

A higher backup frequency generally provides more recovery points and can reduce the potential data-loss window.

For example:

If backups are created daily, the potential recovery-point gap can be larger than with a more frequent backup schedule.

Therefore, backup frequency should be selected based on the required RPO.



### Q9. What is a Retention Period?

**Answer:**

Retention period defines how long backups are maintained according to the backup policy.

For example, if backups are retained for 30 days, recovery points are maintained according to that retention configuration.

Retention determines how far back we can potentially recover data and also affects backup storage consumption.

### Q10. What is the difference between Backup Frequency and Retention?

**Answer:**

Backup Frequency defines how often a backup is created.

Retention defines how long the created backups are kept.

For example:

•	Daily backup → frequency

•	30-day retention → retention

In simple terms:

Frequency determines how often we create recovery points, while retention determines how long those recovery points remain available.



### Q11. What is the difference between Full Backup and Incremental Backup?

**Answer:**

A Full Backup contains the complete data required for that backup point.

An Incremental Backup stores data that has changed since the relevant previous backup.

Incremental backups can help reduce:

•	Backup storage consumption

•	Backup duration

•	Data transfer requirements




### Q12. What is an On-Demand Backup?

**Answer:**

An On-Demand Backup is a backup that we create manually when we need an immediate additional recovery point outside the normal scheduled backup 
process.

For example, before performing a major production change, we can create an On-Demand Backup so that we have an additional recovery point before 
the change.



Q13. Can we take an On-Demand Backup when a Backup Policy is already assigned?

**Answer:**

Yes.

A Backup Policy handles scheduled backups automatically, while an On-Demand Backup can be created manually whenever an additional recovery point 
is required.

For example, before a major production change, I may create an On-Demand Backup even though the volume already has an automated backup policy.

### What is the difference between Block Volume Backup and Boot Volume Backup?

**Answer:**

A Block Volume Backup protects data stored on a Block Volume attached to a Compute instance.

A Boot Volume Backup protects the boot volume containing the operating system and boot-related data of a Compute instance.

In simple terms:

•	Boot Volume Backup → OS / boot disk

•	Block Volume Backup → Application / data volume

The recovery approach depends on which volume is affected.



### Q15. What is the difference between a Backup and a Volume Clone?

**Answer:**

A Backup is a point-in-time copy used primarily for data protection and recovery.

A Volume Clone creates another volume based on an existing volume and can be useful for activities such as testing, development, or creating 
another usable copy of the data.

In simple terms:

Backup → Recovery and data protection

Clone → Create another usable volume



### Q16. How do you select an appropriate Backup Policy?
**Answer:**

I would not select a policy only based on Bronze, Silver or Gold.

I would first understand:

1.	Business criticality

2.	RPO requirement

3.	RTO requirement

4.	Data change rate

5.	Retention requirement

6.	Recovery requirements

7.	Cost considerations

Based on these factors, I would select the appropriate backup strategy.



### Q17. How would you protect a critical production application?

**Answer:**

First, I would understand the application's business criticality, RPO and RTO.

Then I would configure an appropriate backup policy for the Block Volumes containing the application data.

I would verify:

•	Backup frequency

•	Retention

•	Successful backup creation

•	Availability of recovery points

Before a major production change, I may also create an On-Demand Backup for an additional recovery point.



### Q18. How do you verify that backups are working successfully?

**Answer:**

I would not rely only on the fact that a policy is assigned.

I would verify:

•	Backup policy assignment

•	Backup schedule

•	Backup job/operation status

•	Successful backup creation

•	Backup creation time

•	Retention

•	Availability of required recovery points

For critical production workloads, I would also ensure that backup failures are identified and addressed.



### Q19. How would you restore a Block Volume from a Backup?

**Answer:**

I would follow these steps:

1.	Identify the required backup.

2.	Verify the backup creation time and recovery point.

3.	Restore the backup as a new Block Volume.

4.	Wait until the restored volume becomes available.

5.	Attach the restored volume to the required Compute instance.

6.	Mount the volume if required by the operating system.

7.	Verify the required data.

8.	Validate the application data before using it in production.



### Q20. What is the difference between Backup and Disaster Recovery?

**Answer:**

Backup is primarily focused on protecting data and providing recovery points.

Disaster Recovery is a broader strategy used to recover an application or service after a major failure.


For example:

•	Backup → Recover deleted or corrupted data

•	DR → Recover the complete application/service

Backup can be an important component of a DR strategy, but backup alone is not the complete DR solution.



### Q21. Is Backup alone enough for Disaster Recovery?

**Answer:**

No.

A complete DR strategy may also need to consider:

•	Compute resources

•	Networking

•	Storage

•	Application dependencies

•	Recovery procedures

•	RPO

•	RTO

•	Testing and validation

Backup provides data protection, while DR addresses the broader recovery of the service or application.

## Scenario-Based Interview Questions

### Scenario 1: Production Volume Corruption

**Question:**

A critical production application is running on an OCI Compute instance and its application data is stored on a Block Volume. The volume becomes 
corrupted. A valid backup is available. What would you do?

**Answer:**

First, I would confirm the impact and identify the affected Block Volume.

Then I would:

1.	Identify the latest valid backup.

2.	Restore the backup as a new Block Volume.

3.	Attach the restored volume to the appropriate Compute instance.

4.	Mount and verify the data.

5.	Validate the application data.

6.	Coordinate with the application team before making it production-active.

7.	Monitor the application after recovery.

After recovery, I would investigate the root cause of the corruption.



### Scenario 2: Backup Policy Assigned but Backup is Missing

**Question:**

A Backup Policy is assigned to a Block Volume, but the expected backup is not available. How would you troubleshoot it?

**Answer:**

I would troubleshoot it step by step:

1.	Verify that the correct backup policy is assigned.

2.	Check the configured backup schedule.

3.	Confirm whether the expected backup time has passed.

4.	Check the backup job or operation status.

5.	Review any error messages.

6.	Verify the volume state.

7.	Check whether the backup was created but is no longer available because of retention.

8.	Verify that I am checking the correct compartment and volume.

9.	If required, check OCI service health and escalate with the relevant operation details.

The goal is to determine whether the issue is related to policy, schedule, operation failure, retention, resource state, or an OCI service issue.



### Scenario 3: Repeated Backup Failure

**Question:**

Backups for a production Block Volume are failing repeatedly. How would you troubleshoot the issue?

**Answer:**

First, I would identify the exact failure message and operation details.

Then I would check:

•	Backup policy assignment

•	Backup schedule

•	Volume state

•	Backup operation status

•	Error details

•	Retention configuration

•	Compartment and resource selection

•	Recent changes

•	OCI service health

If the issue is not resolved after the configuration and operational checks, I would escalate it with the relevant error and operation details.



### Scenario 4: Accidental Data Deletion

**Question:**

Application data was accidentally deleted from a production Block Volume. What would you do?

**Answer:**

First, I would confirm the scope of the data loss and determine approximately when the data was deleted.

Then I would identify a backup that contains the required data.

I would restore that backup to a new volume, attach it to a suitable Compute instance, and verify the required data.

Before replacing or modifying the production volume, I would validate the recovered data and coordinate with the application team.



### Scenario 5: Backup Before Production Change

**Question:**

You need to perform a major change on a production server. How would you protect the data before the change?

**Answer:**

First, I would verify that the existing automated backup policy is working correctly.

Before the change, I would create an On-Demand Backup to create an additional recovery point.

Then:

1.	Verify that the backup completed successfully.

2.	Perform the planned change.

3.	Validate the application and data.

4.	If a data-related issue occurs, use the appropriate recovery procedure.



### Scenario 6: Business Requires RPO of 4 Hours

**Question:**

The business requires an RPO of 4 hours. How would you approach the backup strategy?

**Answer:**

First, I would understand the business requirement and confirm the expected recovery-point frequency.

I would select a backup strategy that can provide recovery points frequently enough to keep the potential data-loss window within the required 
RPO.

I would consider:

•	Business criticality

•	Data change rate

•	Backup frequency

•	Retention

•	Recovery requirements

•	Cost

The backup frequency should align with the agreed business RPO.



### Scenario 7: Application Has RTO of 2 Hours

**Question:**

An application has an RTO of 2 hours. What would you consider while designing the recovery approach?

**Answer:**

Since RTO defines the maximum acceptable recovery time, I would consider the complete recovery process rather than only backup creation.

I would consider:

•	Backup availability

•	Restore time

•	Volume size

•	Compute recovery

•	Networking

•	Application dependencies

•	Validation time

•	Recovery procedures

The complete recovery process should be capable of meeting the required RTO.



### Scenario 8: Multiple Recovery Points

**Question:**

Multiple backups are available. How would you select the correct backup for recovery?

**Answer:**

I would identify when the data was last known to be valid and compare that with the available recovery points.

I would consider:

•	Backup creation time

•	Incident/data-loss time

•	RPO

•	Data validity

•	Required recovery point

I would select the latest valid recovery point that satisfies the recovery requirement.



### Scenario 9: Backup Exists but Required Data is Missing

**Question:**

A backup exists, but after restoring it, the required data is not available. What would you investigate?

**Answer:**

I would first verify whether the correct backup and recovery point were selected.

Then I would check:

•	Backup creation time

•	Data deletion time

•	Backup frequency

•	Whether the data existed when the backup was created

•	Whether the correct volume was backed up

•	Whether the restored volume is the expected volume

This would help determine whether the issue is related to selecting the wrong recovery point or whether the data was already missing when the 
backup was created.



### Scenario 10: Long-Term Recovery Requirement

**Question:**

The business requires the ability to recover data from several weeks or months ago. What would you consider?

**Answer:**

I would first understand the business and retention requirement.

Then I would consider:

•	Required recovery period

•	Required recovery points

•	Backup frequency

•	Retention

•	Storage consumption

•	Cost

•	Business or compliance requirements

The goal would be to retain the required recovery points while managing storage and cost appropriately.



### Scenario 11: Backup and Cross-Region DR

**Question:**

Can backups be part of a cross-region Disaster Recovery strategy?

**Answer:**

Yes. Backups can be one component of a cross-region recovery strategy.

The overall design should consider:

•	RPO

•	RTO

•	Recovery data availability in the target region

•	Compute recovery

•	Networking

•	Storage

•	Application dependencies

The exact implementation should be selected based on the organization's DR requirements.



## Troubleshooting Follow-Up Questions

### Q22. What would you check first when a backup fails?

**Answer:**

I would first check the backup operation status and the associated error message.

Then I would verify the backup policy, schedule, volume state, and other relevant configuration details.



### Q23. What if the backup policy is correctly assigned but the backup still fails?

**Answer:**

I would not assume that policy assignment is the only factor.

I would check:

•	Backup operation status

•	Error details

•	Volume state

•	Schedule

•	Recent configuration changes

•	OCI service health

Then I would identify the root cause based on the available error information.



### Q24. How would you determine whether a backup is suitable for recovery?

**Answer:**

I would verify:

•	Backup creation time

•	Data-loss/incident time

•	Required RPO

•	Data validity

•	Correct source volume

•	Backup availability

Then I would select the appropriate recovery point.



### Q25. What would you do after restoring a backup?

**Answer:**

I would not immediately consider the recovery complete.

I would:

1.	Verify that the restored volume is available.

2.	Attach it to the required Compute instance.

3.	Mount it if required.

4.	Verify the data.

5.	Validate application consistency.

6.	Coordinate with the application team.

7.	Monitor the application after recovery.



### Quick Interview Revision

**Remember these key points:**

**Backup Policy**

Automates scheduled backups and manages retention for protected volumes.

**Backup Frequency**

How often recovery points are created.

**Retention**

How long recovery points are maintained.

**RPO**

Maximum acceptable data loss.

**RTO**

Maximum acceptable recovery time.

**On-Demand Backup**

Manually created additional recovery point.

**Backup**

Data protection and recovery.

**Clone**

Creates another usable volume based on an existing volume.

**Backup vs DR**

Backup protects data; DR focuses on recovering the complete service/application.

**Production Change**

Verify automated backup → Take On-Demand Backup → Verify success → Perform change → Validate.

**Backup Failure**

Check policy → Schedule → Operation status → Error → Volume state → Retention → Service health.

**Recovery**

Select valid backup → Restore volume → Attach → Mount → Verify data → Validate application.




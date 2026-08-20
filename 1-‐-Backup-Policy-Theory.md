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

### Important Interview Questions

**1. What is a backup policy in OCI?**

A backup policy is a predefined set of rules that automatically creates scheduled backups for Block Volumes and retains those backups according to the configured retention period.

**2. What is the difference between Bronze, Silver and Gold?**

The main difference is the **backup frequency and level of data protection**. Bronze is suitable for less critical workloads, Silver provides a balance between protection and cost, and Gold is intended for workloads requiring more frequent backups and stronger protection.

**3. What is RPO?**

RPO, or Recovery Point Objective, defines the maximum acceptable amount of data loss measured in time.

**4. What is RTO?**

RTO, or Recovery Time Objective, defines the maximum acceptable time required to restore a system after a failure.

**5. What is the difference between RPO and RTO?**

RPO is about data loss, while RTO is about recovery time.

**6. Why do we use incremental backups?**

Incremental backups back up changed data instead of repeatedly backing up the complete data set, which can help reduce storage consumption and backup overhead.

**7. What is a retention period?**

Retention period defines how long backups are maintained and available as recovery points.

**8. Can we take a manual backup even when a backup policy is assigned?**

Yes. An **On-Demand Backup** can be created when an immediate additional recovery point is required.

**9. How would you select a backup policy for a production application?**

I would consider the application's **business criticality, RPO, RTO, data change rate, retention requirement, recovery requirements and cost** before selecting the appropriate backup strategy.

**10. Is Gold always the best backup policy?**

Not necessarily. The appropriate policy depends on the **business and recovery requirements.** A higher-frequency policy may provide stronger protection, but we should balance that requirement with cost and the actual RPO/RTO needed.


### **Scenario-Based Interview Question**

**Scenario:**

**You have a critical production application running on an OCI Compute instance. The application data is stored on a Block Volume. How would you protect the data?**

**Answer:**

First, I would understand the application's **RPO, RTO and business criticality**. Based on those requirements, I would configure an appropriate **Backup Policy** for the Block Volume. I would also verify the **backup frequency and retention period** and make sure the backups are being created successfully. Before a major production change, I may also take an **On-Demand Backup** to create an additional recovery point.

### **Troubleshooting Scenario**

**Question:**

**The backup policy is assigned to a Block Volume, but the expected backup is not available. What would you check?**

**Answer:**

First, I would verify whether the **backup policy is correctly assigned to the Block Volume.** Then I would check the **configured backup schedule** to confirm whether the expected backup time has actually occurred. After that, I would check the **backup job status and any error messages** to identify whether the backup operation failed. I would also verify the **retention period** to make sure the expected backup has not already expired. Based on these checks, I would identify the root cause and take the appropriate corrective action.

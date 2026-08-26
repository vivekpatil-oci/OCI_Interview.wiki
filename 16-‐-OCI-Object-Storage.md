# OCI Object Storage

## 1. Object Storage

**OCI Object Storage** is a scalable storage service used to store and retrieve unstructured data such as files, images, logs, backups, and application data.

**The basic structure is:**

```
Object Storage
      ↓
Bucket
      ↓
Objects
```

A **Bucket** is a logical container, and the actual files stored inside the bucket are called **Objects.**

## 2. Storage Tiers

OCI Object Storage provides different storage tiers based on how frequently the data is accessed.

### **Standard**

Used for data that is accessed frequently.

**Typical examples:**

•	Application files

•	Frequently accessed documents

•	Active data

### Infrequent Access


Used when data is accessed less frequently but still needs relatively quick access.

### Archive

Used for long-term data that is rarely accessed.

**Typical examples:**

•	Long-term backups

•	Compliance data

•	Historical records

**Interview Answer**

I select the Object Storage tier based on the access pattern. Frequently accessed data can use Standard, while rarely accessed long-term data can be placed in Archive.

## 3. Create Object Storage Bucket

1.	Go to:**OCI Console → Storage → Object Storage & Archive Storage → Buckets**

2.	Select the required **Compartment.**

3.	Click **Create Bucket.**

4.	Enter the **Bucket Name.**

5.	Select the required **Default Storage Tier.**

6.	Configure the required access and encryption settings.

7.	Click **Create.**

The bucket acts as the container in which objects are stored.



## 4. Upload Object

1.	Open the required bucket.

2.	Click **Upload.**

3.	Select the required file.

4.	Click **Upload.**

The uploaded file becomes an **Object** inside the bucket.

**For example:**

```
Bucket
 ├── application.log
 ├── backup.zip
 └── report.pdf
```

**5. Object Storage Access**

Access to Object Storage depends on how the object is intended to be accessed.

For private access, authentication and authorization are required.

For controlled temporary access, I can use a **Pre-Authenticated Request (PAR).**


## 6. Pre-Authenticated Request (PAR)

A **Pre-Authenticated Request** provides access to a specific Object Storage resource without requiring the user to have OCI credentials.

**A PAR can be created for:**

•	Object

•	Bucket

**It can provide:**

•	Read

•	Write

•	Read and Write access

A PAR can also have an **expiration time.**

**Important Point**

Anyone who has a valid PAR URL can use it according to the permissions configured in that PAR, so it should be treated as a sensitive access URL.



## 7. Create PAR for an Object

1.	Open the required bucket.

2.	Open the **Objects** section.

3.	Select the required object.

4.	Open the object actions menu.

5.	Select **Create Pre-Authenticated Request.**

6.	Configure:

```
•	Access type

•	Expiration time

•	Target object
```

7.	Click **Create Pre-Authenticated Request.**

8.	Copy the generated PAR URL.

The URL can then be used to access the object according to the configured permission.

## 8. Create PAR for a Bucket

A PAR can also be created at the **bucket level.**

The important difference is the target resource.

```
Object PAR
     ↓
Specific Object

Bucket PAR
     ↓
Bucket-level access
```

When creating a PAR, I carefully select the required **access type, target,** and **expiration.**

## 9. PAR Access Types

**Read**

Allows the authorized operation to retrieve/read the object.

**Write**

Allows the authorized operation to upload/write data according to the configured PAR target and permissions.

**Read and Write**

Provides both read and write capabilities.

**Interview Answer**

I use PAR when I need to provide controlled access to Object Storage without giving the consumer OCI credentials. I configure the target, access 
permission and expiration according to the requirement.


## 10. PAR Expiration

While creating a PAR, I configure an **expiration time.**

After the PAR expires, it can no longer be used for access.

**This is useful when temporary access is required, such as:**

•	Temporary file sharing

•	Application integration

•	Short-term data transfer



## 11. Lifecycle Management

**Object Storage Lifecycle Management** automatically manages objects based on rules.

**It can be used to:**

•	Move objects between storage tiers

•	Delete objects after a specified period

This is useful for controlling storage usage and managing data according to its lifecycle.



## 12. Lifecycle Rule

1.	Open the required **Bucket.**

2.	Go to **Lifecycle Policy Rules.**

3.	Click **Add Rule.**

4.	Enter the rule name.

5.	Select the required action.

6.	Configure the number of days.

7.	Configure the required object prefix if applicable.

8.	Save the rule.

**Example:**

```
Object created
      ↓
After required period
      ↓
Move to Archive
```

## 13. Example Lifecycle Requirement

Suppose application logs are frequently accessed initially but are rarely required after a certain period.

**I can configure a lifecycle rule such as:**

```
New Object
    ↓
Standard
    ↓
After defined period
    ↓
Archive
```

This allows frequently used data to remain in an appropriate tier while older data is moved to a lower-cost archival tier.

## 14. Delete Objects Using Lifecycle

Lifecycle rules can also be configured to automatically delete objects after a defined period.

**Example:**

```
Object Created
      ↓
Retention Period
      ↓
Automatic Deletion
```

This can be useful for temporary files, logs, or data that has a defined retention period.

## 15. Lifecycle Rule vs Retention Rule

These two concepts are important and should not be confused.

**Lifecycle Rule**

Controls the **lifecycle of objects.**

**It can be used to:**

•	Move objects to another storage tier

•	Delete objects after a defined period

**Retention Rule**

Controls how long objects must be **protected from deletion or modification.**

It is used when data must be retained for a defined period.

**Interview Answer**

Lifecycle rules manage what happens to objects as they age, such as moving them to Archive or deleting them. Retention rules are used to protect 
objects from deletion or modification for a defined retention period.



## 16. Retention Rule

1.	Open the required bucket.

2.	Go to the **Retention Rules** section.

3.	Create a retention rule.

4.	Configure the required retention duration.

5.	Save the rule.

The retention rule protects objects according to the configured retention requirement.

This is useful for data that must be retained for compliance or business requirements.


## 17. Working Flow

```
Create Bucket
      ↓
Select Storage Tier
      ↓
Upload Object
      ↓
Configure Access
      ↓
PAR if Temporary External Access is Required
      ↓
Lifecycle Rule for Data Movement / Deletion
      ↓
Retention Rule for Data Protection
```

**Short Interview Flow**

I create the bucket in the required compartment, select the appropriate storage tier, and upload the required objects. For temporary controlled 
access, I can create a PAR with the required permission and expiry. For data lifecycle management, I configure lifecycle rules to move or delete objects, while retention rules are used when objects need protection for a defined retention period.

## 18. Interview Questions & Scenario 

### Q1. What is Object Storage?

**Answer:**

Object Storage is a scalable OCI storage service used to store unstructured data such as files, backups, logs, images, and documents.

### Q2. What is a Bucket?

**Answer:**

A Bucket is a logical container in Object Storage where objects are stored.

### Q3. What is an Object?

**Answer:**

An Object is the actual data or file stored inside an Object Storage bucket.

### Q4. What are the main storage tiers in OCI Object Storage?

**Answer:**

The document covers **Standard, Infrequent Access, and Archive** tiers. The appropriate tier is selected based on how frequently the data is 
accessed.

### Q5. What is the Standard storage tier?

**Answer:**

Standard is used for data that is accessed frequently, such as active application data and frequently accessed files.

### Q6. What is the Archive storage tier?

**Answer:**

Archive is used for data that is rarely accessed and needs to be retained for the long term, such as historical records, compliance data, and 
long-term backups.

### Q7. What is PAR?

**Answer:**

PAR stands for **Pre-Authenticated Request**. It provides access to a specific Object Storage resource without requiring the consumer to have OCI 
credentials.

### Q8. Why would you use PAR?

**Answer:**

I use PAR when temporary or controlled access to an Object Storage object or bucket is required without providing OCI credentials to the consumer.

### Q9. What permissions can be configured with PAR?

**Answer:**

Depending on the requirement, a PAR can provide **Read, Write, or Read and Write** access.

### Q10. What happens when a PAR expires?

**Answer:**

After the configured expiration time, the PAR can no longer be used to access the resource.



### Q11. What is the basic structure of OCI Object Storage?

**Answer:**

The basic structure is **Object Storage → Bucket → Objects**. The bucket acts as the logical container, while the actual files are stored as 
objects inside it.

### Q12. What is the difference between an Object and a Bucket?

**Answer:**

A **Bucket** is the logical container, while an **Object** is the actual data or file stored inside that bucket.

### Q13. How would you choose an Object Storage tier?

**Answer:**

I would select the tier based on the data access pattern. Frequently accessed data can use Standard, while rarely accessed long-term data can be 
moved to Archive.

### Q14. Can a PAR be created for both an Object and a Bucket?

**Answer:**

Yes. A PAR can be created for an individual Object or at the Bucket level.

### Q15. What is the difference between an Object PAR and a Bucket PAR?

**Answer:**

An **Object PAR** provides access to a specific object, while a **Bucket PAR** provides bucket-level access according to the permissions 
configured in the PAR.

### Q16. What should you consider while creating a PAR?

**Answer:**

I would carefully configure the **target resource, access type, and expiration time** according to the requirement.

### Q17. Why should a PAR URL be treated as sensitive?

**Answer:**

Anyone who has a valid PAR URL can use it according to the permissions configured in that PAR. Therefore, it should be treated as a sensitive 
access URL.



### Q18. What is Lifecycle Management?

**Answer:**

Object Storage Lifecycle Management automatically manages objects based on configured rules, such as moving objects between storage tiers or 
deleting them after a defined period.

### Q19. What is a Lifecycle Rule?

**Answer:**

A Lifecycle Rule defines an action that should be performed on objects based on conditions such as object age and, where applicable, object 
prefix.

### Q20. What can Lifecycle Rules be used for?

**Answer:**

Lifecycle Rules can be used to **move objects between storage tiers** or **delete objects after a defined period**.

### Q21. What is the difference between Lifecycle and Retention?

**Answer:**

Lifecycle manages what happens to objects as they age, such as moving them to another tier or deleting them. Retention protects objects from 
deletion or modification for a defined retention period.

### Q22. What is a Retention Rule?

**Answer:**

A Retention Rule protects objects from deletion or modification for a defined retention period. It is useful when data must be retained for 
compliance or business requirements.

### Q23. When would you use a Retention Rule instead of a Lifecycle Rule?

**Answer:**

I would use a **Retention Rule** when objects must be protected from deletion or modification for a defined period. I would use a **Lifecycle 
Rule** when I need to automatically move or delete objects based on their lifecycle.



### Q24. A user cannot access an Object Storage object. How would you troubleshoot it?

**Answer:**

I would first verify that the object exists in the expected bucket. Then I would identify the access method being used, such as OCI authentication 
or PAR, and verify the required permissions and bucket/object access configuration.

If a PAR is being used, I would also verify that it is still valid and has the required permission.

### Q25. A PAR URL is not working. What would you check?

**Answer:**

I would verify that the PAR has not expired, the correct object or bucket was selected, the required permission was configured, and the PAR URL is 
complete and correct.

### Q26. A user cannot upload an object using a PAR. What would you check?

**Answer:**

I would verify that the PAR provides the required **Write** permission. If OCI authentication is being used instead, I would verify the relevant 
IAM policy and permissions.

### Q27. An object was unexpectedly moved to Archive. How would you troubleshoot it?

**Answer:**

I would check the object's current storage tier and review the configured Lifecycle Policy Rule. I would verify the object's age, prefix or filter 
conditions, and configured action to determine why the object matched the rule.

### Q28. An object was automatically deleted. What would you check?

**Answer:**

I would review the configured Lifecycle Policy Rules and verify whether an automatic deletion action was configured. I would also check the 
object's age and whether it matched the rule conditions.

### Q29. An object cannot be deleted. What would you check?

**Answer:**

I would check whether a Retention Rule is protecting the object. If the object is within an active retention period, deletion may not be allowed 
until the retention requirement is satisfied.

### Q30. Would you use PAR for permanent application access?

**Answer:**

I would first evaluate the requirement. For long-term application access, I would normally prefer an appropriate OCI authentication and IAM-based 
authorization mechanism rather than relying on a temporary PAR.



### Q31. Scenario: Temporary External File Sharing

**Question:**

An application team wants to share an Object Storage file with an external team for a limited period without giving them OCI credentials. How 
would you implement this?

**Answer:**

I would use a **Pre-Authenticated Request**. I would create a PAR for the required object, configure the required access permission, and set an 
appropriate expiration time. I would then provide the generated PAR URL to the external team.

Because the PAR itself provides access according to its configured permissions, I would keep the expiration period as short as practically 
required.

### Q32. Scenario: PAR Access Failure

**Question:**

An external user reports that a previously working PAR URL is no longer working. How would you troubleshoot it?

**Answer:**

I would first check whether the PAR has expired. If it has not expired, I would verify the target object or bucket, configured permissions, and 
whether the URL is complete and correct. If the PAR is invalid or expired, I would create a new PAR with the required configuration.

### Q33. Scenario: Application Logs Should Move to Archive

**Question:**

Application logs are frequently accessed initially but rarely accessed after a certain period. How would you manage them?

**Answer:**

I would configure an Object Storage Lifecycle Rule to keep the objects in the appropriate active storage tier initially and move them to 
**Archive** after the defined period.

### Q34. Scenario: Automatic Deletion of Temporary Files

**Question:**

Temporary application files should be automatically deleted after a defined retention period. How would you implement this?

**Answer:**

I would configure an Object Storage Lifecycle Rule with an automatic deletion action and the required number of days. The rule would then delete 
objects that match the configured conditions after the defined period.

### Q35. Scenario: Compliance Data Must Not Be Deleted

**Question:**

An organization needs to ensure that certain objects cannot be deleted or modified for a defined period. Which Object Storage feature would you 
use?

**Answer:**

I would use a **Retention Rule** and configure the required retention duration. This protects the objects according to the configured retention 
requirement.

### Q36. Scenario: Same Bucket, Different Data Requirements

**Question:**

A bucket contains active application data, historical records, and long-term backups. How would you manage the storage efficiently?

**Answer:**

I would select storage tiers based on the access pattern and use Lifecycle Rules to automatically transition objects when they become less 
frequently accessed. For data that must be protected for a defined period, I would also consider Retention Rules.



### Q37. Can I use PAR without giving OCI credentials?

**Answer:**

Yes. One of the main use cases of PAR is to provide access without requiring the consumer to have OCI credentials.

### Q38. Is PAR permanent?

**Answer:**

No. A PAR has an expiration time and becomes unusable after it expires.

### Q39. What would you use if data needs to be automatically moved to Archive?

**Answer:**

I would configure an **Object Storage Lifecycle Management Rule**.

### Q40. What would you use if data must not be deleted for a specific period?

**Answer:**

I would use a **Retention Rule**.

### Q41. Can Lifecycle and Retention be used together?

**Answer:**

Yes. They serve different purposes. Lifecycle manages object transitions or deletion, while Retention protects objects for the required retention 
period.

### Q42. What is your general troubleshooting approach for Object Storage access?

**Answer:**

I first verify that the object exists in the expected bucket and identify the access method being used. Then I verify the required authentication, 
IAM permissions, PAR configuration, and bucket/object access configuration.

If a PAR is involved, I specifically verify its **target, permission, expiration, and URL**.

### Q43. What is the most important difference between PAR, Lifecycle, and Retention?

**Answer:**

**PAR** provides controlled temporary access.

**Lifecycle** manages object movement between tiers or automatic deletion.

**Retention** protects objects from deletion or modification for a defined retention period.

### Q44. Explain OCI Object Storage in a production interview.

**Answer:**

I use OCI Object Storage to store unstructured data such as application files, logs, backups, and documents. I organize the data using buckets and 
select the appropriate storage tier based on the access pattern.

For temporary external access, I can use PAR with the required permissions and expiration. For data management, I use Lifecycle Rules for 
automatic tier movement or deletion and Retention Rules when objects need protection for a defined period.


## 19. Quick Revision

**Object Storage**

Bucket → Object

**Access**

IAM Authentication

        OR

Pre-Authenticated Request

**PAR**

Target

  +

Permission

  +

Expiration

**Lifecycle**

Object

  ↓

Storage Tier Transition

  ↓

Deletion

**Retention**

Object

  ↓

Retention Period

  ↓

Protected from Deletion / Modification

**Most Important Interview Difference**



**PAR →** Provides controlled temporary access

**Lifecycle →** Manages object movement/deletion

**Retention →** Protects objects for a defined retention period

**One-Line Revision**

I use Object Storage for unstructured data, buckets to organize objects, PAR for controlled temporary access, Lifecycle Policies for automatic 
object transitions or deletion, and Retention Rules when objects need protection for a defined period.



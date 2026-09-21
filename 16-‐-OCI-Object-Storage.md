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


### Q1. What is OCI Object Storage?

**Answer:**

OCI Object Storage is a scalable storage service used to store **unstructured data** such as application files, backups, logs, images, documents, 
and other objects.

The data is stored as **objects inside buckets**.

________________________________________

### Q2. What is a Bucket?

**Answer:**

A **Bucket** is a logical container in OCI Object Storage where objects are stored.

A bucket also provides configuration options related to access, storage tier, lifecycle management, versioning, and retention.

________________________________________

### Q3. What is an Object?

**Answer:**

An **Object** is the actual data stored inside an Object Storage bucket.

For example:

```
Bucket
   |
   ├── application.log
   ├── database_backup.bkp
   └── report.pdf
```

Each of these files is stored as an object.

________________________________________

### Q4. What are the main storage tiers in OCI Object Storage?

**Answer:**

OCI Object Storage provides:

•	**Standard**

•	**Infrequent Access**

•	**Archive**

I select the appropriate tier based on the **data access pattern, retention requirement, and retrieval requirement**.

________________________________________

### Q5. What is the Standard storage tier?

**Answer:**

Standard is the **frequently accessed or hot storage tier**.

I would use it for active application data, frequently accessed files, and data that needs immediate access.

________________________________________

### Q6. What is the Infrequent Access storage tier?

**Answer:**

Infrequent Access is intended for data that is accessed less frequently than Standard.

It provides lower storage cost but has **minimum storage duration and retrieval-fee considerations**.

I would use it when data is still expected to be available online but is accessed less frequently.

________________________________________

### Q7. What is the Archive storage tier?

**Answer:**

Archive is designed for **long-term retention of rarely accessed data**.

For example:

•	Historical records

•	Compliance data

•	Long-term backups

Archive data is not immediately accessible; it must be **restored before it can be accessed**.

________________________________________

### Q8. What is PAR?

**Answer:**

PAR stands for **Pre-Authenticated Request**.

It provides controlled access to an Object Storage **object, bucket, or objects matching a prefix** without requiring the consumer to have OCI 
credentials.

The access is provided through a generated URL.

________________________________________

### Q9. Why would you use PAR?

**Answer:**

I would use PAR when I need to provide **temporary or controlled access** to Object Storage without giving OCI credentials to the external user.

For example, if an external vendor needs to download a report for a limited period, I can create a PAR with the required access and expiration.
________________________________________

### Q10. What permissions can be configured with PAR?

**Answer:**

Depending on the requirement, PAR can provide:

•	**Read**

•	**Write**

•	**Read and Write**

The PAR can target:

•	A specific object

•	All objects in a bucket

•	Objects with a specific prefix

Object listing can also be enabled where applicable.

________________________________________

### Q11. What happens when a PAR expires?

**Answer:**

Once the configured expiration time is reached, the PAR can no longer be used.

The user would need a new PAR if access is still required.

________________________________________

### Q12. What is the basic structure of OCI Object Storage?

**Answer:**

The basic structure is:

```
Object Storage
      ↓
    Bucket
      ↓
   Objects
```

The **bucket is the logical container**, while the **object is the actual data**.
________________________________________

### Q13. How would you choose an Object Storage tier?

**Answer:**

I would consider:

1.	How frequently the data is accessed.

2.	Whether immediate access is required.

3.	How long the data must be retained.

4.	Retrieval requirements and associated costs.

5.	Whether Lifecycle Management can automatically move the data to another tier.

For example:

**Frequently accessed → Standard**

**Less frequently accessed but online → Infrequent Access**

**Rarely accessed long-term data → Archive**

________________________________________

### Q14. Can a PAR be created for both an Object and a Bucket?

**Answer:**

Yes.

I can create a PAR for:

•	A specific object

•	All objects in a bucket

•	Objects matching a specific prefix

The access permissions depend on the requirement.

________________________________________

### Q15. What is the difference between an Object PAR and a Bucket PAR?

**Answer:**

An **Object PAR** provides access to a specific object.

A **Bucket PAR** can provide access to objects within the bucket according to the configured permissions.

I would choose the narrowest scope required by the business requirement.

________________________________________

### Q16. What should you consider while creating a PAR?

**Answer:**

Before creating a PAR, I would verify:

•	**Target resource**

•	**Required access type**

•	**Expiration time**

•	**Whether object listing is required**

•	**Whether the access scope should be limited to a specific prefix**

I would avoid giving broader access than required.

________________________________________

### Q17. Why should a PAR URL be treated as sensitive?

**Answer:**

A PAR URL itself provides access to the resource according to its configured permissions.

Therefore, I would treat the URL as **sensitive information**, avoid sharing it unnecessarily, and keep the expiration period as short as 
practically required.

________________________________________

### Q18. What is Lifecycle Management?

**Answer:**

Object Storage Lifecycle Management automatically performs actions on objects based on configured rules.

For example, I can configure a rule to:

**Standard → Infrequent Access**

or:

**Standard/Infrequent Access → Archive**

or configure automatic deletion when appropriate.

________________________________________

### Q19. What is a Lifecycle Rule?

**Answer:**

A Lifecycle Rule defines **when and what action** should be performed on objects.

The rule can use conditions such as:

•	Object age

•	Object prefix/filter

and can perform actions such as tier transition or deletion.

________________________________________

### Q20. What can Lifecycle Rules be used for?

**Answer:**

Lifecycle Rules can be used to:

•	Move objects to **Infrequent Access**

•	Move objects to **Archive**

•	Automatically **delete objects** after the required period

This helps automate storage management and retention-related operations.

________________________________________

### Q21. What is the difference between Lifecycle and Retention?

**Answer:**

**Lifecycle** controls what happens to objects as they age.

For example:

```
Standard
   ↓
Infrequent Access
   ↓
Archive
   ↓
Delete
```

**Retention** protects objects from modification or deletion for a defined retention period.

So:

**Lifecycle = Object management**

**Retention = Object protection**

________________________________________

### Q22. What is a Retention Rule?

**Answer:**


A **Retention Rule** protects objects from being updated, overwritten, or deleted for the configured retention period.

It is useful for:

•	Compliance

•	Regulatory requirements

•	Audit data

•	Financial records

•	Legal requirements

Retention Rules are applied at the **bucket level**.

________________________________________

### Q23. When would you use a Retention Rule instead of a Lifecycle Rule?


**Answer:**

If the requirement is:

"These objects must not be deleted or modified for 7 years."

I would use a **Retention Rule**.

If the requirement is:

"Move logs to Archive after 90 days."

I would use a **Lifecycle Rule**.

________________________________________

### Q24. A user cannot access an Object Storage object. How would you troubleshoot it?

**Answer:**

I would troubleshoot it layer by layer.

First, I would verify that:

1.	The **bucket exists**.

2.	The **object exists**.

3.	I identify the access method:

o	IAM authentication

o	PAR

o	Public access, if applicable

4.	I verify the required **IAM permissions**.

5.	I verify the bucket/object access configuration.

6.	If PAR is being used, I check:

o	Target

o	Permission

o	Expiration

o	URL

I would also check whether the user's access or the PAR creator's permissions have changed.

________________________________________

### Q25. A PAR URL is not working. What would you check?

**Answer:**

I would check:

1.	Whether the PAR has **expired**.

2.	Whether the PAR target is correct.

3.	Whether the required permission was configured.

4.	Whether the URL is complete.

5.	Whether the PAR still exists.

6.	Whether the PAR creator still has the required permissions.

A PAR can stop working if its creator loses the required permissions or is deleted.

________________________________________


### Q26. A user cannot upload an object using a PAR. What would you check?

**Answer:**

I would verify that the PAR has **Write** permission.

I would also verify that the PAR scope allows the target object or prefix.

If OCI authentication is being used instead of PAR, I would check the relevant **IAM policy and object permissions**.

For a PAR creator, the appropriate permissions for creating/overwriting objects are also required.

________________________________________

### Q27. An object was unexpectedly moved to Archive. How would you troubleshoot it?

**Answer:**

I would check:

1.	Current object storage tier.

2.	Lifecycle Policy.

3.	Lifecycle Rule status.

4.	Object age.

5.	Object prefix/filter conditions.

6.	Configured transition action.

This would help me determine which Lifecycle Rule caused the transition.

________________________________________

### Q28. An object was automatically deleted. What would you check?

**Answer:**

I would check the configured **Lifecycle Policy**.

I would verify:

•	Whether a DELETE action exists.

•	Object age.

•	Prefix/filter conditions.

•	Whether the rule is enabled.

•	Whether object versioning is involved.

I would also check whether the object is protected by a Retention Rule.

Lifecycle policies require appropriate Object Storage service permissions to archive/delete objects on the customer's behalf.

________________________________________

### Q29. An object cannot be deleted. What would you check?

**Answer:**

I would first check whether a **Retention Rule** is active on the bucket.

If the object is still within its retention period, deletion or modification may not be allowed.

I would also check whether the retention rule is locked.

________________________________________

### Q30. Would you use PAR for permanent application access?

**Answer:**

I would first evaluate the requirement.

For long-term application-to-Object-Storage access, I would normally prefer an appropriate **IAM-based authentication mechanism**, such as a 
dynamic group or other supported identity mechanism, rather than sharing a PAR URL as a permanent credential.

PAR is better suited to **controlled, time-bound access**.

________________________________________

### Q31. Scenario: Temporary External File Sharing

**Question:**

An application team wants to share an Object Storage file with an external team for a limited period without giving them OCI credentials. How 
would you implement this?

**Answer:**

I would use a **Pre-Authenticated Request**.

My approach would be:

1.	Identify the required object.

2.	Create a PAR with the required access type.

3.	Configure an appropriate expiration time.

4.	Verify the PAR.

5.	Share the generated URL securely with the external team.

6.	After the requirement is completed, I can revoke the PAR if necessary.

I would avoid creating a broader bucket-level PAR when an object-level PAR is sufficient.

________________________________________

### Q32. Scenario: PAR Access Failure

**Question:**

An external user reports that a previously working PAR URL is no longer working. How would you troubleshoot it?

**Answer:**

I would check the issue in this order:


```
PAR exists?
     ↓
Expired?
     ↓
Correct target?
     ↓
Correct permission?
     ↓
URL complete?
     ↓
PAR creator still has required permissions?
```

If the PAR has expired, I would create a new PAR with the required configuration.

If the creator's permissions changed or the creator was deleted, I would also address that issue because it can invalidate the PAR.

________________________________________

### Q33. Scenario: Application Logs Should Move to Archive

**Question:**

Application logs are frequently accessed initially but rarely accessed after a certain period. How would you manage them?

**Answer:**

I would use **Object Storage Lifecycle Management**.

For example:


```
Application Logs
       ↓
Standard
       ↓
After defined period
       ↓
Archive
```

I would configure the Lifecycle Rule based on the organization's retention and access requirements.

Before implementing it in production, I would verify the rule scope and ensure the required Object Storage service permissions are configured.

________________________________________

### Q34. Scenario: Automatic Deletion of Temporary Files

**Question:**

Temporary application files should be automatically deleted after a defined period. How would you implement this?

**Answer:**

I would configure an **Object Storage Lifecycle Rule** with a DELETE action.

For example:


```
Temporary Files
       ↓
Lifecycle Rule
       ↓
Defined number of days
       ↓
Automatic deletion
```

I would ensure the rule targets only the intended objects, for example by using an appropriate prefix/filter.


I would test the rule carefully before applying it to production data.
________________________________________

### Q35. Scenario: Compliance Data Must Not Be Deleted

**Question:**

An organization needs to ensure that certain objects cannot be deleted or modified for a defined period. Which Object Storage feature would you 
use?

**Answer:**

I would use a **Retention Rule**.

For example:


```
Compliance Data
       ↓
Retention Rule
       ↓
7 Years
       ↓
Protected from modification/deletion
```

I would configure the retention requirement according to the organization's compliance policy.
________________________________________

### Q36. Scenario: Same Bucket, Different Data Requirements

**Question:**

A bucket contains active application data, historical records, and long-term backups. How would you manage the storage efficiently?

**Answer:**

I would first classify the objects based on their access pattern and retention requirement.

For example:


```
Active Data
     ↓
Standard
```


```
Less Frequently Accessed
     ↓
Infrequent Access
```

```

Long-Term / Rarely Accessed
     ↓
Archive
````

I could then use **Lifecycle Management** to automate appropriate tier transitions.

For compliance-sensitive data, I would additionally consider **Retention Rules**.
________________________________________

### Q37. Can I use PAR without giving OCI credentials?

**Answer:**

Yes.

One of the main purposes of PAR is to provide access to a bucket or object **without requiring the consumer to have OCI credentials**.

The consumer uses the generated PAR URL instead.

________________________________________

### Q38. Is PAR permanent?

**Answer:**

No.

A PAR has an **expiration time**.

Once it expires, the URL can no longer be used.

I can also delete/revoke the PAR before its expiration if the access is no longer required.

________________________________________

### Q39. What would you use if data needs to be automatically moved to Archive?

**Answer:**

I would use an **Object Storage Lifecycle Management Rule** with the **Archive** action.

For example:

```
Standard
   ↓
Lifecycle Rule
   ↓
After 90 days
   ↓
Archive
```

The exact number of days would depend on the business requirement.
________________________________________
### Q40. What would you use if data must not be deleted for a specific period?

**Answer:**

I would use a **Retention Rule**.

For example:

"Compliance files must not be modified or deleted for 7 years."

I would configure the bucket's Retention Rule according to that requirement.

________________________________________

### Q41. Can Lifecycle and Retention be used together?

**Answer:**

Yes.

They serve different purposes.

**Lifecycle** manages object transitions or deletion.

**Retention** protects objects from modification or deletion during the retention period.

So I can use both when the business requirement needs **automated lifecycle management plus data protection**.

However, I would verify the interaction of the specific rules before applying them to production data.

________________________________________

### Q42. What is your general troubleshooting approach for Object Storage access?

**Answer:**

Object Storage access troubleshooting means identifying **where the access failure is occurring** and then validating the relevant configuration.

The main areas are:

•	**Bucket** – Verify that the bucket exists and the request is targeting the correct bucket. 

•	**Object** – Verify that the required object exists and the object name/path is correct. 

•	**Access Method** – Identify whether access is through **OCI IAM authentication** or a **Pre-Authenticated Request (PAR)**. 

•	**Authorization** – Verify that the user, group, or PAR has the required access permission. 

•	**Bucket/Object Configuration** – Check relevant bucket and object-level settings that may affect access. 

•	**Lifecycle / Retention** – If applicable, verify whether lifecycle rules or retention rules are affecting the object's availability or 
modification/deletion. 

For **PAR-based access**, the important concepts are:

•	**Target** – Which object or bucket the PAR provides access to. 

•	**Permission** – Whether the PAR allows **Read, Write, or Read/Write** access. 

•	**Expiration** – Whether the PAR is still valid. 

•	**PAR URL** – Whether the URL is correct and complete. 

•	**PAR Creator** – Whether the principal that created the PAR still has the required permissions. 

For **IAM-based access**, access depends on the **user's group membership and applicable IAM policies**. The IAM policy determines what actions 
the user or group is authorized to perform on the Object Storage resources.

**In simple terms:**

**Object Storage troubleshooting is mainly about verifying the resource, access method, authentication, authorization, and any configuration that 
can affect access.**



________________________________________

### Q43. What is the most important difference between PAR, Lifecycle, and Retention?

**Answer:**

**PAR →** Provides controlled access to Object Storage without requiring the consumer's OCI credentials.

**Lifecycle →** Automatically manages object tier transitions or deletion.

**Retention →** Protects objects from modification or deletion for a defined retention period.

**Easy way to remember:**

PAR        → ACCESS

Lifecycle  → MANAGE

Retention  → PROTECT

________________________________________

### Q44. Explain OCI Object Storage in a production interview.

**Answer:**

"I use OCI Object Storage to store unstructured data such as application files, logs, backups, and documents. I organize the data using buckets 
and select the appropriate storage tier based on the access pattern and retention requirements. For temporary external access, I can use PAR with 
the required permissions and expiration. For automated storage management, I use Lifecycle Rules to transition or delete objects based on defined 
conditions. For compliance data that must not be modified or deleted for a defined period, I use Retention Rules. In production, I also 
troubleshoot Object Storage access by checking the bucket, object, authentication method, IAM permissions, PAR configuration, and relevant lifecycle or retention settings."
________________________________________
### Quick Revision



**Object Storage**

```
Object Storage
      ↓
    Bucket
      ↓
   Object
```

**Access**

IAM Authentication

       OR

Pre-Authenticated Request (PAR)

**PAR**


```
Target
   ↓
Permission
   ↓
Expiration
   ↓
Secure URL
```

**Lifecycle**


```
Object
   ↓
Lifecycle Rule
   ↓
Tier Transition
   ↓
Archive / Infrequent Access
   ↓
Delete (if configured)
```

**Retention**


```
Object
   ↓
Retention Rule
   ↓
Retention Period
   ↓
Protected from Modification / Deletion
```

**Most Important Interview Difference**

PAR        → ACCESS

Lifecycle  → MANAGE

Retention  → PROTECT

**One-Line Revision**

"I use OCI Object Storage for unstructured data, buckets to organize objects, PAR for controlled external access, Lifecycle Management for 
automated tier transition or deletion, and Retention Rules when objects must be protected from modification or deletion for a defined period."



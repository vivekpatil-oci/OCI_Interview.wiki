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

## 18. Troubleshooting

### Scenario 1: Object Cannot Be Accessed

I first verify whether the object exists in the expected bucket.

**Then I verify the access mechanism being used:**

•	OCI authentication

•	IAM permissions

•	PAR

•	Bucket/Object access configuration

If a PAR is being used, I verify that the PAR is still valid and has the required permission.



### Scenario 2: PAR URL is Not Working

**I verify:**

•	PAR has not expired

•	Correct object or bucket was selected

•	Required access permission was configured

•	PAR URL is complete and correct


If the PAR has expired or does not have the required permission, I create a new PAR with the correct configuration.



### Scenario 3: User Cannot Upload an Object

I verify whether the access method provides **write permission.**

If PAR is being used, I verify that the PAR was created with the required write capability.

If OCI authentication is being used, I verify the relevant **IAM policy and permissions.**



### Scenario 4: Object Was Moved to Archive

I first check the object's current storage tier and the configured **Lifecycle Policy Rule.**

**I verify whether the object matched the lifecycle rule based on:**

•	Object age

•	Prefix/filter

•	Configured action

If the movement was unexpected, I review the lifecycle rule configuration.



### Scenario 5: Object Was Deleted Automatically

I check the configured **Lifecycle Policy Rules** and verify whether an automatic deletion action was configured.

I also verify the object's age and whether it matched the rule conditions.



### Scenario 6: Object Cannot Be Deleted

I check whether a **Retention Rule** is protecting the object.

If the object is under an active retention period, deletion may not be allowed until the retention requirement is satisfied.



## 19. Real-Time Troubleshooting Scenario

**Scenario**

An application team wants to share an Object Storage file with an external team for a limited period without giving them OCI credentials.

**Answer**

I would use a Pre-Authenticated Request. I would create a PAR for the required object, configure the appropriate read permission and set an 
expiration time based on the requirement. I would provide the generated PAR URL to the external team. Since the PAR itself provides access 
according to its permissions, I would keep the expiration period as short as practically required.



## 20. Interview Questions

### Q1. What is Object Storage?

Object Storage is a scalable OCI storage service used to store unstructured data such as files, backups, logs, images and documents.

### Q2. What is a Bucket?

A bucket is a logical container in Object Storage where objects are stored.

### Q3. What is an Object?

An object is the actual data or file stored inside an Object Storage bucket.

### Q4. What is PAR?

PAR stands for Pre-Authenticated Request. It provides controlled access to an Object Storage resource without requiring the consumer to have OCI 
credentials.

### Q5. Why would you use PAR?

I use PAR when temporary or controlled access to an Object Storage object or bucket is required.

### Q6. What permissions can be configured with PAR?

Depending on the target and requirement, I can configure read, write, or read-and-write access.

### Q7. What happens when a PAR expires?

The PAR can no longer be used to access the resource.

### Q8. What is Lifecycle Management?

Lifecycle Management automatically manages objects based on defined rules, such as moving objects to another storage tier or deleting them after a 
specified period.

### Q9. What is a Retention Rule?

A Retention Rule protects objects from deletion or modification for a defined retention period.

### Q10. What is the difference between Lifecycle and Retention?

Lifecycle manages the object's lifecycle, such as tier movement or deletion. Retention protects the object from deletion or modification for the 
configured retention period.



## 21. Cross Questions

### Q: Can I use PAR without giving OCI credentials?

Yes. That's one of the main use cases of PAR. The consumer can access the resource using the generated PAR according to its configured 
permissions.

### Q: Is PAR permanent?

No. A PAR has an expiration time and becomes unusable after it expires.

### Q: Would you use PAR for permanent application access?

I would evaluate the requirement first. For long-term application access, I would normally prefer an appropriate OCI authentication and IAM-based 
authorization mechanism rather than relying on a temporary PAR.

### Q: What would you use if data needs to be automatically moved to Archive?

I would configure an Object Storage Lifecycle Management rule.

### Q: What would you use if data must not be deleted for a specific period?

I would use a Retention Rule.

### Q: Can Lifecycle and Retention be used together?

They serve different purposes. Lifecycle manages object transitions or deletion, while retention protects objects for the required retention 
period. I would configure them according to the data-management requirement.



## 22. Quick Revision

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



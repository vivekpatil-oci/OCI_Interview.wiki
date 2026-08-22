# Data Encryption – At Rest & In Transit

## 1. Data Encryption at Rest

**Data Encryption at Rest** means protecting data while it is stored in an OCI storage service.

**OCI supports encryption at rest for services such as:**

```
•	Block Volume 

•	Boot Volume 

•	Object Storage 

•	OCI Database 

•	File Storage 

•	Archive Storage 
```

## 2. How Encryption at Rest Works

**The basic flow is:**

```
Original Data
     ↓
Encryption
     ↓
Encrypted Data
     ↓
Stored in OCI
```

When an authorized application or user accesses the data, OCI handles the required decryption and the user receives the readable data. 

## 3. Encryption Key Options

OCI supports two approaches for encryption keys:

**Oracle-Managed Keys**

OCI manages the encryption keys automatically.

**Customer-Managed Keys**

The customer manages the encryption keys using **OCI Vault.**

**Interview Answer**

OCI provides Oracle-managed encryption by default, and customer-managed keys can be used when the organization requires greater control over 
encryption key management.

## 4. Encryption Algorithm

OCI commonly uses **AES-256** for encryption at rest.

It provides strong security while maintaining good encryption performance. 

**Interview Answer**

AES-256 is commonly used for encryption at rest because it provides strong security and good performance.


## 5. Block Volume Encryption

Block Volume data is stored in encrypted form.

```
Compute Instance
       ↓
Block Volume
       ↓
Encryption
       ↓
Encrypted Data
       ↓
Stored Securely
```
If someone gets direct access to the underlying storage, the stored data remains encrypted. 

**Practical Configuration**

When creating a Block Volume:

**OCI Console → Storage → Block Storage → Block Volumes → Create Block Volume**

Configure the required:

```
•	Compartment 

•	Availability Domain 

•	Volume Size 

•	Performance 
```

For encryption, use the available encryption option according to the requirement.

If customer-managed encryption is required, select the required **Vault key.**

## 6. Boot Volume Encryption

The **Boot Volume** also uses encryption at rest.

The operating system and boot data stored in the Boot Volume remain protected while stored.

```
Compute Instance
       ↓
Boot Volume
       ↓
Encrypted Storage
```

## 7. Object Storage Encryption

Objects uploaded to Object Storage are stored in encrypted form.

```
User Uploads File
       ↓
Object Storage
       ↓
Encryption
       ↓
Encrypted Object
       ↓
Stored Securely
```

The source specifically describes Object Storage files as being encrypted automatically before secure storage. 

## 8. Database Encryption

Database data is protected while stored.

```
Application
      ↓
OCI Database
      ↓
Database Files
      ↓
Encrypted Storage
```

The source includes OCI Database among the OCI services supporting encryption at rest. 


## 9. File Storage Encryption

**File Storage** is also covered under encryption at rest.

The data remains protected while it is stored in the File Storage service. 


## 10. Archive Storage Encryption

**Archive Storage** is also included under OCI encryption-at-rest protection.

The data remains encrypted while stored in the archive tier. 



## 11. Working Flow – Encryption at Rest

```
Application / User
        ↓
OCI Storage Service
        ↓
Encryption
        ↓
Encrypted Data
        ↓
Storage
```

**For example:**

```
Application
     ↓
Block Volume
     ↓
Encryption
     ↓
Encrypted Data
```

## 12. Real-Time Scenarios – Encryption at Rest

### Scenario 1: Sensitive Data Must Be Encrypted

**Scenario**

An application stores sensitive data in OCI and the security team requires the data to be protected while stored.

**Approach**

I verify that the OCI service is using **encryption at rest** and that the required encryption configuration is enabled.

**Interview Answer**

I would ensure that encryption at rest is enabled for the OCI service so that the stored data remains protected.


### Scenario 2: Customer-Managed Encryption is Required

**Scenario**

The security team requires the workload to use a customer-managed encryption key.

**Approach**

I configure the supported OCI resource to use the required **customer-managed key.**

**Interview Answer**

If customer-managed encryption is required, I configure the supported OCI resource with the required customer-managed key.

### Scenario 3: Block Volume Contains Sensitive Data

**Scenario**

A Block Volume contains sensitive application data and must be encrypted.

**Approach**

I verify the Block Volume's encryption configuration and ensure that the required encryption option is being used.

**Interview Answer**

For sensitive Block Volume data, I ensure that encryption at rest is enabled and verify the configured encryption option.

### Scenario 4: Backup Must Also Remain Protected

**Scenario**

A Block Volume is backed up and the organization requires the backup data to remain protected.

**Approach**

I verify the encryption configuration of the backup and ensure that the required encryption protection is maintained.

**Interview Answer**

I verify that the backup remains protected with the required encryption configuration so that the data is not exposed even in the backup copy.

The source specifically notes that backups remain encrypted as part of the security benefits of encryption at rest. 


## 13. Troubleshooting – Encryption at Rest

**Scenario 1: Encryption Configuration Fails**

I verify the **OCI resource configuration,** selected encryption option and any service-specific error.

I then verify whether the selected encryption configuration is supported for that resource.

**Scenario 2: Customer-Managed Encryption Cannot Be Selected**

I verify whether the OCI service supports **customer-managed encryption** and whether the required encryption option is available for that 
resource.


**Scenario 3: Resource is Not Using the Expected Encryption Configuration**

I verify the resource's **encryption settings** and confirm whether it is using the expected Oracle-managed or customer-managed encryption configuration.

**Scenario 4: Encryption Operation Fails**

I verify the **resource configuration**, selected encryption option and service-specific error.

If customer-managed encryption is involved, I also verify the related key configuration and permissions.

## 14. Security Benefits of Encryption at Rest

**Protects Stored Data**

Data remains protected while stored.

**Prevents Unauthorized Data Exposure**

Even if someone obtains access to the underlying storage, the stored information remains encrypted.

**Compliance Support**

Encryption can help meet security and compliance requirements such as **PCI-DSS, HIPAA and ISO standards.** 

**Backup Protection**

Encrypted data remains protected in backups as well. 

## 15. Encryption in Transit

**Encryption in Transit** protects data while it is moving between systems, networks or applications.

The data is encrypted before transmission and decrypted at the authorized destination. 

## 16. Where Encryption in Transit is Used

Common examples include:

```
•	HTTPS 

•	API communication 

•	Database connections 

•	SSH 

•	Secure cloud networking 
```
OCI commonly uses:

```
•	SSL/TLS 

•	RSA certificates 

•	Secure encryption algorithms 
```

## 17. Working Flow – Encryption in Transit

```
Sender
   ↓
Data Encrypted
   ↓
Secure Network Transfer
   ↓
Data Decrypted
   ↓
Receiver
```


## 18. Real-Time Scenarios – Encryption in Transit

### Scenario 1: Application Communication Must Be Secure

**Scenario**

An application communicates with another system and the communication must be encrypted.

**Interview Answer**

I would use HTTPS/TLS to encrypt the communication between the systems and protect the data while it is travelling over the network.

### Scenario 2: API Communication Must Be Encrypted

**Scenario**

An application communicates with an API and sensitive information is being exchanged.

**Interview Answer**

I would use HTTPS/TLS for the API communication so that the data exchanged between the client and API endpoint is encrypted in transit.


### Scenario 3: Database Communication Must Be Secure

**Scenario**

An application communicates with a database and the organization requires encrypted database traffic.

**Interview Answer**

I would configure the supported secure database connection using TLS/SSL so that the database traffic is encrypted while travelling between the application and database.

### Scenario 4: Secure SSH Access is Required

**Scenario**

An administrator needs to securely connect to a Compute Instance.

**Interview Answer**

For Linux administration, I use SSH, which provides secure communication between the administrator's system and the Compute Instance.

## 19. Troubleshooting – Encryption in Transit

**Scenario 1: HTTPS Connection is Failing**

I verify:

```
•	TLS configuration 

•	Certificate 

•	Certificate validity 

•	Listener 

•	Port 

•	Security List / NSG 

•	Network connectivity 
```
**Scenario 2: Secure API Connection is Failing**

I verify:

```
•	HTTPS configuration 

•	TLS settings 

•	Certificate 

•	API endpoint 

•	Port 

•	Network connectivity 
```

**Scenario 3: Secure Database Connection is Failing**

I verify:

```
•	TLS/SSL configuration 

•	Certificate 

•	Database connection configuration 

•	Required port 

•	Network connectivity 

•	Client configuration 
```

## 20. Encryption at Rest vs Encryption in Transit


**Encryption at Rest** | **Encryption in Transit**
-- | --
Protects stored data | Protects moving data
Block Volume | HTTPS
Boot Volume | TLS
Object Storage | Secure API
Database | Secure Database Connection
File Storage | SSH
Archive Storage | Secure Network Communication


**Interview Answer**

Encryption at rest protects data while it is stored, whereas encryption in transit protects data while it is moving between systems or over a 
network.


## 21. Interview Questions

### Q1. What is encryption at rest?

Encryption at rest protects data while it is stored in OCI services such as Block Volume, Object Storage and Database.

### Q2. What is encryption in transit?

Encryption in transit protects data while it is moving between systems or over a network.

### Q3. Which OCI services support encryption at rest?

Block Volume, Boot Volume, Object Storage, Database, File Storage and Archive Storage support encryption at rest.

### Q4. What is the difference between Oracle-managed and customer-managed keys?

Oracle-managed keys are managed by OCI, while customer-managed keys are managed by the customer through OCI Vault.

### Q5. Give an example of encryption at rest.

Data stored in a Block Volume in encrypted form is an example of encryption at rest.

### Q6. Give an example of encryption in transit.

HTTPS/TLS communication between a client and server is an example of encryption in transit.

### Q7. Why is encryption at rest important?

It protects stored data from unauthorized access and helps meet security and compliance requirements.

### Q8. How do you protect application traffic?

I use secure protocols such as HTTPS/TLS to encrypt the traffic while it is travelling over the network.

## 22. Cross Questions

### Q: Does encryption at rest protect network traffic?

No. Encryption at rest protects stored data. Network traffic requires encryption in transit such as TLS.

### Q: Does encryption in transit protect data stored on a disk?

No. Encryption in transit protects data during transmission. Stored data requires encryption at rest.

### Q: Why would you use customer-managed encryption?

When the organization requires greater control over encryption key management.

### Q: If someone gets direct access to the storage, can they read the data?

The data remains encrypted, so it cannot be read as normal data without the required encryption key.

### Q: What would you check if encryption configuration is failing?

I would check the resource's encryption configuration, the selected encryption option and the service-specific error. If customer-managed 
encryption is involved, I would also verify the related key configuration and permissions.

## 23. Quick Revision

**Encryption at Rest**

```
Data
 ↓
Encryption
 ↓
Encrypted Data
 ↓
Storage
```

**Remember:**

At Rest = Stored Data

**Encryption in Transit**

```
Sender
 ↓
Encryption
 ↓
Network
 ↓
Decryption
 ↓
Receiver
```

**Remember:**

In Transit = Moving Data

**Key Management**

```
Oracle-Managed Key
        ↓
OCI manages the key

Customer-Managed Key
        ↓
Customer manages through OCI Vault
```

**One-Line Interview Answer**

Encryption at rest protects stored data, while encryption in transit protects data while it is moving across the network. In OCI, I can use Oracle-managed encryption or customer-managed encryption depending on the security and key-management requirements.


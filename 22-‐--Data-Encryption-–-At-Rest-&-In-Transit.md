# Data Encryption – At Rest & In Transit

# 1. Data Encryption at Rest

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

# 15. Encryption in Transit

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

**Answer:**

Encryption at rest protects data while it is **stored** in OCI services. The data is encrypted before or while being stored, so the stored 
information remains protected from unauthorized access.

### Q2. What is encryption in transit?


**Answer:**

Encryption in transit protects data while it is **moving between systems, networks, or applications**. The data is encrypted before transmission 
and decrypted at the authorized destination.

### Q3. Which OCI services support encryption at rest?

**Answer:**

OCI services such as **Block Volume, Boot Volume, Object Storage, OCI Database, File Storage, and Archive Storage** support encryption at rest.

### Q4. What is the basic difference between encryption at rest and encryption in transit?

**Answer:**

**Encryption at rest** protects data while it is stored, whereas **encryption in transit** protects data while it is moving between systems or 
over a network.

### Q5. What encryption key options are available in OCI?

**Answer:**

OCI provides **Oracle-managed keys** and **Customer-managed keys**. Oracle manages Oracle-managed keys, while customer-managed keys are managed by 
the customer through OCI Vault.

### Q6. What is a customer-managed key?

**Answer:**

A customer-managed key is an encryption key that the customer manages through **OCI Vault**. It is used when the organization requires greater 
control over encryption key management.

### Q7. What encryption algorithm is commonly used for encryption at rest?

**Answer:**

OCI commonly uses **AES-256** for encryption at rest because it provides strong security with good encryption performance.



### Q8. How does encryption at rest work?

**Answer:**

The original data is encrypted before being stored. The encrypted data is then stored in the OCI storage service. When an authorized user or 
application accesses the data, OCI handles the required decryption and provides the readable data.

```
Original Data → Encryption → Encrypted Data → Storage
```

### Q9. How is a Block Volume protected using encryption at rest?

**Answer:**

Block Volume data is stored in encrypted form. This means that even if someone obtains direct access to the underlying storage, the stored data 
remains encrypted.

### Q10. How is Boot Volume protected?

**Answer:**

Boot Volume also uses encryption at rest, so the operating system and boot data stored in the Boot Volume remain protected while stored.

### Q11. How is Object Storage data protected?

**Answer:**

Objects uploaded to Object Storage are stored in encrypted form. The file is encrypted and then securely stored as an encrypted object.

### Q12. Give an example of encryption in transit.

**Answer:**

**HTTPS/TLS communication** between a client and server is an example of encryption in transit. Other examples include secure API communication, 
secure database connections, and SSH.

### Q13. How would you protect application-to-application communication?

**Answer:**

I would use a secure protocol such as **HTTPS/TLS** so that the data exchanged between the applications is encrypted while travelling over the 
network.

### Q14. How would you protect database traffic?

**Answer:**

I would use a supported **TLS/SSL secure database connection** so that the database traffic remains encrypted between the application and 
database.

### Q15. How would you securely connect to a Linux Compute Instance?

**Answer:**

I would use **SSH**, which provides secure communication between the administrator's system and the Compute Instance.



### Q16. Why would you use customer-managed encryption instead of Oracle-managed encryption?

**Answer:**

I would use customer-managed encryption when the organization requires greater control over **encryption key management**. The customer can manage 
the encryption key through OCI Vault according to the organization's security and compliance requirements.

### Q17. What is your approach when configuring encryption for sensitive data?

**Answer:**

I first identify the OCI service storing the sensitive data and verify that encryption at rest is enabled. If the organization requires customer-
controlled key management, I configure the supported resource with the required **customer-managed key from OCI Vault**.

I then verify that the resource is using the expected encryption configuration.

### Q18. Does encryption at rest protect data while it is travelling over the network?

**Answer:**

No. Encryption at rest protects **stored data**. Data travelling over a network requires **encryption in transit**, such as TLS/SSL or SSH.

### Q19. Does encryption in transit protect data stored on a disk?

**Answer:**

No. Encryption in transit protects data while it is being transmitted. Data stored on services such as Block Volume or Object Storage requires 
encryption at rest.

### Q20. If someone gets direct access to the underlying storage, can they read the stored data?

**Answer:**

The data remains encrypted, so it cannot be read as normal readable data without the required encryption key.

### Q21. Why is encryption at rest important in production?

**Answer:**

It protects stored data from unauthorized exposure and helps organizations meet security and compliance requirements. It also helps protect backup 
copies of encrypted data.



### Q22. Scenario: Sensitive Data Must Be Encrypted

**Question:**

An application stores sensitive data in OCI and the security team requires the data to be protected while stored. What would you do?

**Answer:**

I would verify that the OCI service storing the data supports and is using **encryption at rest**. I would also verify the required encryption 
configuration based on the organization's security requirements.

### Q23. Scenario: Customer-Managed Encryption Is Required

**Question:**

The security team requires a workload to use a customer-managed encryption key. How would you approach it?

**Answer:**

I would configure the supported OCI resource to use the required **customer-managed key from OCI Vault**. I would then verify that the resource is 
using the expected encryption configuration.

### Q24. Scenario: Block Volume Contains Sensitive Data

**Question:**

A Block Volume contains sensitive application data and must be encrypted. What would you check?

**Answer:**

I would verify the Block Volume's **encryption configuration** and ensure that the required encryption option is being used. If customer-managed 
encryption is required, I would verify the configured Vault key.

### Q25. Scenario: Backup Must Also Remain Protected

**Question:**

A Block Volume is backed up and the organization requires the backup data to remain protected. What would you verify?

**Answer:**

I would verify that the backup remains protected with the required encryption configuration so that the encrypted data remains protected in the 
backup copy as well.



### Q26. Scenario: Application Communication Must Be Secure

**Question:**

An application communicates with another system and the communication must be encrypted. What would you do?

**Answer:**

I would use **HTTPS/TLS** to encrypt the communication between the systems and protect the data while it is travelling over the network.

### Q27. Scenario: API Communication Must Be Encrypted

**Question:**

An application communicates with an API and sensitive information is being exchanged. How would you secure the communication?

**Answer:**

I would use **HTTPS/TLS** for the API communication so that the data exchanged between the client and API endpoint is encrypted in transit.

### Q28. Scenario: Database Communication Must Be Secure

**Question:**

An application communicates with a database and the organization requires encrypted database traffic. What would you do?

**Answer:**

I would configure the supported **TLS/SSL database connection** so that the database traffic is encrypted while travelling between the application 
and database.

### Q29. Scenario: Secure SSH Access Is Required

**Question:**

An administrator needs to securely connect to a Compute Instance. How would you handle it?

**Answer:**

For Linux administration, I would use **SSH**, which provides secure communication between the administrator's system and the Compute Instance.



### Q30. Scenario: Encryption Configuration Fails

**Question:**

An encryption configuration is failing. How would you troubleshoot it?

**Answer:**

I would verify the **OCI resource configuration, selected encryption option, and service-specific error**. If customer-managed encryption is 
involved, I would also verify the related key configuration and permissions.

### Q31. Scenario: Customer-Managed Encryption Cannot Be Selected

**Question:**

A customer-managed encryption option is not available for an OCI resource. What would you check?

**Answer:**

I would first verify whether the OCI service supports **customer-managed encryption** and whether the required encryption option is available for 
that specific resource.

### Q32. Scenario: Resource Is Not Using the Expected Encryption Configuration

**Question:**

A resource is expected to use customer-managed encryption, but it appears to be using a different encryption configuration. How would you 
troubleshoot it?

**Answer:**

I would verify the resource's **encryption settings** and confirm whether it is using the expected Oracle-managed or customer-managed encryption 
configuration.

### Q33. Scenario: Encryption Operation Fails

**Question:**

An encryption operation fails for an OCI resource. What would you check?

**Answer:**

I would verify the **resource configuration, selected encryption option, and service-specific error**. If customer-managed encryption is involved, 

I would additionally check the related **key configuration and permissions**.


### Q34. Scenario: HTTPS Connection Is Failing

**Question:**

An HTTPS connection is failing. What would you check?

**Answer:**

I would troubleshoot the connection layer by layer by checking the **TLS configuration, certificate, certificate validity, listener, port, 
Security List/NSG, and network connectivity**.

### Q35. Scenario: Secure API Connection Is Failing

**Question:**

An application's secure API connection is failing. How would you troubleshoot it?

**Answer:**

I would verify the **HTTPS configuration, TLS settings, certificate, API endpoint, port, and network connectivity**. This helps determine whether 
the issue is with the secure communication configuration or the underlying network path.

### Q36. Scenario: Secure Database Connection Is Failing

**Question:**

A secure database connection is failing. What would you check?

**Answer:**

I would verify the **TLS/SSL configuration, certificate, database connection configuration, required port, network connectivity, and client 
configuration**.



### Q37. What is your general troubleshooting approach for encryption at rest?

**Answer:**

I would start with the **OCI resource configuration** and verify whether encryption at rest is enabled and whether the expected encryption option 
is selected.

If customer-managed encryption is involved, I would then verify the **Vault key configuration and permissions**. Finally, I would check the 
service-specific error to identify the exact point of failure.

```
OCI Resource → Encryption Configuration → Key Configuration → Permissions → Service Error.
```

### Q38. What is your general troubleshooting approach for encryption in transit?

**Answer:**

I would troubleshoot from the secure communication configuration toward the network path. I would verify the **TLS/SSL configuration, certificate, 
endpoint/listener, port, Security List/NSG, and network connectivity**.

```
TLS/SSL → Certificate → Endpoint/Listener → Port → Security List/NSG → Network Connectivity.
```

### Q39. How would you differentiate an at-rest encryption issue from an in-transit encryption issue?

**Answer:**

I first identify whether the problem occurs while the data is **stored** or while it is **being transmitted**.

If the issue involves stored data or storage encryption, I investigate **encryption at rest and key configuration**. If the issue involves HTTPS, 
API, database, or SSH communication, I investigate **TLS/SSL, certificates, ports, and network connectivity**.



### Q40. Why would you use customer-managed encryption?

**Answer:**

I would use customer-managed encryption when the organization requires **greater control over encryption key management**.

### Q41. Is encryption at rest enabled only for Block Volume?

**Answer:**

No. The source covers **Block Volume, Boot Volume, Object Storage, Database, File Storage, and Archive Storage** as services supporting encryption 
at rest.

### Q42. Is HTTPS an example of encryption at rest?

**Answer:**

No. HTTPS/TLS is an example of **encryption in transit** because it protects data while it is travelling between systems.

### Q43. Is SSH encryption at rest or in transit?

**Answer:**

SSH is an example of **encryption in transit** because it provides secure communication between the administrator's system and the Compute 
Instance.

### Q44. Does encryption at rest protect backups?

**Answer:**

Yes. The source specifically states that encrypted data remains protected in backups as well.

### Q45. What is the one-line interview answer for encryption at rest vs in transit?

**Answer:**

Encryption at rest protects stored data, while encryption in transit protects data while it is moving across the network.

### Q46. How would you explain OCI data encryption in a 3.5-year experience interview?

**Answer:**

In OCI, I consider encryption in two areas: **at rest and in transit**. Encryption at rest protects data stored in services such as Block Volume, 
Object Storage, and Database. Encryption in transit protects communication using secure protocols such as **HTTPS/TLS and SSH**.

For encryption at rest, OCI can use **Oracle-managed keys by default or customer-managed keys through OCI Vault** when greater key-management 
control is required.


## 22. Quick Revision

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


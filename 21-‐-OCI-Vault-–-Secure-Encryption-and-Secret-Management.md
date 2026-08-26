# OCI Vault – Secure Encryption and Secret Management

## 1. What is OCI Vault?

OCI Vault is a secure service used to manage **encryption keys** and protect sensitive data used by OCI resources such as Compute instances and applications.

**It is mainly used for:**

```
•	Managing encryption keys 

•	Encrypting data 

•	Key rotation 

•	Protecting sensitive information 

•	Controlling access to encryption keys 
```

OCI Vault helps protect sensitive data and provides centralized control over encryption keys. 

## 2. Why Vault is Important in OCI

**OCI Vault helps organizations:**

```
•	Protect sensitive data 

•	Control access to encryption keys 

•	Support security and compliance requirements 

•	Reduce the risk of unauthorized data access 

•	Manage encryption centrally 

•	Rotate encryption keys when required 
```
## 3. Components of OCI Vault

**3.1 Vault**

A **Vault** is a secure container used to manage encryption keys and related security resources.

It provides centralized security management for encryption resources. 

**Types of Vault**

**Default Vault**

•	Shared infrastructure 

•	Lower cost 

•	Suitable for normal workloads 

**Virtual Private Vault**

•	Provides a dedicated HSM partition 

•	Provides stronger isolation 

•	Suitable for sensitive or enterprise workloads 

The vault type must be selected when creating the Vault and cannot be changed later. 



## 4. Master Encryption Key

A **Master Encryption Key (MEK)** is a key used to protect encryption keys and secure cryptographic operations 

It provides centralized control over encryption.

**Main Uses**

•	Protecting Data Encryption Keys 

•	Encryption control 

•	Key rotation 
•	Centralized key management 

## 5. Data Encryption Key

A **Data Encryption Key (DEK)** is used to encrypt the actual data.

**The basic encryption model is:**

```
Application Data
      ↓
     DEK
      ↓
Encrypted Data


DEK
 ↓
Protected by MEK
```

This approach is known as **Envelope Encryption.**

**Interview Answer**

The Data Encryption Key encrypts the actual data, while the Master Encryption Key protects the Data Encryption Key. This is called envelope 
encryption.



## 6. Key Versions

A key can have multiple versions.

**Key versions are mainly used for:**

•	Key rotation 

•	Security improvements 

•	Compliance requirements 

When a key is rotated, a new key version can be used while older versions may still be required for existing encrypted data. 



## 7. Symmetric Keys

A **Symmetric Key** uses the same key for encryption and decryption.

```
        Same Key

       ↙       ↘
   Encrypt    Decrypt
```

OCI supports **AES** symmetric keys. 

**Interview Answer**

Symmetric encryption uses the same key for encryption and decryption. AES is commonly used for symmetric encryption.


## 8. Asymmetric Keys

An **Asymmetric Key** uses two different keys:

•	Public Key 

•	Private Key 

```
Public Key
    ↓
Encryption
```

```
Private Key
    ↓
Decryption
```

OCI supports asymmetric algorithms such as **RSA** and **ECDSA.** 

**Interview Answer**

Asymmetric encryption uses a public and private key. It is commonly used for authentication, digital signatures and secure communication.


## 9. Symmetric vs Asymmetric


**Symmetric   Key** | **Asymmetric   Key**
-- | --
Uses one key | Uses public   and private keys
Same key for   encryption and decryption | Different   keys for cryptographic operations
Faster | Relatively   slower
Suitable for   large data encryption | Commonly used   for authentication and digital signatures
AES | RSA / ECDSA


## 10. HSM Protection Mode

**HSM** stands for **Hardware Security Module.**

With HSM protection, the key is stored and cryptographic operations are performed inside an HSM. 

**Use Cases**

•	Sensitive workloads 

•	Strong security requirements 

•	Compliance requirements 

•	Hardware-backed key protection 



## 11. Software Protection Mode

With **Software protection**, the key is stored and cryptographic operations are performed using the Vault service's software infrastructure. 

**Use Cases**

•	Normal workloads 

•	Cost-sensitive environments 

•	Workloads that do not require HSM-specific protection 

**Interview Answer**

HSM provides hardware-backed key protection, while Software protection uses software-based key protection. I choose the protection mode based on 
the workload's security and compliance requirements.



## 12. OCI Vault Architecture

```
+------------------------+

| OCI Compute Instance   |
| Application            |
+------------------------+
            |
            | Encryption / Key Request
            ↓
+------------------------+
| OCI Vault              |
|                        |
| Encryption Keys        |
| Master Encryption Key  |
+------------------------+
            |
            ↓
+------------------------+
| Protected Data /       |
| OCI Resource           |
+------------------------+
```

### 13. Oracle-Managed Keys vs Customer-Managed Keys

**Oracle-Managed Keys**

Oracle manages the encryption keys and their lifecycle.

They require less customer management.

**Customer-Managed Keys**

The customer creates and controls the keys through OCI Vault.

**The customer has greater control over:**

```
•	Key access 

•	Key rotation 

•	Security policies 
```

**Interview Answer**

Oracle-managed keys are managed by OCI, while customer-managed keys are created and controlled by the customer through OCI Vault. Customer-managed keys provide greater control over key access and rotation.

## 14. Create a Vault

### Step 1 – Open Vault

Go to: **OCI Console → Identity & Security → Key Management → Vault**

## Step 2 – Select Compartment

Select the required **Compartment.**

Click **Create Vault.**

### Step 3 – Configure Vault

**Provide:**

```
•	Vault Name 

•	Vault Type 
```

Choose **Virtual Private Vault** if a dedicated HSM partition is required.

Click **Create Vault.** 

## 15. Create Master Encryption Key

Open the created Vault.

Go to: **Master Encryption Keys → Create Key**

**Configure:**

```
•	Compartment 

•	Protection Mode 

•	Key Name 

•	Key Shape – Algorithm 

•	Key Shape – Length 
```

**For a symmetric encryption key, select:**

```
Algorithm : AES

Length    : 256 bits
```
Click **Create Key.**

OCI requires the protection mode to be selected when the key is created, and it cannot be changed later. 


## 16. Key Working Flow

```
Application / OCI Resource
          ↓
      Data Encryption
          ↓
           DEK
          ↓
    Encrypted Data
      

DEK
 ↓
Protected by Master Encryption Key
```


# OCI Secret Management

**Important:** Secrets are now managed through the dedicated **Secrets Management** service under **Identity & Security.** The current OCI console 
provides a separate Secrets Management experience for creating and managing secrets. 

## 17. What is OCI Secret Management?

OCI Secret Management is used to securely **store, manage, retrieve and rotate sensitive values.**

**Examples:**

```
•	Database passwords 

•	API keys 

•	Authentication tokens 

•	SSH keys 

•	Certificates 
```

Storing these values in Secret Management is safer than keeping them directly in application code or configuration files. 

**Interview Answer**

OCI Secret Management is used to securely store and manage sensitive information such as database passwords, API keys and authentication tokens. It helps us avoid hardcoding credentials in applications.

## 18. Secret Management Console

Go to: **OCI Console → Identity & Security → Secrets Management**

**From here, you can manage:**

```
•	Secrets 

•	Secret Versions 

•	Secret Content 

•	Secret Rotation 

•	Secret Rules 
```
## 19. Create a Secret

### Step 1 – Open Secrets

Go to: **Identity & Security → Secrets Management → Secrets**

### Step 2 – Select Compartment

Select the required **Compartment.**

### Step 3 – Create Secret

Click **Create Secret.**

### Step 4 – Configure Secret

**Provide:**

```
•	Secret Name 

•	Description 

•	Vault 

•	Master Encryption Key 

•	Secret Content 
```
The encryption key must be a **symmetric key in the same Vault**. Asymmetric keys cannot be used to create a Secret. 

## 20. Secret Content

There are two main ways to provide Secret content.

**Manual Secret Generation**

We provide the value manually.

**Example:**

```
Secret Name:DB_PASSWORD

Secret Content:<Database Password>
```
**Automatic Secret Generation**

OCI can generate supported secret content automatically, such as:

```

•	Passphrases 

•	SSH Keys 

•	Bytes 
```
Click **Create Secret** after completing the configuration.

## 21. Secret Version

When a Secret is created, OCI automatically assigns a **Secret Version.**

**Example:**

```
DB_PASSWORD
    |
    └── Version 1
          |
          └── Current Password
```

**When the secret is rotated:**

```
DB_PASSWORD
    |
    ├── Version 1 → Old Password
    |
    └── Version 2 → New Password
```

The **Secret OCID remains the same**, while the secret content can change through new versions. 


## 22. Update / Rotate a Secret

If the database password changes, create a **new Secret Version** containing the updated password.

**Working flow:**

```
Old Password
     ↓
Version 1
     ↓
Password Rotation
     ↓
New Password
     ↓
Version 2
```

When updating Secret content through the Console, OCI requires creating a new secret version. 

**Interview Answer**

When a secret needs to be rotated, I create a new secret version with the updated value and make sure the application retrieves the current version.

## 23. IAM Access to Secret

Creating a Secret does **not** automatically give access to every user or Compute Instance.

The required **IAM permissions** must be configured.

**The access flow is:**

```
Compute Instance
       ↓
Application
       ↓
IAM Authorization
       ↓
Secret Management
       ↓
Secret
       ↓
Current Secret Version
```

OCI documentation also requires appropriate IAM permissions for secret operations. 

**Interview Answer**

The application or workload needs the required IAM permissions to access the Secret. Creating the Secret alone does not grant access to every resource.

## 24. Secret Management with Compute

**Scenario**


An application running on a Compute Instance needs a database password.

Instead of storing:

DB_PASSWORD=MyPassword123

inside the application configuration, I store the password in **Secret Management.**

The application retrieves the secret when required.

**Working Flow**

```
Compute Instance
       ↓
Application
       ↓
IAM Authorization
       ↓
Secret Management
       ↓
Secret Version
       ↓
Database Password
       ↓
Database
```

This avoids hardcoding sensitive credentials.

## 25. Secret Rules

Secret Management supports rules that can control how secret contents are used.

**Secret Reuse Rule**

Controls whether the same secret content can be reused across different versions.

**Secret Expiry Rule**

Controls how long secret content can remain valid and can restrict retrieval after expiration. 

For production workloads, these rules can be used according to the organization's security and compliance requirements.



## 26. Secret Management Troubleshooting

### Scenario: Application Cannot Access the Secret**

**I verify:**



•	Correct Compartment 

•	Correct Vault 

•	Correct Secret 

•	Secret Lifecycle State 

•	Secret Version 


•	IAM Permissions 

•	Application configuration 


The first important area is whether the workload has the required **IAM permissions** to access the Secret.


### Scenario: Secret Was Rotated but Application Uses the Old Value

**I verify:**



•	Which Secret Version the application is retrieving 

•	Whether the application is caching the old value 

•	Whether the new secret value is correct 

•	Whether the application has permission to access the current version 



### Scenario: Secret Creation Fails

**I verify:**


•	Correct Compartment 

•	Correct Vault 

•	Correct Master Encryption Key 

•	Key is symmetric 

•	Required IAM permissions 

•	Vault and key are available 

A Secret cannot be created using an asymmetric key. 


## 27. Vault vs Secret Management

**OCI   Vault / Key Management** | **Secret   Management**
-- | --
**Encryption   key management** | **Sensitive   value management**
Manages   master encryption keys | Manages   passwords and tokens
Key versions   and rotation | Secret   versions and rotation
HSM /   Software key protection | Secure secret   storage and retrieval
Used by OCI   resources for encryption | Used by   applications/services for credentials

**Interview Answer**

OCI Vault is mainly used for encryption key management, while Secret Management is used to securely store and manage sensitive values such as passwords, API keys and tokens.


## 28. Working Flow – Secret Management

```
Application
      ↓
IAM Authorization
      ↓
Secret Management
      ↓
Secret
      ↓
Current Secret Version
      ↓
Password / API Key / Token
      ↓
Application
```

## 29. Complete Security Flow

```
                    OCI Security
                         |
          +--------------+--------------+
          |                             |
     OCI Vault                    Secret Management
          |                             |
   Encryption Keys              Passwords / Tokens
          |                             |
     MEK / DEK                  Secret Versions
          |                             |
          +--------------+--------------+
                         |
                    OCI Compute
                         |
                    Application
                         |
                 Database / API
```

## 30. Interview  Question & Answers 


### Q1. What is OCI Vault?

**Answer:**

OCI Vault is a managed service used to securely manage encryption keys and protect sensitive data used by OCI resources and applications. It 
provides centralized control over encryption keys, key rotation, and access to keys.

### Q2. What is a Master Encryption Key (MEK)?

**Answer:**

A Master Encryption Key is a key used to **protect Data Encryption Keys (DEKs)** and provide centralized control over encryption operations and 
key rotation.

### Q3. What is a Data Encryption Key (DEK)?

**Answer:**

A Data Encryption Key is used to **encrypt the actual data**. The DEK is then protected by the Master Encryption Key. This approach is called 
**Envelope Encryption**.

### Q4. What is Envelope Encryption?

**Answer:**

In envelope encryption, the **DEK encrypts the actual data**, while the **MEK protects the DEK**. This separates data encryption from centralized 
key management.

### Q5. What is a symmetric key?

**Answer:**

A symmetric key uses the **same key for encryption and decryption**. OCI supports symmetric algorithms such as **AES**.

### Q6. What is an asymmetric key?

**Answer:**

An asymmetric key uses two different keys: a **public key and a private key**. OCI supports asymmetric algorithms such as **RSA and ECDSA**.

### Q7. What is HSM?

**Answer:**

HSM stands for **Hardware Security Module**. With HSM protection, the key is stored and cryptographic operations are performed inside the HSM, 
providing hardware-backed key protection.

### Q8. What is the difference between HSM and Software protection?

**Answer:**

HSM protection provides hardware-backed key protection, while **Software protection** uses the Vault service's software infrastructure for key 
storage and cryptographic operations. The choice depends on security, compliance, and workload requirements.

### Q9. What is Secret Management?

**Answer:**

OCI Secret Management is used to securely **store, manage, retrieve, and rotate sensitive values** such as database passwords, API keys, 
authentication tokens, SSH keys, and certificates.

### Q10. What is a Secret Version?

**Answer:**

A Secret Version represents a specific version of secret content. When a secret is rotated, a new version is created while the Secret OCID remains 
the same.



### Q11. What are the types of OCI Vault?

**Answer:**

The document covers **Default Vault** and **Virtual Private Vault**.

Default Vault uses shared infrastructure and is suitable for normal workloads, while Virtual Private Vault provides a dedicated HSM partition and stronger isolation for sensitive or enterprise workloads.

### Q12. Can the Vault type be changed after creation?

**Answer:**

No. The Vault type is selected during creation and cannot be changed later.

### Q13. What is key rotation?

**Answer:**

Key rotation means creating and using a **new key version** for cryptographic operations while older key versions may still be required for 
existing encrypted data. It is used for security and compliance requirements.

### Q14. What is the difference between Oracle-managed keys and Customer-managed keys?

**Answer:**

Oracle-managed keys are managed by OCI, while **Customer-managed keys** are created and controlled by the customer through OCI Vault. Customer-
managed keys provide greater control over key access and rotation.

### Q15. When would you use a Customer-managed key?

**Answer:**

I would use a Customer-managed key when the organization requires greater control over **key access, key rotation, and security policies**.

### Q16. What is the basic encryption flow using OCI Vault?

**Answer:**

The application or OCI resource uses a **Data Encryption Key to encrypt the actual data**. The DEK is then protected by the **Master Encryption 
Key** managed through OCI Vault.

**Application / OCI Resource → DEK → Encrypted Data**

**DEK → MEK → Protected DEK.**



### Q17. Why do you use Secret Management?

**Answer:**

I use Secret Management to avoid storing sensitive credentials directly in application code or configuration files. It provides secure storage and 
management of values such as database passwords, API keys, and authentication tokens.

### Q18. Does creating a Secret automatically give Compute access?

**Answer:**

No. Creating a Secret does not automatically grant access to users or Compute Instances. The workload or application needs the appropriate **IAM 
permissions** to retrieve the Secret.

### Q19. What is the access flow for a Compute Instance retrieving a Secret?

**Answer:**

The application running on the Compute Instance requests the Secret. IAM authorizes the request, and the application retrieves the required Secret 
and its current version.

```
Compute Instance → Application → IAM Authorization → Secret Management → Secret → Current Secret Version.
```

### Q20. How do you rotate a Secret?

**Answer:**

When the sensitive value changes, I create a **new Secret Version** containing the updated value and ensure that the application retrieves the 
current version.

### Q21. Can you create a Secret using an RSA key?

**Answer:**

No. Secret creation requires a **symmetric encryption key in the same Vault**. An asymmetric key cannot be used to create a Secret.

### Q22. What are Secret Rules?

**Answer:**

Secret Rules control how secret contents can be used. The document covers **Secret Reuse Rule** and **Secret Expiry Rule**, which can be used 
according to security and compliance requirements.



### Q23. What is the difference between OCI Vault and Secret Management?

**Answer:**

OCI Vault is mainly used for **encryption key management**, while Secret Management is used for **secure storage and management of sensitive 
values** such as passwords, API keys, and tokens.

**Vault →** Encryption Keys

**Secret Management →** Sensitive Values

**IAM →** Access Control.

### Q24. Why don't you store a database password directly on a Compute Instance?

**Answer:**

Storing credentials directly in application configuration or on the Compute Instance increases the security risk. I would store the password in 
**Secret Management** and allow the application to retrieve it securely using IAM permissions.

### Q25. What would you check if an application cannot access a Secret?

**Answer:**

I would verify the **Compartment, Vault, Secret, Secret lifecycle state, Secret Version, IAM permissions, and application configuration**. IAM permissions are one of the first areas I would verify because creating the Secret alone does not grant access.

### Q26. What would you check if the application still uses the old password after Secret rotation?

**Answer:**

I would verify which **Secret Version** the application is retrieving and check whether the application is caching the old value. I would also 
verify that the new secret value is correct.

### Q27. What would you check if Secret creation fails?

**Answer:**

I would verify the **Compartment, Vault, Master Encryption Key, key type, key state, and IAM permissions**. I would specifically verify that the 
encryption key is a symmetric key in the same Vault.

### Q28. What would you check if an OCI resource cannot find the required Customer-managed key?

**Answer:**

I would verify the **Compartment, Vault, key type, key state, and required IAM permissions** to determine why the key is not available for 
selection.



### Q29. Scenario: Application Requires Customer-Managed Encryption

**Question:**

An application requires its data to be encrypted using a customer-managed encryption key. How would you approach it?

**Answer:**

I would create or use an existing **OCI Vault**, create a **Master Encryption Key**, and configure the supported OCI resource to use that 
customer-managed key for encryption.

This provides the organization greater control over encryption key management.

### Q30. Scenario: Encryption Operation Is Failing

**Question:**

An OCI resource is configured with a customer-managed key, but the encryption operation is failing. How would you troubleshoot it?

**Answer:**

I would verify the **Vault state and key state** first. Then I would check the **key version, IAM permissions, and OCI resource encryption 
configuration** to identify where the encryption operation is failing.

### Q31. Scenario: Access Denied While Using Vault Key

**Question:**

An application or OCI resource receives an Access Denied error while trying to use a Vault key. What would you check?

**Answer:**

I would check the **IAM policy and workload identity** first. Then I would verify the relevant **Compartment, Vault, and key permissions** to 
confirm that the workload has the required authorization to use the key.

### Q32. Scenario: Key Rotation Is Required

**Question:**

The security team asks to rotate an encryption key. How would you approach it?

**Answer:**

I would verify the current **key version** and follow the organization's key rotation process to create and use the new key version. Existing 
encrypted data may still require older key versions according to the key lifecycle requirements.

### Q33. Scenario: HSM Protection Is Required

**Question:**

The security team requires hardware-backed protection for encryption keys. What would you use?

**Answer:**

I would use **HSM protection** based on the organization's security and compliance requirements because HSM provides hardware-backed key 
protection.

### Q34. Scenario: Organization Requires Greater Control Over Encryption Keys

**Question:**

The organization wants control over encryption key creation, access, and rotation. What would you use?

**Answer:**

I would use **Customer-managed keys through OCI Vault** because they provide greater control over key access, rotation, and lifecycle management.



### Q35. Scenario: Application Requires a Database Password

**Question:**

An application running on a Compute Instance requires a database password. How would you implement it securely?

**Answer:**

I would store the database password in **OCI Secret Management** instead of hardcoding it in the application. Then I would configure the required 
IAM permissions so the application can securely retrieve the Secret at runtime.

The flow is:

```
Compute Instance → Application → IAM Authorization → Secret Management → Secret Version → Database Password → Database.
```

### Q36. Scenario: Secret Rotation Is Required

**Question:**

The database password needs to be changed due to a security or password rotation requirement. What would you do?

**Answer:**

I would create a **new Secret Version** containing the updated password and ensure that the application retrieves the current Secret Version.

### Q37. Scenario: Compute Cannot Access Secret

**Question:**

An application running on a Compute Instance cannot retrieve a Secret. How would you troubleshoot it?

**Answer:**

I would first verify the **Secret, Vault, and Secret Version**. Then I would check the **IAM policy and the identity of the Compute Instance or 
application**. If the permissions are correct, I would verify the application configuration and confirm that it is requesting the correct Secret.

### Q38. Scenario: Application Still Uses Old Password After Rotation

**Question:**

The database password was rotated, but the application is still using the old password. What would you check?

**Answer:**

I would check which **Secret Version** the application is retrieving and whether the application is caching the previous value. I would also 
verify that the new password is synchronized with the database.

### Q39. Scenario: Secret Creation Fails

**Question:**

A Secret cannot be created successfully. How would you troubleshoot it?

**Answer:**

I would verify the **Compartment, Vault, Master Encryption Key, key type, key state, and IAM permissions**. I would also confirm that the 
encryption key is a symmetric key in the same Vault.

### Q40. Scenario: Application Is Using the Wrong Secret

**Question:**

The application is retrieving a Secret, but it is receiving an unexpected value. How would you troubleshoot it?

**Answer:**

I would verify the **Secret OCID, Secret Version, Vault, and application configuration** to confirm that the application is pointing to the 
intended Secret and version.

### Q41. Scenario: Credentials Are Hardcoded

**Question:**


During a security review, database credentials are found directly inside application configuration. What would you recommend?

**Answer:**

I would move the sensitive credentials to **OCI Secret Management** and configure the application's IAM access so it can retrieve the credentials 
securely instead of storing them directly in the application configuration.


### Q42. If an application has access to Vault, can it access every Secret?

**Answer:**

No. Access is controlled through **IAM policies and the specific permissions** granted to the user or workload.

### Q43. Why is IAM important in OCI Vault and Secret Management?

**Answer:**

IAM determines which users, applications, or workloads are authorized to perform operations on keys and Secrets. Creating a Vault, key, or Secret 
does not automatically grant access to every resource.

### Q44. What is the difference between MEK and DEK?

**Answer:**

The **DEK encrypts the actual data**, while the **MEK protects the DEK**. This is the basic model of envelope encryption.

### Q45. What happens to older encrypted data after key rotation?

**Answer:**

A new key version can be used for new encryption operations, while older key versions may still be required to handle existing encrypted data 
according to the key lifecycle requirements.

### Q46. What is the difference between Secret rotation and Key rotation?

**Answer:**

**Key rotation** creates a new encryption key version for cryptographic operations, while **Secret rotation** creates a new Secret Version 
containing the updated sensitive value.

### Q47. Can an asymmetric key be used to create a Secret?

**Answer:**

No. Secret creation requires a symmetric encryption key in the same Vault.


### Q48. What is your general troubleshooting approach for OCI Vault key access?

**Answer:**

I troubleshoot the issue **layer by layer, starting from the OCI resource and moving toward the encryption key**. First, I verify the **workload 
identity** and confirm that the required **IAM policy** is configured.

Then I check the relevant **compartment, Vault, key state, and key version**. Finally, I verify the **encryption configuration of the OCI 
resource** to confirm that it is using the correct customer-managed key.

The troubleshooting flow is:

```
OCI Resource → Workload Identity → IAM Policy → Compartment → Vault → Key → Key Version → Encryption Configuration
```

This approach helps me identify whether the issue is related to **authorization, Vault/key state, key version, or the resource's encryption 
configuration**

### Q49. What is your general troubleshooting approach for Secret access?

**Answer:**

I troubleshoot Secret access **layer by layer, starting from the application and moving toward the Secret**. First, I verify the application's 
**IAM authorization** and confirm that it has permission to access the required Secret.

Then I verify the **Compartment, Vault, Secret, and Secret Lifecycle State**. After that, I check the **Secret Version** to ensure the application 
is retrieving the expected version. Finally, I verify the application's configuration to make sure it is requesting the correct Secret.

The troubleshooting flow is:

```
Application → IAM Authorization → Compartment → Vault → Secret → Secret Lifecycle State → Secret Version → Application Configuration
```

This helps me isolate whether the issue is related to **IAM permissions, the Secret, its lifecycle state/version, or the application's 
configuration**. 

### Q50. How would you explain OCI Vault and Secret Management in a 3.5-year experience interview?

**Answer:**

I use **OCI Vault for encryption key management** and **Secret Management for sensitive values** such as database passwords, API keys, and 
authentication tokens. I avoid hardcoding credentials in applications and use IAM policies to control access.

For encryption, the **DEK encrypts the actual data and the MEK protects the DEK**. For application credentials, the application retrieves the 
required Secret through IAM authorization and uses the current Secret Version.



## 31. Quick Revision

**Vault**

```
Vault
 └── Encryption Key Management
       ├── Master Encryption Key
       ├── Key Versions
       ├── HSM
       └── Software Protection
```


**Secret Management**

```
Secret Management
 ├── Passwords
 ├── API Keys
 ├── Tokens
 ├── SSH Keys
 ├── Secret Versions
 └── Secret Rotation
```

**Public Interview Flow**

```
Application
     ↓
IAM
     ↓
Secret Management
     ↓
Secret Version
     ↓
Sensitive Value
```

**Encryption Flow**

```
Data
 ↓
DEK
 ↓
Encrypted Data


DEK
 ↓
MEK
 ↓
Protected DEK
```

**Three Things to Remember**

**Vault →** Encryption Key Management

**Secret Management →** Sensitive Value Management

**IAM →** Controls Access

**Final Interview Answer**

In OCI, I use Vault for encryption key management and Secret Management for sensitive values such as database passwords, API keys and tokens. I 
avoid hardcoding credentials in applications and use IAM policies to control access. For encryption, the DEK encrypts the actual data and the MEK protects the DEK.


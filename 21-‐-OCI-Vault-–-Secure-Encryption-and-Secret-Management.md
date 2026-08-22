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

## 30. Interview Questions

### Q1. What is OCI Vault?

OCI Vault is a managed service used to securely manage encryption keys and protect data.

### Q2. What is Secret Management?

Secret Management is used to securely store and manage sensitive values such as passwords, API keys and authentication tokens.

### Q3. Where do you create Secrets in the current OCI Console?

Secrets are managed through the dedicated Secrets Management service under Identity & Security.

### Q4. Why do you use Secret Management?

To avoid hardcoding sensitive credentials in application code or configuration files and to manage them securely.

### Q5. What is a Secret Version?

A Secret Version represents a specific version of the secret content. When a secret is rotated, a new version is created.

### Q6. Does creating a Secret automatically give Compute access?

No. The Compute workload or application needs the appropriate IAM permissions to access the Secret.

### Q7. What is Envelope Encryption?

The DEK encrypts the actual data, while the MEK protects the DEK.

### Q8. What is HSM?

HSM stands for Hardware Security Module. It provides hardware-backed protection for encryption keys.

### Q9. What is the difference between HSM and Software protection?

HSM provides hardware-backed key protection, while Software protection uses software-based key protection.

### Q10. What is the difference between Vault and Secret Management?

Vault is mainly used for encryption key management, while Secret Management is used for securely storing and managing sensitive values such as 
passwords, API keys and tokens.



## 31. Cross Questions

### Q: Port or application has access to Vault. Does that mean it can access every Secret?

No. Access is controlled through IAM policies and the specific permissions granted to the user or workload.

### Q: Why don't you store the database password directly on the Compute Instance?

Because storing credentials directly in application configuration or on the instance increases security risk. I store the credential in Secret 
Management and retrieve it securely when required.

### Q: The Secret exists, but the application cannot access it. What do you check?

I check the Secret, Vault, Secret Version, IAM permissions and application configuration.

### Q: The password was rotated, but the application still uses the old password. What do you check?

I check which Secret Version the application is retrieving and whether the application is caching the previous value.

### Q: Can you create a Secret using an RSA key?

No. Secret creation requires a symmetric encryption key in the same Vault. 

### Q: Can the Vault type be changed after creation?

No. The Vault type is selected during creation and cannot be changed later. 



## Real-Time Scenarios – OCI Vault

### Scenario 1: Application Requires Customer-Managed Encryption

**Scenario**

An application requires its data to be encrypted using a customer-managed encryption key.

**Approach**

I would create or use an existing **Vault**, create a **Master Encryption Key**, and configure the supported OCI resource to use the customer-
managed key.

**Interview Answer**

I would use OCI Vault to create a customer-managed encryption key and configure the supported OCI resource to use that key for encryption.



### Scenario 2: Encryption Operation is Failing

**Scenario**

An OCI resource is configured with a customer-managed key, but the encryption operation is failing.

**Approach**

I verify the **Vault state, key state, key version, IAM permissions, and resource encryption configuration.**

**Interview Answer**

I would verify the Vault and key state first, then check the key version, IAM permissions, and the OCI resource configuration to identify where 
the encryption operation is failing.



### Scenario 3: Access Denied While Using Vault Key

**Scenario**

An application or OCI resource receives an Access Denied error while trying to use a Vault key.

**Approach**

I verify the **IAM policy, workload identity, compartment, Vault, and key permissions.**

**Interview Answer**

I would check the IAM policy and the identity of the application or workload to verify whether it has the required permission to use the Vault 
key.



### Scenario 4: Key Rotation is Required

**Scenario**

The security team asks to rotate an encryption key.

**Approach**

I verify the current **key version** and follow the organization's key rotation process to create and use the new key version.

**Interview Answer**

I use key versioning and rotation so that new encryption operations can use the latest key version while existing encrypted data continues to be 
handled according to the key lifecycle requirements.



### Scenario 5: HSM Protection is Required

**Scenario**

The security team requires hardware-backed protection for encryption keys.

**Approach**


I select the appropriate Vault configuration and use **HSM protection** for the encryption key.

**Interview Answer**

If hardware-backed protection is required, I use HSM protection for the encryption key based on the security and compliance requirements.


### Scenario 6: Customer Wants Greater Control Over Encryption Keys

**Scenario**

The organization wants control over encryption key creation, access and rotation.

**Approach**

I use **Customer-Managed Keys** through OCI Vault instead of relying only on Oracle-managed keys.

**Interview Answer**

I would use customer-managed keys through OCI Vault when the organization requires greater control over key access, rotation and lifecycle 
management.


### Scenario 7: OCI Resource Cannot Find the Required Key

**Scenario**

While configuring an OCI resource, the required customer-managed key is not available for selection.

**Approach**

I verify the **compartment, Vault, key type, key state, and required IAM permissions.**

**Interview Answer**

I would verify the compartment and Vault first, then check the key type, key state and IAM permissions to identify why the key is not available.



## Real-Time Scenarios – Secret Management

### Scenario 1: Application Requires a Database Password

**Scenario**

An application requires a database password.

**Approach**

**I would:**

```
1.	Create a Secret in Secret Management. 

2.	Store the database password securely. 

3.	Configure the required IAM permissions. 

4.	Allow the application to retrieve the Secret. 

5.	Use the retrieved credential to connect to the database. 
```

**Interview Answer**

I would store the database password in OCI Secret Management instead of hardcoding it in the application. I would configure the required IAM permissions so the application can securely retrieve the secret at runtime.

### Scenario 2: Secret Rotation is Required

**Scenario**

The database password needs to be changed due to a security or password rotation requirement.

**Approach**

I create a **new Secret Version** with the updated password and ensure that the application retrieves the current version.

**Interview Answer**

I would create a new Secret Version with the updated password and make sure the application retrieves the current Secret Version.



### Scenario 3: Compute Cannot Access Secret

**Scenario**

An application running on a Compute Instance cannot retrieve a Secret.

**Approach**

I verify the **Secret, Vault, Secret Version, IAM policy, Compute identity, and application configuration.**

**Interview Answer**

I first verify the Secret, Vault and Secret Version. Then I check the IAM policy for the Compute Instance or application identity. If the 
permissions are correct, I verify the application configuration and whether it is requesting the correct Secret.



### Scenario 4: Application Still Uses Old Password After Rotation

**Scenario**

The database password was rotated, but the application is still using the old password.

**Approach**

I verify the **Secret Version** being retrieved by the application and check whether the application is caching the old value.

**Interview Answer**

I would check which Secret Version the application is retrieving and whether the application is caching the previous value. I would also verify 
that the new password is synchronized with the database.



### Scenario 5: Secret Creation Fails

**Scenario**

A Secret cannot be created successfully.

**Approach**

I verify the **Compartment, Vault, Master Encryption Key, key type, key state, and IAM permissions.**

**Interview Answer**

I would verify the Vault and Master Encryption Key first, then check the key type, key state and IAM permissions required to create the Secret.



### Scenario 6: Wrong Secret is Configured in Application

**Scenario**

The application is retrieving a Secret, but it is receiving an unexpected value.

**Approach**

I verify the **Secret OCID, Secret Version, Vault and application configuration.**

**Interview Answer**

I would verify that the application is referencing the correct Secret and Secret Version, and then check whether the application configuration is 
pointing to the intended Secret.


### Scenario 7: Application Credentials Are Hardcoded

**Scenario**

During a security review, database credentials are found directly inside application configuration.

**Approach**

I would move the sensitive value to **OCI Secret Management** and configure the application's IAM access to retrieve it securely.

**Interview Answer**

I would avoid storing credentials directly in the application configuration. I would store them in OCI Secret Management and allow the application 
to retrieve them securely using IAM permissions.



## 32. Quick Revision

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


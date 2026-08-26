# Object Storage API Connectivity with Compute

## 1. Object Storage API Connectivity

OCI Compute Instance can access Object Storage using the **OCI CLI.**

OCI CLI requires authentication configuration to access OCI resources.

**The main configuration details are:**

```
•	User OCID
•	Tenancy OCID
•	Region
•	API Key
•	OCI CLI configuration file
```

**Working Flow**

```
Compute Instance
       ↓
OCI CLI
       ↓
OCI Config File
       ↓
API Key Authentication
       ↓
IAM Authorization
       ↓
Object Storage
       ↓
Bucket
       ↓
Object
```

**2. OCI CLI**

**OCI CLI (Command Line Interface)** allows me to manage and interact with OCI resources from the command line.

**Example for Object Storage:**

```
oci os object put -bn <bucket-name> --file <file-name>
```

This command is used to upload a file from a Compute Instance to an Object Storage bucket.

## 3. API Key Authentication

OCI CLI can use an **API key** to authenticate the OCI user.

**Basic flow:**

```
Private Key
     ↓
OCI CLI Config
     ↓
Public Key Registered with OCI User
     ↓
Authentication
```

The **private key** is stored securely on the server, and the corresponding **public key** is added to the OCI user profile.


## 4. Create File Archive

If I need to upload multiple files or a directory to Object Storage, I can first create an archive.

**Example:**

```
tar -cvf scripts0105206.tar scripts
```

This creates a .tar archive of the scripts directory.

## 5. Upload File Using OCI CLI

**If OCI CLI is available, I can upload the file using:**

```
oci os object put -bn Test-bucket --file scripts0105206.tar
```

**In this command:**

```
•	oci → OCI CLI

•	os → Object Storage

•	object → Object operation

•	put → Upload operation

•	-bn → Bucket name

•	--file → Local file

```

## 6. Install OCI CLI

If OCI CLI is not available on the Compute Instance, I first install the required packages.

**Install Python**

```
sudo dnf install python3
```

**Install Pip**

```
sudo dnf install python3-pip\
```

**Install OCI CLI**

```
python3 -m pip install oci-cli –upgrade
```

**Verify Installation**

```
oci –version
```

## 7. Configure OCI CLI

**To configure OCI CLI, run:**

```
oci setup config
```

**Enter the following information when prompted:**

```
•	User OCID

•	Tenancy OCID

•	Region

•	Key location

•	Passphrase, if required
```

The default location can be used for the OCI CLI configuration file.


## 8. User OCID

**User OCID** uniquely identifies an OCI user.

During CLI configuration, I copy the User OCID from the OCI user profile.

## 9. Tenancy OCID

**Tenancy OCID** uniquely identifies an OCI tenancy.

During CLI configuration, I copy the Tenancy OCID from the OCI tenancy details.


## 10. Region

During CLI configuration, I specify the OCI region where the required resources are located.

The region determines where OCI CLI sends the service requests.


## 11. OCI Config File

OCI CLI configuration is generally stored in the .oci directory.

**Go to the directory:**


```
cd /root/.oci/
```

**List the files:**

```
ls -lrth
```

**View the configuration file:**

```
cat config
```

The configuration file contains the details required by OCI CLI to authenticate and communicate with OCI.

**Interview Point**

The OCI CLI configuration file contains the information required by the CLI to authenticate and communicate with OCI.


## 12. API Key Configuration

To configure the API key, I register the public key in the OCI user profile.

**Flow:**

```
Generate or Obtain API Key
        ↓
Private Key → Compute Instance
        ↓
Public Key → OCI User Profile
        ↓
OCI CLI Configuration
        ↓
Authentication
```

 the OCI user profile, **I use:**

```
API Keys → Add API Keys
```

Then I add the public key.


## 13. API Public Key

**To view the public key in the .oci directory, run:**

```
cat oci_api_key_public.pem
```

I copy this public key and add it to the OCI user profile.


## 14. Private Key vs Public Key

**Private Key**

The private key is stored securely on the Compute Instance.

OCI CLI uses it locally for authentication.

**Public Key**

The public key is registered in the OCI user profile.

**Interview Answer**

The private key is kept securely on the client or Compute Instance, while the corresponding public key is registered with the OCI user. OCI uses this key pair for API authentication.

## 15. Upload Object from Compute to Object Storage

**After completing the configuration, run:**

```
oci os object put -bn <bucket-name> --file <file-name>
```

**Example:**

```
oci os object put -bn Test_bucket --file scripts01012025.tar
```

This uploads the file from the Compute Instance to the Object Storage bucket.

## 16. IAM Authorization

Successful authentication alone is not enough.

The user must also have the required **IAM permissions** for Object Storage.

**For example, the following policy allows object management for a specific bucket:**

```
allow service objectstorage <region> to manage object-family in compartment computecomp where target.bucket.name = <bucket name>
```

If an upload returns a permission error, missing IAM authorization may be one of the possible causes.

**Important Difference**

```
Authentication
      ↓
Who are you?
```

```
Authorization
      ↓
What are you allowed to do?
```

**Interview Answer**

The API key authenticates the OCI user, while IAM policies determine whether that user is authorized to perform the required Object Storage operation.

## 17. Complete Working Flow

```
Compute Instance
       ↓
Install OCI CLI
       ↓
Configure OCI CLI
       ↓
User OCID
       ↓
Tenancy OCID
       ↓
Region
       ↓
API Key
       ↓
Config File
       ↓
Public Key Registered with User
       ↓
IAM Authorization
       ↓
OCI CLI
       ↓
Object Storage API
       ↓
Bucket
       ↓
Upload Object
```

**Short Interview Answer**

I install OCI CLI on the Compute Instance and configure it with the User OCID, Tenancy OCID, region and API key details. I register the corresponding public key with the OCI user and make sure the user has the required IAM permissions. Once authentication and authorization are configured, I use the oci os object put command to upload files from the Compute Instance to the Object Storage bucket.

## 18. Interview QUestions & Scenario 

### Q1. Why do you use OCI CLI?

**Answer:**

I use OCI CLI to interact with and manage OCI resources from the command line, including uploading objects to Object Storage.

### Q2. How do you connect a Compute Instance to Object Storage using OCI CLI?

**Answer:**

I install OCI CLI on the Compute Instance, configure the User OCID, Tenancy OCID, Region and API key details, register the corresponding public 
key with the OCI user, ensure the required IAM permissions are available, and then use OCI CLI commands to access Object Storage.

### Q3. What is required in the OCI CLI configuration?

**Answer:**

The configuration requires the **User OCID, Tenancy OCID, Region, and API key information**.

### Q4. What is the difference between authentication and authorization?

**Answer:**

Authentication verifies who the user is, while **authorization** determines what actions the user is allowed to perform.

### Q5. Where is the OCI CLI configuration stored?

**Answer:**

OCI CLI configuration is generally stored in the **.oci directory**, including the configuration file and key-related files.

### Q6. What is an API Key in OCI CLI authentication?

**Answer:**

An API key is used by OCI CLI to authenticate the OCI user. The private key is kept securely on the Compute Instance, while the corresponding 
public key is registered with the OCI user.

### Q7. Why do you add the public key to the OCI user?

**Answer:**


The public key is registered with the OCI user so that the corresponding private key can be used for API authentication.


### Q8. What command do you use to upload an object?

**Answer:**

```
oci os object put -bn <bucket-name> --file <file-name>
```

This uploads a local file from the Compute Instance to the specified Object Storage bucket.



### Q9. What is the basic flow for accessing Object Storage from a Compute Instance using OCI CLI?

**Answer:**

The Compute Instance uses OCI CLI, which reads the OCI configuration and uses API key authentication. After successful authentication, IAM 
authorization determines whether the user can perform the requested Object Storage operation.

The basic flow is:

```
Compute Instance → OCI CLI → Config File → API Key Authentication → IAM Authorization → Object Storage → Bucket → Object.
```

### Q10. How do you configure OCI CLI on a Compute Instance?

**Answer:**

I first install OCI CLI if required and then run:

```
oci setup config
```

I provide the **User OCID, Tenancy OCID, Region, Key location, and passphrase if required**.

### Q11. What is the purpose of the OCI CLI configuration file?

**Answer:**

The configuration file contains the information required by OCI CLI to authenticate and communicate with OCI, such as the user, tenancy, region, 
and key configuration details.

### Q12. What is the difference between the private key and public key?

**Answer:**

The **private key** is stored securely on the Compute Instance and is used locally by OCI CLI. The **public key** is registered with the OCI user. 
The two keys work together for API authentication.

### Q13. Is installing OCI CLI enough to access Object Storage?

**Answer:**

No. OCI CLI installation only provides the command-line tool. I also need valid authentication configuration and the required IAM permissions.

### Q14. Why do you need both an API key and an IAM policy?

**Answer:**

The **API key is used for authentication**, while the **IAM policy provides authorization** to perform the required Object Storage operation.

### Q15. Can you upload a file without OCI CLI?

**Answer:**

Yes. Object Storage can also be accessed through the OCI Console, SDKs, REST APIs, or other supported interfaces. In this setup, OCI CLI is used 
from the Compute Instance.



### Q16. How would you troubleshoot an Object Storage upload failure from a Compute Instance?

**Answer:**

I would troubleshoot it layer by layer. First, I would verify that OCI CLI is installed and available. Then I would check the OCI CLI 
configuration, API key authentication, and public key registration.

If authentication is successful, I would check the IAM permissions for the target bucket. Finally, I would verify the bucket name, region, and 
local file path.

### Q17. What happens if the API key is configured but IAM permission is missing?

**Answer:**

Authentication may succeed, but the Object Storage operation will fail because the user is not authorized to perform that operation.

### Q18. What would you check if the OCI CLI configuration appears correct but authentication fails?

**Answer:**

I would verify the **User OCID, Tenancy OCID, Region, private key configuration, and public key registration**. I would also confirm that the 
public key is registered with the correct OCI user.

### Q19. What would you check if the CLI works but the upload returns a permission error?

**Answer:**

I would focus on **IAM authorization**. I would verify whether the user or group has the required Object Storage permission on the target bucket 
and whether the policy applies to the correct compartment and bucket.

### Q20. What would you check if the bucket is not found?

**Answer:**

I would verify the bucket name, tenancy, compartment, and configured region. I would also verify that the OCI user has access to the bucket.

### Q21. What would you check if the local file upload fails?

**Answer:**

I would first verify that the local file exists and that the path and filename are correct. Then I would verify the OCI CLI configuration and IAM 
permissions before retrying the upload.



### Q22. Scenario: oci: command not found

**Question:**

You run an Object Storage upload command on a Compute Instance and receive oci: command not found. How would you troubleshoot it?

**Answer:**

I would first verify whether OCI CLI is installed by running:

```
oci --version
```

If the command is unavailable, I would install OCI CLI and verify the installation again.

### Q23. Scenario: OCI CLI Installation Failure

**Question:**

OCI CLI installation is failing on the Compute Instance. What would you check?

**Answer:**

I would verify that Python and Pip are available:

```
python3 --version
```

```
pip3 --version
```

If required, I would install them and then install OCI CLI using the Python package manager.

### Q24. Scenario: Authentication Error

**Question:**

OCI CLI is installed, but the Object Storage API request fails with an authentication error. What would you check?

**Answer:**

I would check the OCI configuration under the .oci directory and verify the **User OCID, Tenancy OCID, Region, and key configuration**. I would 
also verify that the corresponding public key is registered with the correct OCI user.

### Q25. Scenario: Permission Denied During Upload

**Question:**

The OCI CLI command executes successfully, but the Object Storage upload returns a permission error. How would you troubleshoot it?

**Answer:**

Since the CLI and authentication are working, I would focus on **IAM authorization**. I would verify that the user or group has the required 
Object Storage permissions for the target bucket and that the policy applies to the correct compartment and bucket.

### Q26. Scenario: Wrong Bucket or Region

**Question:**

The upload command fails because the bucket cannot be found. What would you verify?

**Answer:**

I would verify the **bucket name, tenancy, compartment, and region**. I would also verify that the OCI CLI configuration points to the correct region and that the user has access to the target bucket.

### Q27. Scenario: Production Backup Upload


**Question:**

You need to upload a backup archive from a production Compute Instance to Object Storage. How would you approach it?

**Answer:**

I would first verify that OCI CLI is installed and configured correctly. Then I would verify API key authentication and the required IAM 
permission on the target bucket.

I would confirm that the backup file exists locally and then use:

```
oci os object put -bn <bucket-name> --file <file-name>
```

Finally, I would verify that the upload completed successfully.

### Q28. Scenario: CLI Works but Object Upload Fails

**Question:**

OCI CLI commands are working, but uploading an object fails. What would be your troubleshooting sequence?

**Answer:**

I would troubleshoot the upload process layer by layer. Since the OCI CLI commands are already working, I would first verify the **CLI 
configuration and authentication**. Then I would check whether the authenticated user has the required **IAM authorization** for the target Object 
Storage bucket.

After that, I would verify the **bucket name and configuration**, and finally confirm that the **local file exists and the file path is correct**.

I would check:

```
OCI CLI → Config → Authentication → IAM Authorization → Bucket → Local File
```

This helps me determine whether the issue is with the CLI configuration, authentication, authorization, target bucket, or local file.



### Q29. If authentication is successful, does it mean the user can upload to Object Storage?

**Answer:**

No. Authentication only verifies the user's identity. The user must also have the required IAM authorization to perform the Object Storage 
operation.

### Q30. What is the difference between an authentication error and a permission error?

**Answer:**

An **authentication error** means OCI cannot successfully verify the configured identity or credentials. A **permission error** means 
authentication succeeded, but the user does not have the required IAM authorization for the requested operation.

### Q31. Why is the private key stored on the Compute Instance?

**Answer:**

OCI CLI uses the private key locally as part of API authentication. The corresponding public key is registered with the OCI user.

### Q32. Should the private key be shared with OCI users?

**Answer:**

No. The private key should be stored securely on the client or Compute Instance. The corresponding public key is the one registered with the OCI 
user.

### Q33. What happens if the public key is not registered with the OCI user?

**Answer:**

The API key authentication configuration will not work correctly because OCI cannot validate the private key against the public key registered for 
that user.

### Q34. What is the complete flow from Compute Instance to Object Storage?

**Answer:**

The Compute Instance uses OCI CLI, which reads the configuration and uses the API key for authentication. IAM then determines whether the 
authenticated user is authorized to perform the operation. If authorized, OCI CLI communicates with Object Storage and performs the requested 
operation on the target bucket or object.

Compute Instance → OCI CLI → Config File → API Key Authentication → IAM Authorization → Object Storage → Bucket → Object.

### Q35. How would you explain this setup in a 3.5-year experience interview?

**Answer:**

I would explain that I can use OCI CLI from a Compute Instance to interact with Object Storage. I configure the CLI with the User OCID, Tenancy 
OCID, Region, and API key details, register the corresponding public key with the OCI user, and ensure the required IAM permissions are available. 
Once authentication and authorization are successful, I can use commands such as oci os object put to upload files to the required Object Storage 
bucket.





## 19. Quick Revision

**Authentication Flow**

```
User OCID
    +
Tenancy OCID
    +
Region
    +
API Key
    ↓
OCI CLI Config
    ↓
Authentication
```

**Authorization**

```
Authenticated User
       ↓
IAM Policy
       ↓
Object Storage Permission
```

**Upload**

```
Compute Instance
       ↓
OCI CLI
       ↓
Object Storage
       ↓
Bucket
       ↓
Object
```

**Main Commands**

```
sudo dnf install python3

sudo dnf install python3-pip

python3 -m pip install oci-cli --upgrade

oci --version

cd /root/.oci/

ls -lrth

cat config

oci os object put -bn <bucket-name> --file <file-name>
```
**One-Line Revision**

Install OCI CLI → configure User, Tenancy, Region and API Key → register the public key → verify IAM permissions → upload the object using oci os object put.


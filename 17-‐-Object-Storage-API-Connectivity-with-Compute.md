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

## 18. Troubleshooting

### Scenario 1: oci: command not found



If the following command returns oci: command not found:

```

oci os object put ...

```
I verify whether OCI CLI is installed and available in the **PATH:**

```

oci –version

```
If the command is not available, I install OCI CLI and verify it again.

###  Scenario 2: OCI CLI Installation Fails

**I verify whether Python and Pip are available:**

```

python3 --version

pip3 --version
```
If the required packages are not available, **I install them:**

```

sudo dnf install python3

sudo dnf install python3-pip

```
**Then I install OCI CLI:**

```

python3 -m pip install oci-cli –upgrade
```

### Scenario 3: Authentication Error

If the OCI API request fails even though OCI CLI is installed, I verify the authentication configuration.

**First, I go to the OCI configuration directory:**

```
cd /root/.oci/
```

**Then I list the files:**

```

ls -lrth
```

**I view the configuration:**

```
cat config
```

I verify that the **User OCID, Tenancy OCID, Region and key configuration** are correct.

I also verify that the corresponding **public key is registered** with the correct OCI user.

### Scenario 4: Upload Command Returns Permission Error

If authentication is successful but the upload returns a permission error, I check the **IAM authorization.**

I verify whether the user or group has object management permission on the target bucket.

I also verify that the policy applies to the correct compartment, region and bucket.


### Scenario 5: Bucket Not Found or Wrong Bucket

**I verify the bucket name in the command:**

```
oci os object put -bn <bucket-name> --file <file-name>
```

**I also verify:**

•	The bucket name is correct.

•	The bucket exists in the correct tenancy and compartment.

•	The configured region is correct.

•	The OCI user has access to the bucket.



### Scenario 6: File Upload Fails

**I verify that the local file exists:**

```
ls -lh <file-name>
```

I confirm that the file path and filename are correct.

Then I verify the OCI CLI configuration and IAM permissions before running the upload command again.


## 19. Real-Time Troubleshooting Scenario

**Scenario**

I need to upload a backup file from a Compute Instance to an OCI Object Storage bucket, but the oci os object put command is failing.

**Answer**


First, I check whether OCI CLI is installed using oci --version. If the CLI is available, I verify the configuration under the .oci directory, including the User OCID, Tenancy OCID, Region and key configuration. Then I verify that the corresponding public API key is registered with the OCI user. If authentication is successful but the upload returns a permission error, I check the IAM policy for the required Object Storage permissions on the target bucket. Finally, I verify the bucket name and local file path and retry the upload.


## 20. Interview Questions

### Q1. Why do you use OCI CLI?

I use OCI CLI to interact with and manage OCI resources from the command line, including uploading objects to Object Storage.

### Q2. How do you connect a Compute Instance to Object Storage using OCI CLI?

I install OCI CLI, configure the user, tenancy, region and API key details, register the public key with the OCI user, ensure the required IAM 
permissions are available, and then use OCI CLI commands to access Object Storage.

### Q3. What is required in the OCI CLI configuration?

The configuration includes the User OCID, Tenancy OCID, Region and API key information.

### Q4. What is the difference between authentication and authorization?

Authentication verifies who the user is, while authorization determines what actions the user is allowed to perform.

### Q5. Where is the OCI CLI configuration stored?

It is stored in the OCI configuration directory, typically under the .oci directory.

### Q6. What command do you use to upload an object?

oci os object put -bn <bucket-name> --file <file-name>

### Q7. Why do you add the public key to the OCI user?

The public key is registered with the OCI user so that the corresponding private key can be used for API authentication.

### Q8. What happens if the API key is configured but IAM permission is missing?

Authentication may succeed, but the Object Storage operation will fail because the user is not authorized to perform that operation.



## 21. Cross Questions

### Q: Is installing OCI CLI enough to access Object Storage?

No. OCI CLI installation only provides the command-line tool. I also need valid authentication configuration and the required IAM permissions.

### Q: What if the CLI is working but the upload is denied?

I would check the IAM authorization for the user or group and verify that the required Object Storage permissions are available for the target 
bucket.

### Q: What if the config file is correct but authentication still fails?

I would verify that the corresponding public API key is registered with the correct OCI user and that the private key path and configuration 
details are correct.

### Q: Why do you need both an API key and an IAM policy?

The API key is used for authentication, while the IAM policy provides authorization to perform the required operation.

### Q: Can you upload a file without OCI CLI?

Yes. Object Storage can also be accessed through the OCI Console, SDKs, REST APIs or other supported interfaces. In this scenario, I am using OCI 
CLI from the Compute Instance.



## 22. Quick Revision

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


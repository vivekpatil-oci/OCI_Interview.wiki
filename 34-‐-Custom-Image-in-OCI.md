# Custom Image in OCI

## What is a Custom Image?

A **Custom Image** is a reusable template created from an existing OCI instance. It contains the **Operating System, installed software, applications, configuration files, packages, and system settings** of the source instance. 
It allows us to create new instances with the **same configuration** without installing and configuring everything again.

## Why Do We Use Custom Images?

```
•	Faster server provisioning 

•	Consistent configuration 

•	Reduced manual effort 

•	Reduced configuration errors 

•	Useful for scaling 

•	Useful for backup and recovery 

•	Useful for disaster recovery 
```

## What Gets Copied?


**Included:**

```
•	Operating System 

•	Installed Packages 

•	Applications 

•	Configuration Files 

•	Boot Volume data 
```


**Not Included:**

```
•	Public IP 

•	Private IP 

•	VCN 

•	Subnet 

•	NSGs 

•	Security Lists 

•	Original instance's network configuration 
```

**Working Flow**

```
Existing Configured Instance
↓
Create Custom Image
↓
Custom Image → Available
↓
Create New Instance
↓
Select My Images
↓
Select Custom Image
↓
Configure Network / Shape / SSH
↓
Create Instance
↓
Connect and Verify
```

## Practical Steps

### Step 1 – Verify Software on Source Instance

Connect to the existing **source instance.**

**Verify the required software is installed:**

```
yum list installed <software/service-name>
```

The purpose is to confirm that the source server contains the required **software and configuration** before creating the image. 

### Step 2 – Create Custom Image

Go to: **OCI Console → Compute → Instances → Select Source Instance**

Then: **Actions → More Actions → Create Custom Image**

**Provide:**

```
Name: bastion_hardened_image_12062026

Compartment: Required Compartment
```

Click **Create Custom Image.** 

### Step 3 – Verify Image

Go to: **Compute → Custom Images**

Find the created image.

**Verify:**

**State =** Available 

### Step 4 – Create New Instance

Go to: **Compute → Instances → Create Instance**

Enter the required **Instance Name.**

Under **Image and Shape:**

**Change Image → My Images → Select the Custom Image**



Select the required **Shape** and configure the remaining instance details.

Click **Create.** 


**Important Point**

The **network configuration is not copied** from the source instance. While creating the new instance, configure the required **VCN, subnet, 
security rules, SSH key, and public IP** according to the requirement. The source file specifically states that VCN, subnet, IP addresses, NSGs, and Security Lists are not included in the Custom Image. 

### Step 5 – Connect to New Instance

Connect to the new instance using **PuTTY/SSH.**

Verify that the required **software and configurations inherited from the Custom Image** are available. 

**Validation**

**Verify:**

```
•	Custom Image = Available 

•	New Instance = Created 

•	Public IP = Assigned, if required 

•	SSH = Successful 

•	Required software = Available 

•	Required configuration = Inherited 

•	Application = Accessible 
```

## Real-Time Scenario – Multiple Application Servers

### Scenario

An application server already has **Apache, Java, Tomcat, application files, and required configurations** installed. We need to create multiple servers with the same setup.

**Interview Answer**

I would create a **Custom Image** from the already configured application server. Once the image becomes **Available**, I can launch new instances from **My Images** and configure their required networking separately. This gives us consistent server configuration and reduces manual installation effort.

## Real-Time Scenario – Production Server Replacement

### Scenario

A production server fails and we need to provision a replacement server with the same software configuration.

**Interview Answer**

If an approved **Custom Image** is available, I can launch a new instance from that image, configure the required **networking and security**, and 
then verify the application and services.

## Troubleshooting

**Custom Image Creation Fails**

I check the source instance state, selected compartment, and the image creation status in Custom Images.

**Custom Image Remains in Creating State**

I check the image's current state and creation status and wait for it to reach Available before using it to launch an instance.

**Custom Image Not Visible While Creating Instance**

I check the selected compartment, verify that the image state is Available, and confirm that I am looking under My Images.

**New Instance Does Not Have the Expected Software**

I compare the software and configuration on the new instance with the source instance and verify whether the required content was present on the 
source before creating the image.

**New Instance Cannot Be Accessed**

I check the new instance's VCN, subnet, route table, Security List/NSG, public IP, and SSH configuration, because these network settings are not 
inherited from the Custom Image. 

## Important Interview Point

A **Custom Image copies the server configuration, not the network configuration.**

So the practical flow is: **Source Instance → Custom Image → New Instance**

but for the new instance: **VCN + Subnet + Route Table + Security List/NSG + IP + SSH** must be configured separately.

**Quick Revision**

**Custom Image →** Reusable Server Template

**Contains →** OS + Software + Applications + Configuration

**Does Not Contain →** VCN + Subnet + IP + NSG + Security List

**Create Image →** Source Instance

**Verify →** Image State = Available

**Launch →** My Images

**New Network →** Configure Separately

**Main Benefit →** Fast and Consistent Server Deployment




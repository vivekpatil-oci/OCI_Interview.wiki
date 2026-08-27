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

## Interview Questions & Scenario


### Q1. What is a Custom Image in OCI?

**Answer:**

A **Custom Image** is a reusable template created from an existing OCI instance. It contains the **Operating System, installed software, applications, configuration files, packages, and system settings** of the source instance.

It allows us to create new instances with the **same configuration** without installing and configuring everything again.

### Q2. Why do we use Custom Images?

**Answer:**

**Custom Images are used for:**

•	Faster server provisioning

•	Consistent configuration

•	Reduced manual effort

•	Reduced configuration errors

•	Scaling


•	Backup and recovery

•	Disaster recovery



### Q3. What is included in a Custom Image?

**Answer:**

A Custom Image includes:

```
Operating System → Installed Packages → Applications → Configuration Files → Boot Volume Data
```

### Q4. What is not included in a Custom Image?

**Answer:**

The Custom Image does not include the source instance's network configuration, such as:

```
Public IP → Private IP → VCN → Subnet → NSG → Security List → Original Network Configuration
```

### Q5. What is the basic working flow of a Custom Image?

**Answer:**

The basic working flow starts with an **existing configured instance** from which the Custom Image is created. Once the image becomes 
**Available**, it can be used to launch a new instance.

The complete flow is:

```
Existing Configured Instance → Create Custom Image → Image Available → Create New Instance → My Images → Select Custom Image → Configure Network / Shape / SSH → Create Instance → Connect and Verify
```

This process allows the new instance to inherit the **server configuration** from the Custom Image while the required network and instance-
specific settings are configured separately. 



### Q6. How would you create a Custom Image from an OCI Instance?

**Answer:**

I would go to:

```
OCI Console → Compute → Instances → Select Source Instance → Actions → More Actions → Create Custom Image
```

Then I would provide the required **Image Name and Compartment** and create the image.


### Q7. How would you verify that the Custom Image is ready to use?

**Answer:**

I would go to:

```
Compute → Custom Images
```

Then I would verify that the image state is:

```
State = Available
```

I would use the image to launch a new instance only after it becomes Available.



### Q8. How would you create an instance using a Custom Image?

**Answer:**

I would go to:

```
Compute → Instances → Create Instance → Image and Shape → Change Image → My Images → Select Custom Image
```

Then I would select the required shape and configure the remaining instance details.



### Q9. Is the network configuration copied when creating an instance from a Custom Image?

**Answer:**

No. The **network configuration is not copied** from the source instance.

For the new instance, I need to configure the required:

```
VCN → Subnet → Route Table → Security List / NSG → IP → SSH
```

separately according to the requirement.


### Q10. What is the most important point to remember about Custom Images?

**Answer:**

The key point is:

**Custom Image copies the server configuration, not the network configuration.**

The OS, software, applications, and configuration are inherited, but the new instance's **VCN, subnet, IP, NSG, Security List, and other network 
settings must be configured separately**.



### Q11. Why would you use a Custom Image for multiple application servers?

**Answer:**

If an application server already has the required **Apache, Java, Tomcat, application files, and configurations**, I can create a Custom Image 
from it.

Then I can launch multiple instances from that image and configure their networking separately.

This provides **consistent server configuration and reduces manual installation effort**.


### Q12. How would you use a Custom Image for production server replacement?

**Answer:**

If an approved Custom Image is available, I can launch a new instance from that image, configure the required **networking and security**, and 
then verify the application and services.

This helps provision a replacement server with the same software configuration quickly.


### Q13. Scenario: Multiple Application Servers Need the Same Configuration

**Question:**

An application server already has Apache, Java, Tomcat, application files, and required configurations installed. You need to create multiple servers with the same setup. What would you do?

**Answer:**

I would create a **Custom Image** from the already configured application server.

Once the image becomes **Available**, I would launch new instances from **My Images** and configure their required networking separately.

This provides **consistent server configuration and reduces manual installation effort**.



### Q14. Scenario: Production Server Replacement

**Question:**

A production server fails and you need to provision a replacement server with the same software configuration. How would you handle it?

**Answer:**

If an approved **Custom Image** is available, I would launch a new instance from that image.

Then I would configure the required **networking and security** separately and verify the application and services.


### Q15. How would you troubleshoot if Custom Image creation fails?

**Answer:**

If Custom Image creation fails, I would first verify the **source instance state**, because the image is created from the existing source 
instance.

Then I would check the **selected compartment** and the **image creation status** under Custom Images.

The troubleshooting flow is:

```
Source Instance State → Selected Compartment → Image Creation Status
```

This helps me determine whether the issue is related to the source instance or the Custom Image creation process. 



### Q16. What would you check if the Custom Image remains in Creating state?

**Answer:**

I would check the image's **current state and creation status**.

I would wait for the image to reach:

```
State = Available
```

before using it to launch a new instance.



### Q17. What would you check if the Custom Image is not visible while creating an instance?

**Answer:**

If the Custom Image is not visible while creating a new instance, I would verify that I am using the **correct compartment** and that the image 
has reached the **Available** state.

Then I would check under **My Images** while selecting the instance image.

The verification flow is:

```
Selected Compartment → Image State = Available → My Images
```

The image must be **Available** and available under the correct compartment before I can select it for the new instance. 



### Q18. Scenario: New Instance Does Not Have Expected Software

**Question:**

You created a new instance from a Custom Image, but the expected software is not available. How would you troubleshoot it?

**Answer:**

I would compare the software and configuration on the **new instance with the source instance**.


I would also verify that the required software and configuration were present on the source instance **before creating the Custom Image**.



### Q19. Scenario: New Instance Cannot Be Accessed

**Question:**

The new instance was successfully created from a Custom Image, but you cannot access it. What would you check?

**Answer:**

I would check the new instance's:

```
VCN → Subnet → Route Table → Security List / NSG → Public IP → SSH Configuration
```

I would specifically remember that these network settings are **not inherited from the Custom Image** and must be configured separately.


### Q20. Does a Custom Image contain the source instance's Public IP?


**Answer:**

No. The **Public IP is not included** in the Custom Image.

The new instance must be configured with the required IP according to the requirement.



### Q21. Does a Custom Image contain the source instance's VCN and Subnet?

**Answer:**

No. **VCN and Subnet are not included** in the Custom Image.

They must be configured separately when creating the new instance.



### Q22. Does a Custom Image contain the source instance's Security List and NSG?

**Answer:**

No. **Security Lists and NSGs are not included** in the Custom Image.

The required network security configuration must be configured separately for the new instance.


### Q23. What is the difference between a Custom Image and the new instance created from it?

**Answer:**

The **Custom Image** acts as a reusable template containing the server's OS, software, applications, and configuration.

The **new instance** is created from that template, but its **network configuration and instance-specific settings** are configured separately.



### Q24. What is the main benefit of Custom Images?

**Answer:**

The main benefit is **fast and consistent server deployment**.

Instead of manually installing and configuring the same software on every server, I can create a Custom Image once and use it to provision 
multiple instances with the same server configuration.



### Q25. Explain Custom Image in interview?

**Answer:**

A Custom Image is a **reusable server template** created from an existing OCI instance. It captures the **OS, installed software, applications, 
configuration files, packages, and system settings**.

I can use it to provision new instances quickly with the same server configuration. However, the **network configuration is not copied**, so I 
configure the VCN, subnet, route table, Security List/NSG, IP, and SSH settings separately for the new instance.







**Quick Revision**

**Custom Image →** Reusable Server Template

**Contains →** OS + Software + Applications + Configuration

**Does Not Contain →** VCN + Subnet + IP + NSG + Security List

**Create Image →** Source Instance

**Verify →** Image State = Available

**Launch →** My Images

**New Network →** Configure Separately

**Main Benefit →** Fast and Consistent Server Deployment




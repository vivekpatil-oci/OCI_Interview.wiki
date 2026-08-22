# Tags in OCI

## What are Tags in OCI?


In OCI, **Tags** are metadata labels attached to OCI resources to **organize, manage, track, automate, and control** cloud resources. 

**Tags can be applied to resources such as:**

```
•	Compute Instances 

•	Block Volumes 

•	Object Storage Buckets 

•	VCNs 

•	Load Balancers 

•	Databases 

•	Kubernetes Clusters 

•	Compartments 
```

## Why Tags are Important


In a real-time environment, there can be **hundreds of servers**, multiple teams, environments, and projects. Without tags, it becomes difficult to **identify resources, track costs, apply governance, and automate operations.** 

**For example:**

```
Department = DevOps

Environment = Production

Project = BankingApp
```

Using these tags, OCI can **filter resources, generate cost reports, apply policies, and automate tasks.** 

**OCI Tag Working Flow**

```
User Creates Resource
↓
Apply Tags
↓
OCI Stores Metadata
↓
Cost Tracking / Resource Search
↓
IAM Policies / Automation 
```

**Types of Tags in OCI**

OCI mainly provides:

```
•	Free-form Tags 

•	Defined Tags 
```

**Free-form Tags**

Free-form tags are simple **key-value pairs.**

**Example:**

```
Project : BankingApp

Owner : Vivek

Environment : Dev 
```

They do not require a **namespace** and are easy to create, but they provide weaker **governance and standardization.** 

**For example, these can all be treated differently:**

```
Env : Prod

Environment : Production

environment : production 
```

**Defined Tags**

Defined Tags are **pre-created, structured, controlled, and governed** by administrators. 

Their structure is: **Tag Namespace → Tag Key → Tag Value**

**Example:**

```
Operations.Environment = Production 
```

**Components of Defined Tags**

**Tag Namespace**

A **Tag Namespace** is a container for tag keys. It groups related tags together.

**Examples:**

```
Finance

Security

DevOps
```

Namespaces help **organize tags, avoid conflicts, and improve governance.** 

**Tag Key**

The **Tag Key** is the actual attribute name.

**Example:**

```
Inside the DevOps namespace:

Environment

Project

Owner 
```

**Tag Value**

The **Tag Value** is the actual value assigned to the tag.

**Example:**

```
Environment = Production 

```
**Defined Tag Features**

Defined Tags support:

```
•	Namespace 

•	Governance 

•	IAM Control 

•	Cost Tracking 

•	Standardization 

•	Tag Defaults 

•	Required Tags 
```
**Cost Tracking Using Tags**

Cost-tracking tags allow organizations to track costs based on specific tags.

**Example:**

```
Finance.Department = Finance

DevOps.Department = IT
```

OCI **Cost Analysis** can then be used to view costs based on these tags. 

## Practical Steps 

### Step 1: Create Tag Namespace

Go to: **Menu → Governance & Administration → Tenancy Management → Tag Namespaces**

Click **Create Namespace.**

**Enter:**

```
•	Compartment 

•	Namespace Name 

•	Description 
```

Click **Create.** 

### Step 2: Create Tag Key Definition

Open the required **Tag Namespace.**

Click **Create Tag Key Definition.**

**Enter:**

```
Name

Description
```

Enable **Cost Tracking** if the tag needs to be used for cost tracking.

Select the required **Tag Value** type:

```
Static Value – User manually enters a value.

List of Values – User selects a value from a predefined list such as Prod, UAT, Test, Dev.
```

Click **Create.** 

### Step 3 – Apply Defined Tag to a Resource

Go to: **Compute → Instances**

Open the required **Instance.**

Click **Tags.**

Click **Add.**

**Select:**

```
Namespace

Key

Value
```

Click **Add Tag.** 

## Real-Time Scenario – Identify Production Resources

**Scenario**

There are multiple Compute Instances across **Development, Testing, and Production** environments.

**Approach**

I use **Defined Tags** such as **Environment = Production** so that production resources can be easily identified and filtered.

**Interview Answer**

I use **Defined Tags** to categorize resources based on environment, project, department, or ownership. This makes resource identification, 
filtering, governance, and cost tracking easier.

## Real-Time Scenario – Cost Tracking

**Scenario**

The organization wants to identify monthly OCI spending by department.

**Approach**

I configure **Cost Tracking Tags** such as:

```
Department = Finance

Department = IT
```

Then I use **Cost Analysis** to analyze the costs based on those tags.

**Interview Answer**

I use **Cost Tracking Tags** to categorize resources by department or project and then use OCI **Cost Analysis** to track the associated usage and cost.

## Real-Time Scenario – Standardize Environment Names

**Scenario**

Different teams are using values such as **Prod, Production, PROD**, which makes reporting inconsistent.

**Approach**

I create a **Defined Tag** with a **List of Values** such as **Dev, Test, UAT, Production** so users select from predefined values.

**Interview Answer**

I use **Defined Tags with predefined values** to maintain standardization and prevent inconsistent tag values.

## Troubleshooting

**Tag Cannot Be Created**

I check the **compartment**, required permissions, and the tag namespace configuration.

**Tag Cannot Be Applied to Resource**

I check whether the required **namespace and tag key** exist and whether I have the required permissions on the resource.

**Cost Is Not Showing Based on Tag**

I verify that **Cost Tracking** is enabled for the tag and that the resource has the correct tag applied.

**Tag Value Cannot Be Selected**

I verify whether the tag key is configured with the correct **List of Values** and whether the required value exists.

## Interview Cross Questions

### Q: What is a Tag?

A tag is metadata attached to an OCI resource to help with organization, identification, governance, automation, and cost tracking.

### Q: What are the two main types of tags?

Free-form Tags and Defined Tags.

### Q: Difference between Free-form and Defined Tags?

Free-form tags are simple key-value pairs without strict governance, while Defined Tags provide structured tagging, namespaces, governance, IAM 
control, and standardization.

### Q: What is a Tag Namespace?

A Tag Namespace is a container used to group related tag keys.

### Q: What is a Tag Key?

A Tag Key defines the attribute, such as Environment, Project, or Owner.

### Q: What is a Tag Value?

A Tag Value is the actual value assigned to the tag, such as Production.

### Q: Why are Defined Tags preferred in enterprise environments?

Because they provide better standardization, governance, IAM control, and cost tracking.

### Q: What is Cost Tracking Tag?

A Cost Tracking Tag allows tag information to be passed to the billing system so that usage and costs can be analyzed based on the tag. 

## Quick Revision


**Tags →** Resource Metadata

**Free-form Tag →** Simple Key-Value

**Defined Tag →** Controlled and Governed

**Namespace →** Container for Tag Keys

**Key →** Attribute Name

**Value →** Actual Value

**Cost Tracking →** Cost Analysis

**Defined Tags →** Better Enterprise Governance




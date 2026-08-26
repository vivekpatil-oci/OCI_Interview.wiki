# Lab: Create Compartment and Child Compartment in OCI

## 1. Objective

In this lab, we will create a **Compartment** and a **Child Compartment** in OCI to understand how OCI resources can be logically organized using a **compartment hierarchy.**


## 2. Concept

A Compartment is a logical container used to **organize and isolate OCI resources.**

Compartments can be arranged hierarchically using **Parent and Child Compartments.**

For example:

```
Root
 └── Production
      └── Application
```

Here, **Production** is a compartment and **Application** is its child compartment.

**Important:** Compartments help with resource organization and access boundaries, but **IAM policies determine who can access resources.**

## 3. Create a Compartment

### Step 1

Log in to the **OCI Console.**

Go to:

**Identity & Security → Identity → Compartments**

### Step 2

Click **Create Compartment.**

### Step 3

Enter the required details:

•	**Name** — Enter the compartment name. 

•	**Description** — Provide the purpose of the compartment. 

•	**Parent Compartment** — Select where the new compartment should be created. 

•	**Tags** — Optional, if required for organization or governance. 

### Step 4

Click **Create Compartment.**

The compartment is now created under the selected **Parent Compartment.**



## 4. Create a Child Compartment

### Step 1

Go to:

**Identity & Security → Identity → Compartments**

### Step 2

Click **Create Compartment.**

### Step 3

Enter the required details.

The most important field here is:

**Parent Compartment**

Select the compartment created in the previous step.

For example:

```
Root
 └── Production
      └── Application
```

Here, **Application** is created as a child of **Production.**

### Step 4

Click **Create Compartment.**



## 5. Validation

After creation, verify the compartment hierarchy.

Expected structure:

```
Root
 └── Production
      └── Application
```

Verify that:


•	**Production** exists under the intended parent. 

•	**Application** exists under **Production.** 

•	The correct **Parent Compartment** was selected during creation. 



## 6. Important Interview Points

### Compartment vs Child Compartment

A **Child Compartment is** not a different type of OCI resource. It is simply a compartment that exists **under another compartment in the 
hierarchy.**

### Compartment and IAM

Creating a compartment does **not automatically grant access** to users.

Access is controlled through **IAM policies.**

### Why use Child Compartments?

Child compartments can help organize resources based on:

•	**Environment**

•	**Application**

•	**Project**

•	**Department**

•	**Business function** 

For example:

```
Root
├── Development
│   └── Application
└── Production
    └── Application
```

This allows resources to be organized logically according to the environment.

## 7. Interview Questions & Answers

### Q1. What is a compartment in OCI?

A **Compartment is a logical container used to organize and isolate OCI resources. It also provides a scope in which IAM policies can be applied to control access to resources.**

### Q2. Why do we use compartments?

We use compartments to **organize resources, separate environments or projects, and manage access through IAM policies.**

### Q3. What is a child compartment?

A **Child Compartment is a compartment created under another compartment in the compartment hierarchy.**

### Q4. What is the purpose of a Parent Compartment?

The **Parent Compartment determines where the new compartment is placed in the compartment hierarchy.**

### Q5. Does creating a compartment automatically provide access to users?

**No.** Access is controlled through **IAM policies and permissions.**

### Q6. Can we create compartments based on different environments?

Yes. We can organize compartments based on requirements such as **Development, Test, and Production** environments.

### Q7. Why would you create a child compartment instead of putting everything in one compartment?

We can use child compartments to create a **logical hierarchy**, improve resource organization, and apply appropriate **IAM policies and 
governance controls** at different levels.



### Q8. What is the difference between a Compartment and an IAM Group?

**Answer:**

A Compartment is used to logically organize OCI resources, while an IAM Group is a collection of users.

For example:

•	Compartment → Production

•	Group → Production-Admins

•	IAM Policy → Defines what Production-Admins can do in the Production compartment.


### Q9. If a user has access to a parent compartment, will the user automatically get access to child compartments?

**Answer:**

OCI IAM policies can apply to resources in a compartment and its child compartments depending on how the policy is written and where it is defined.

Therefore, when designing IAM policies, we need to carefully consider the **compartment hierarchy and policy scope.**

For example:

```
Root
 └── Production
      ├── Application
      └── Database
```

If a policy is granted at the Production level with an appropriate policy statement, it can apply to resources in the child compartments.

**Interview point**: Always check the exact policy scope before assuming access.


### Q10. Can we move an OCI resource from one compartment to another?

**Answer:**

Yes, many OCI resources support moving between compartments.

However, the ability to move a resource depends on the **specific OCI service and resource type.**

**Before moving a resource, I would check:**

•	Whether the resource supports compartment movement

•	Required IAM permissions

•	Dependencies associated with the resource

•	Whether the move affects existing policies or access



### Q11. Can we delete a compartment directly?

**Answer:**

A compartment cannot simply be deleted while it still contains resources or child compartments that prevent deletion.

Before deleting a compartment, I would:

1.	Check for resources inside the compartment.

2.	Check for child compartments.

3.	Move or delete resources as required.

4.	Verify dependencies.

5.	Then proceed with compartment deletion.



### Q12. Does creating a compartment automatically give users access to it?

**Answer:**

No.

Creating a compartment only creates a logical resource boundary.

Users or groups require appropriate IAM policies and permissions to access resources in that compartment.



### Q13. Why should we avoid putting all resources directly in the Root Compartment?

**Answer:**

Putting everything in the Root Compartment makes resource organization, access management, governance, and environment separation more difficult.

Instead, I would create a logical compartment hierarchy based on requirements.

For example:

```
Root
├── Production
│   ├── Application
│   └── Database
├── Development
│   └── Application
└── Shared-Services

```
This provides a cleaner structure for managing resources and IAM policies.


### Q14. Can we create multiple levels of child compartments?

**Answer:**

Yes.

OCI supports a hierarchical compartment structure where a compartment can have child compartments.

For example:

```
Root
 └── Production
      └── Application
           └── Payments
```

This allows organizations to create a structure that matches their business and operational requirements.

However, I would avoid creating an unnecessarily deep hierarchy because it can make administration and policy management more complex.

### Q15. What factors would you consider while designing a compartment hierarchy?

**Answer:**

I would consider:

•	Environment

•	Application

•	Business unit

•	Project

•	Security requirements

•	IAM access requirements

•	Resource ownership

•	Governance and tagging requirements

•	Operational responsibilities

The goal is to create a hierarchy that is **simple, scalable, and easy to manage.**



## 11. Real-Time Interview Scenario

### Scenario: Production Environment Compartment Design

**Interviewer:**

You are responsible for managing OCI infrastructure for a production environment. The organization has Application, Database, and Network 
resources. Different teams should have access only to the resources they are responsible for.

How would you design the compartment structure and access?

**Answer:**

First, I would understand the organization's resource ownership, security requirements, and access requirements.

I would create a compartment hierarchy such as:

```
Root
│
├── Production
│   │
│   ├── Network
│   ├── Application
│   └── Database
│
└── Development
    └── Application
```

I would then organize the OCI resources into the appropriate compartments.

**For example:**

•	VCNs and networking resources → **Network**

•	Compute instances and application resources → **Application**

•	Database resources → **Database**

After that, I would create appropriate IAM groups for different teams and define IAM policies according to their responsibilities.

For example:

```
Network Team
      ↓
Network Compartment

Application Team
      ↓
Application Compartment

Database Team
      ↓
Database Compartment
```

This provides logical separation of resources and helps implement appropriate access control through IAM policies.

I would also use **tagging and governance controls** where required for better resource management.



**Follow-up Cross Questions for This Scenario**

**Q1. Why did you create separate Network, Application, and Database compartments?**

**Answer:**

I separated them based on **resource ownership and access requirements.**

The Network team may require administrative access to networking resources, while the Application and Database teams may need access only to their 
respective resources.

This follows the principle of **least privilege.**



**Q2. Would you give the Application team access to the entire Production compartment?**

**Answer:**

No, not by default.

I would grant only the permissions required for their responsibilities.

For example, if they only need to manage application compute resources, I would avoid giving them unnecessary administrative access to Database or 
Network resources.

**Q3. What happens if the Application team needs to access a database?**

**Answer:**

I would first distinguish between **OCI IAM access and application-level connectivity.**

If the application needs network connectivity to the database, I would configure the required networking controls such as:

•	Route tables

•	Security Lists or NSGs

•	Network connectivity

•	Required ports

If the team needs to manage the database resource through OCI Console/API, then appropriate IAM permissions would also be required.

So, **network connectivity and IAM authorization are separate concerns.**



**Q4. What if the Network team needs access to resources in multiple compartments?**

**Answer:**

I would create an appropriate IAM group for the Network team and define policies at the required scope.

If the same permissions are required across multiple compartments, I would design the policy structure carefully to avoid unnecessary duplicate 
policies while still following least privilege.



**Q5. What if a developer asks for Administrator access to the Production compartment?**

**Answer:**

I would not provide broad Administrator access by default.

First, I would understand the exact requirement and identify the minimum permissions needed.

I would follow the principle of least privilege and provide only the required permissions.

If elevated access is genuinely required, it should follow the organization's approval and governance process.



**Q6. What if someone accidentally creates a resource in the wrong compartment?**

**Answer:**

First, I would identify the resource and verify whether the resource type supports compartment movement.

If supported, I would verify the required permissions and dependencies and then move it to the correct compartment.

**After the move, I would verify:**

•	Resource availability

•	IAM access

•	Policies

•	Dependencies

•	Application functionality



### Scenario: User Can See the Compartment but Cannot Manage Resources

**Interviewer:**

A user says:

"I can see the Production compartment in OCI Console, but I cannot create or manage compute instances inside it."

How would you troubleshoot this?

**Answer:**

I would troubleshoot it step by step.

**Step 1 – Check the user's group membership**

I would verify which IAM group the user belongs to.

**Step 2 – Check IAM policies**

I would verify whether the group has the required permissions on the Production compartment.

For example, the user may have permission to inspect resources but not create or manage them.

**Step 3 – Check the policy scope**

I would verify whether the policy applies to:

•	The correct compartment

•	The correct child compartment

•	The required resource type

**Step 4 – Check the required permissions**

For compute creation, I would verify that the user has the required Compute-related permissions as well as any required networking permissions.

**Step 5 – Check compartment selection**

I would verify that the user is trying to create the instance in the intended compartment.

**Step 6 – Check dependencies**

For instance creation, I would also verify whether the user has access to the required:

•	VCN

•	Subnet

•	Image

•	Shape

•	Block Volume resources, if applicable

**Final RCA**

If the user can see the compartment but cannot create the instance, the most likely cause is insufficient IAM permissions or missing permissions 
for one of the dependent resources.

I would update the IAM policy only with the minimum required permissions and then retest.



13. Important Interview Concept

Compartment vs IAM Policy

This is one of the most important points to remember.

```
Compartment
     ↓
Organizes OCI Resources
     ↓
IAM Policy
     ↓
Controls User/Group Access
```

A compartment does not itself decide what a user can do.

The access decision is based on IAM policies and permissions.


## 9. Quick Revision

**Compartment →** Logical container for OCI resources.

**Parent Compartment →** Determines the hierarchy.

**Child Compartment →** Compartment created under another compartment.

**Compartment Hierarchy →** Helps organize resources logically.

**IAM Policy →** Controls access to resources.

**Remember:**

Compartment organizes resources; IAM policies control access.





# Lab — IAM Policy in OCI

## 1. Objective

In this lab, we will create an **IAM Policy** in OCI and understand how to grant specific permissions to a **Group or Dynamic Group** for specific OCI resources within a defined scope.

The objective is to understand how OCI controls **who can access what resources, what actions they can perform, and where those permissions apply.**

## 2. What is an IAM Policy?

An **IAM Policy** is a set of instructions that defines **who can access which OCI resources, what actions they can perform, and where the access 
applies.**

**In simple terms:**

WHO → WHAT → WHERE



For example:


```
Network-Admins
      ↓
Manage VCN resources
      ↓
Production Compartment
```

Here:

•	**Who →** Network-Admins 

•	**What →** Manage VCN resources 

•	**Where →** Production Compartment 

An IAM Policy is therefore the **bridge between an identity and the resources it is allowed to access.**



## 3. Policy Statement

A **Policy Statement** is the actual instruction that grants permission.

A policy can contain **one or more policy statements.**

**The basic structure is:**

```
Allow group <group-name> to <verb> <resource-type> in location compartmet / tenancy <compartment-name>
```

A condition can also be added:

```
Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name> where <condition>
```

The **where condition is optional.**

## 4. Understand the Policy Statement

Consider this example:

```
Allow group Network-Admins to manage instance-family in compartment Production
```

**Break it down:**

```
Allow
  ↓
group Network-Admins
  ↓
manage
  ↓
instance-family
  ↓
in compartment Production
```

**Allow**

Specifies that the statement is granting permission.

**Group**

Specifies **who** is receiving the permission.

**Verb**

Specifies **what level of access** is being granted.

**Resource Type**

Specifies **which type of OCI resource** the permission applies to.

**Compartment**

Specifies **where the permission applies.**



## 5. IAM Policy Verbs

OCI policies use verbs to define the level of access.

The four commonly used verbs are:

**Inspect**

**Inspect** provides the lowest level of access.

It generally allows a user to **discover/list the existence of resources**, without providing access to detailed information.



**Read**

**Read** provides more access than Inspect.

It generally allows users to **view resource details and metadata**, but does not allow them to modify the resource.



**Use**

**Use** allows users to **work with existing resources** without providing the full administrative control associated with Manage.

For example, depending on the resource type, Use can allow operations such as starting or stopping an existing instance or attaching a volume.


**Manage**

**Manage** provides the highest general level of access.

It generally allows users to **create, update, and delete resources,** subject to the specific resource type and policy.

Your original lab summarizes the hierarchy as **Inspect → Read → Use → Manage.** 

**Interview Point**

Inspect is the lowest level, followed by Read, Use, and Manage as broader levels of access.



## 6. Resource Type

The **resource type** identifies the OCI service or resource family to which the policy applies.

Examples include:



instance-family

volume-family

virtual-network-family

object-family



For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

This means the policy applies to the relevant **networking resources** within the specified scope.

**Important**

The resource type is important because the same verb can provide different operations depending on the resource type.



## 7. Compartment Scope

The **compartment** defines the scope where the policy applies.

Example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

Here, the policy applies to the resources within the **Production compartment.**

The compartment therefore acts as an important **scope boundary** for the policy. 


## 8. Tenancy-Level Policy

A policy can also be created at the **Root compartment**, which is the tenancy-level scope.

For example:

```
Allow group Network-Admins to manage virtual-network-family in tenancy
```

When a policy needs to apply across the tenancy, the **Root compartment** is selected as the policy location/scope in the Console. Selecting Root when the policy is intended for the whole tenancy. 

**Interview Point**

Compartment-level policy provides a narrower scope, while tenancy-level policy can apply across the tenancy depending on the statement.

## 9. Where Condition

A policy can include an optional **where condition** to restrict the permission further.

Example structure:

```
Allow group <group-name> to <verb> <resource-type> in compartment <compartment-name> where <condition>
```

The **where clause adds an additional condition that must be satisfied for the permission to apply.**

This is useful when we want more granular control instead of granting the same permission to every matching resource in the scope.

## . Create IAM Policy

### Step 1 — Open Policies



Log in to the **OCI Console.**


Navigate to:

**Identity & Security → Identity → Policies**

### Step 2 — Select Policy Scope

On the Policies page, select the **compartment where you want to create the policy.**

For example:

Production

If the policy is intended to apply at the tenancy level, select the **Root compartment.**

### Step 3 — Create Policy

Click:

**Create Policy**



## 11. Enter Policy Information

Provide the basic information.

**Name**

Give the policy a meaningful and unique name.

**Example:**

Network_Admin_Policy

**Description**

Provide a short description of what access the policy provides.

**Example:**

Provides network administration access in the Production compartment.

Your original lab uses** Dev_Instance_Management** as an example policy name. 



## 12. Add Policy Statements

In the **Policy Builder**, we can create the policy statement using the guided options or use the **manual editor** to enter the statement 
directly.

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

The statement can then be understood as:

**Who?**

Network-Admins



**What?**

Manage networking resources



**Where?**

Production compartment



## 13. Add Tags

Tags are optional.

They can be used for **organization, tracking, governance, or automation.**

Your original lab recommends tags for tracking and automation. 



## 14. Create the Policy

After entering the required information and policy statements, click:

**Create**

The IAM Policy is now created.



## 15. How the Policy Works with a User

Suppose we have:

```
Vivek
   ↓
Network-Admins
   ↓
IAM Policy
   ↓
Virtual Network Resources
```

The user does not receive access simply because the user exists.

The user is a member of **Network-Admins**, and the policy grants the required permissions to that group.

Therefore:

```
User
  ↓
Group Membership
  ↓
Policy
  ↓
Permission
  ↓
Resource
```


## 16. How the Policy Works with a Dynamic Group

The same concept can be applied to **Dynamic Groups.**


For example:

```
Compute Instance
      ↓
Dynamic Group
      ↓
IAM Policy
      ↓
Object Storage
```

A policy can grant a Dynamic Group permission to access a specific OCI service.

This is useful for **resource-to-resource access**, such as a Compute Instance accessing Object Storage using its resource identity.

## 17. Group vs Dynamic Group in Policy

Normal Group

```
User
 ↓
Group
 ↓
IAM Policy
 ↓
Resource
```

Dynamic Group

```
OCI Resource
 ↓
Dynamic Group
 ↓
IAM Policy
 ↓
Resource
```

**Interview Point**

The policy syntax is conceptually similar, but the subject receiving the permission can be a normal Group or a Dynamic Group depending on the 
access requirement.



## 18. Principle of Least Privilege

When creating IAM policies, we should avoid giving unnecessary permissions.

For example:

If a user only needs to **view resources**, we should not automatically provide **Manage** access.

Instead, select the **lowest appropriate level of access** required for the task.

**Interview Answer**

I follow the principle of least privilege and grant only the permissions required for the user's or resource's responsibility.



## 19. Policy Inheritance / Compartment Hierarchy

OCI compartments are hierarchical, so policy scope should always be considered carefully.

When designing policies, we need to understand **where the policy is created and what compartment scope the statement specifies.**

For example:

```
Root
 └── Production
      └── Application
```

A policy design should clearly define which compartment or tenancy scope the permission is intended for.

**Interview Point**

While creating an IAM policy, I always verify both the policy location and the compartment specified in the policy statement.


## 20. Important Policy Limit

OCI enforces a limit of **500 policy statements along a single compartment path** 

**OCI has policy statement limits, so policy design should avoid unnecessary duplication and should remain manageable.**


## 21. Validation

After creating the policy, verify:

•	Policy exists in the intended **compartment/scope. **




•	Correct **Group or Dynamic Group** is specified. 

•	Correct **verb** is used. 

•	Correct **resource type** is specified. 

•	Correct **compartment or tenancy scope** is specified. 

•	Any **where condition** is correct. 

•	The intended user/resource has the expected access. 



## 22 . Important Interview Points

**IAM Policy**

Defines access to OCI resources.

**Policy Statement**

The actual permission instruction.

**Group**

Represents the users receiving the permission.

**Dynamic Group**

Represents OCI resources receiving permissions through resource identity.

**Verb**

Defines the level of access.

**Resource Type**

Defines which OCI resource/service the policy applies to.

**Compartment**

Defines the scope of the policy statement.

**Where Condition**

Adds additional restrictions to the policy.


**Least Privilege**

Grant only the required level of access.



## 25. Interview Questions & Answers

### Q1. What is an IAM Policy in OCI?

An IAM Policy is a set of statements that defines who can access which OCI resources, what actions they can perform, and where that access 
applies.

### Q2. What is a Policy Statement?

A Policy Statement is the actual instruction that grants a specific permission.

### Q3. What are the four main policy verbs?

Inspect, Read, Use, and Manage.

### Q4. What is the difference between Inspect and Read?

Inspect provides basic visibility of resources, while Read provides additional access to resource details and metadata.

### Q5. What is the difference between Read and Use?

Read primarily provides visibility, while Use allows permitted operations on existing resources without providing the broader administrative 
capabilities of Manage.

### Q6. What does Manage mean?

Manage generally provides the broadest level of control, including creating, updating, and deleting resources, depending on the resource type.

### Q7. What is a resource type in an IAM Policy?

It identifies the OCI resource or resource family to which the policy applies.

### Q8. What does the compartment in a policy statement represent?

It defines the scope where the policy permission applies.

### Q9. What is the purpose of the where clause?

It adds additional conditions that must be satisfied for the permission to apply.

### Q10. Can IAM Policies be applied to Dynamic Groups?

Yes. IAM Policies can grant permissions to Dynamic Groups, which is commonly used to provide OCI resource-based access.

### Q11. Can we give Manage access to everyone and restrict later?

No. It is better to follow the principle of least privilege and grant only the required permissions.

### Q12. What happens if a user is added to a group that has an IAM Policy?

The user can receive the permissions granted to that group by the applicable policy, subject to the policy scope and other applicable 
authorization controls.

### Q13. What is the difference between a Group and a Dynamic Group from a policy perspective?

A Group is used to represent users, while a Dynamic Group represents OCI resources. Both can be used as policy subjects to grant the required 
permissions.



## 26. Scenario-Based Interview Questions

### Scenario 1

**A developer needs only read access to resources in the Development compartment. How would you design the policy?**

I would create or use an appropriate developer group and grant the **minimum required read-level access** to the required resource types within 
the Development compartment.



### Scenario 2

**A Compute Instance needs access to Object Storage without storing user credentials. What would you do?**

I would use a **Dynamic Group with Instance Principal** and create an IAM Policy that grants the Dynamic Group the required Object Storage 
permissions.



### Scenario 3

**A user can see a resource but cannot modify it. What could be the reason?**

The user may have **Inspect or Read** permissions instead of the required **Use or Manage** permissions. I would check the applicable IAM 
Policies, group membership, resource type, and policy scope.



### Scenario 4

**A user has the correct group membership but still cannot access the resource. What would you check?**

I would verify the **IAM Policy**, the policy statement, **verb, resource type, compartment/tenancy scope,** any **where conditions**, and whether 
the user is actually a member of the intended group.







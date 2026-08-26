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


### Q14. What is the difference between an IAM Policy and a Policy Statement?

**Answer:**

An IAM Policy is a collection of one or more policy statements that define access.

A Policy Statement is the actual instruction that grants a specific permission.


**Interview Summary:**

**Policy =** Collection of permission statements

**Policy Statement =** Actual permission instruction

### Q15. How do you read an OCI IAM Policy statement?

Consider:

Allow group Network-Admins to manage virtual-network-family in compartment Production

I would break it down as:

```
Allow
  ↓
Group
  ↓
Verb
  ↓
Resource Type
  ↓
Compartment
```

•	Allow → Permission is being granted.

•	Network-Admins → Who receives the permission.

•	Manage → Level of access.

•	virtual-network-family → Resource type.

•	Production → Scope where the permission applies.

The basic interview formula is:

**WHO → WHAT → WHERE**


### Q16. What is a Resource Type in an IAM Policy?

**Answer:**

A Resource Type identifies the OCI resource or resource family to which the policy applies.

Examples include:

instance-family

volume-family

virtual-network-family

object-family

The resource type determines which OCI resources the policy statement applies to.





### Q17. What is the difference between a compartment-level policy and a tenancy-level policy?

**Answer:**

A **compartment-level** policy is designed for a narrower compartment scope.

A **tenancy-level** policy can be used when the permission needs to apply across the tenancy, depending on the policy statement.

For example:

Compartment Scope:



Allow group Network-Admins to manage virtual-network-family

in compartment Production

Whereas:

Tenancy Scope:



Allow group Network-Admins to manage virtual-network-family

in tenancy

For broader permissions, I would carefully review the requirement because tenancy-level access can provide significantly wider access.



### Q18. What is a where condition in an IAM Policy?

**Answer:**

A where condition adds an additional restriction to a policy statement.

where <condition>


It is useful when the permission needs to be more granular than simply granting access to every matching resource in the scope.




### Q19. Does creating an IAM Policy automatically give access to every user?

**Answer:**

No.

The policy applies to the specified policy subject, such as a Group or Dynamic Group, according to the policy statement.

### Q20. Can IAM Policies be applied to Dynamic Groups?

**Answer:**

Yes.

IAM Policies can grant permissions to Dynamic Groups.

This is commonly used when an OCI resource, such as a Compute Instance, needs to access another OCI service.



### Q21. Does creating a Group automatically provide access?

**Answer:**

No.

A Group only provides a way to organize users.

The actual permissions come from applicable IAM Policies.


### Q22. Does creating a Dynamic Group automatically provide permissions?

**Answer:**

No.

The Dynamic Group identifies OCI resources based on matching rules.

An IAM Policy is still required to define what those resources are allowed to access.


### Q23. What is the principle of Least Privilege in IAM?

**Answer:**

Least Privilege means granting only the minimum permissions required to perform a specific task.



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

### Scenario: Network Team Needs Production Network Access

**Interviewer:**

You are working as an OCI Administrator for a production environment.

The organization has a Network team with multiple administrators. They need to manage VCNs, subnets, route tables, and other networking resources 
in the Production compartment.

However, they should not receive unnecessary access to Compute or Database resources.

How would you implement this?

**Answer:**

First, I would create or use a dedicated group for the Network team, for example:

Network-Admins

I would add the required administrators to this group.

Then I would create an IAM Policy that grants the required networking permissions within the Production compartment.

For example:

Allow group Network-Admins to manage virtual-network-family

in compartment Production

I would then validate that:

•	Network administrators can manage the required networking resources.

•	They do not receive unnecessary Compute or Database permissions.

•	The policy is created at the correct scope.

•	The correct group is referenced.

•	The resource type is correct.

•	The compartment scope is correct.

This approach follows the principle of least privilege.



### Scenario-Based Cross Questions

**Q1. Why did you create a separate Network-Admins group?**

**Answer:**

Because multiple users have similar responsibilities and require similar permissions.

Instead of creating individual policies for every user, I can manage access centrally through a group.

This makes access management more scalable and easier to maintain.



**Q2. Why didn't you give Network-Admins Manage access to the entire Production compartment?**

**Answer:**

Because that would potentially provide unnecessary access to resources outside the Network team's responsibility.

I would restrict the policy to the required resource type, such as virtual-network-family, and the required compartment scope.

This follows least privilege.



**Q3. A Network Administrator can manage VCNs but cannot create a Compute Instance. Is that expected?**

**Answer:**

Yes, if the IAM Policy only grants permissions on the networking resource family.

For example:

Allow group Network-Admins to manage virtual-network-family

in compartment Production

This does not automatically grant Compute management permissions.

If Compute access is genuinely required, a separate appropriate policy would be needed.



**Q4. A user is a member of Network-Admins but cannot manage a VCN. What would you check?**

**Answer:**

I would check:

1.	User's group membership.

2.	IAM Policy.

3.	Policy statement.

4.	Verb.

5.	Resource type.

6.	Compartment scope.

7.	Policy location.

8.	Any where condition.

9.	Whether the VCN is actually within the intended scope.



## 26. Troubleshooting Scenario

### Scenario: User Can See VCN but Cannot Modify It

**Interviewer:**

A Network Administrator says:

"I can see the VCN in the Production compartment, but I cannot modify it."

How would you troubleshoot this?

**Answer:**

I would troubleshoot it systematically.

**Step 1 – Check Group Membership**

I would verify whether the user is actually a member of the expected Network-Admins group.

**Step 2 – Check IAM Policy**

I would verify whether the group has an appropriate IAM Policy.

**Step 3 – Check the Verb**

If the user only has:

inspect

or:

read

they may be able to view the VCN but not modify it.

I would verify whether the required operation needs Use or Manage permissions.

**Step 4 – Check Resource Type**

I would verify that the policy applies to the correct networking resource family.

**Step 5 – Check Compartment Scope**

I would verify that the VCN is actually located in the Production compartment covered by the policy.

**Step 6 – Check Policy Location**

I would verify where the policy was created and how that interacts with the intended policy scope.

**Step 7 – Check where Conditions**

If the policy contains a where condition, I would verify that the VCN and requested operation satisfy that condition.

**Step 8 – Test Again**

After identifying and correcting the issue, I would test the operation again and verify that the user can perform the required action.

**Possible RCA**

The most likely causes could be:

•	Incorrect group membership

•	Missing IAM Policy

•	Incorrect verb

•	Incorrect resource type

•	Incorrect compartment scope

•	Incorrect policy location

•	Restrictive where condition



### Scenario: Compute Instance Needs Object Storage Access

**Interviewer:**

A production Compute Instance needs to read objects from Object Storage.

The security team does not allow OCI user credentials to be stored on the server.

How would you provide access?

**Answer:**

I would use a Dynamic Group with Instance Principal.

The architecture would be:

```
Compute Instance
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
Object Storage
```


First, I would create a Dynamic Group with a matching rule that identifies the required Compute Instance.

Then I would create an IAM Policy granting the Dynamic Group the minimum required Object Storage permission.

For example, if the application only needs to read objects, I would grant only the required read-level Object Storage permission instead of 
unnecessary write or administrative permissions.

Finally, I would configure the application to use the supported Instance Principal/resource identity mechanism and validate the access.



### Troubleshooting Scenario – Dynamic Group Access Denied

**Interviewer:**

The Compute Instance was previously able to access Object Storage, but now the application receives an Access Denied error.

What would you check?

**Answer:**

I would check the following:

1.	**Dynamic Group matching rule**

o	Is the instance still matching the rule?

2.	**Dynamic Group**

o	Is the correct Dynamic Group being used?

3.	**IAM Policy**

o	Is the Dynamic Group referenced correctly?

4.	**Policy permission**

o	Does the policy provide the required Object Storage operation?

5.	**Policy scope**

o	Is the correct compartment or tenancy scope specified?

6.	**Object Storage target**

o	Is the application accessing the correct bucket and object?

7.	**Authentication**

o	Is the application using the expected Instance Principal/resource identity mechanism?

8.	**Application operation**

o	Is it trying to read, write, delete, or perform another operation that requires different permissions?


I would identify the failing point, correct the configuration, and retest.

### Advanced Cross Questions

**Q1. Why is IAM Policy considered the bridge between identity and resources?**

**Answer:**

Because the policy connects the identity, such as a Group or Dynamic Group, with the resources it is allowed to access and defines the permitted 
actions and scope.

```
Identity
   ↓
IAM Policy
   ↓
Permission
   ↓
OCI Resource
```


**Q2. If a user has Read access, can the user necessarily modify the resource?**

**Answer:**

No.

Read primarily provides visibility into resource details and metadata.

Modification requires the appropriate Use or Manage permissions depending on the operation and resource type.



**Q3. If a user has Manage access to networking resources, can they automatically manage Compute resources?**

**Answer:**

No.

The policy's resource type determines which resources the permission applies to.

A policy for virtual-network-family does not automatically provide Compute management permissions.



**Q4. Why should we avoid unnecessarily broad tenancy-level policies?**

**Answer:**

Because they can provide access across a much wider scope than required.

I would prefer a narrower compartment and resource scope whenever possible and follow least privilege.



**Q5. How would you troubleshoot an IAM issue before changing the policy?**

**Answer:**

I would first verify the existing configuration:

```
User
 ↓
Group Membership
 ↓
IAM Policy
 ↓
Verb
 ↓
Resource Type
 ↓
Policy Scope
 ↓
Where Condition
 ↓
Target Resource

I would identify the exact missing permission before making any policy change.



**Q6. Why is policy design important in a production environment?**

**Answer:**

Poorly designed policies can provide excessive access, create security risks, and make access management difficult.

In production, I would design policies around:

•	Least privilege

•	Resource ownership

•	Team responsibilities

•	Compartment structure

•	Required resource types

•	Operational requirements

•	Governance



## 31. Quick Revision – IAM Policy

**IAM Policy →** Defines who can access what, what they can do, and where.

**Policy Statement →** Actual permission instruction.

**Group →** Human users.

**Dynamic Group →** OCI resources.

**Verb →** Defines access level.

Inspect → Read → Use → Manage

**Resource Type →** Defines the OCI resource/service family.

**Compartment →** Defines policy scope.

**Tenancy →** Broader tenancy-level scope.

**Where Condition →** Adds additional restrictions.

**Least Privilege →** Grant only the required permissions.










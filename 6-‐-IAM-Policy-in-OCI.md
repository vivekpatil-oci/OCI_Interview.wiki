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

**Answer:**

An IAM Policy in OCI defines **who can access which OCI resources, what actions they can perform, and where that access applies**.

In simple terms:

**WHO → WHAT → WHERE**

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

Here:

•	**WHO** → Network-Admins


•	**WHAT** → manage virtual-network-family

•	**WHERE** → Production compartment

In a production environment, I design policies according to the **least-privilege principle** and give users only the access required for their 
job.

________________________________________

### Q2. What is a Policy Statement?

**Answer:**

A Policy Statement is the actual permission instruction written in OCI policy language.


Example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

A single IAM Policy can contain one or more policy statements.

**Interview point:**

**Policy = Collection of policy statements**

**Policy Statement = Individual permission instruction**

________________________________________

### Q3. What is the basic syntax of an OCI IAM Policy?

**Answer:**

The basic syntax is:

```
Allow <subject> to <verb> <resource-type> in <location> where <conditions>
```

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```
I read the statement from left to right:

```
Allow
 ↓
Subject
 ↓
Verb
 ↓
Resource Type
 ↓
Location
 ↓
Optional Condition
```
This is one of the most important formulas I use while troubleshooting IAM issues.
________________________________________

### Q4. What are the four IAM policy verbs?

**Answer:**

OCI provides four main policy verbs:

* Inspect

* Read

* Use

* Manage

They generally increase in privilege in this order:

Inspect → Read → Use → Manage

•	**Inspect** – basic visibility/listing

•	**Read** – inspect plus ability to retrieve resource details

•	**Use** – read plus ability to work with existing resources; exact permissions depend on the resource type

•	**Manage** – broadest permissions for that resource type

The exact API operations covered by a verb depend on the resource type.

________________________________________

### Q5. What is the difference between Inspect and Read?


**Answer:**

**Inspect** mainly provides visibility such as listing resources.

**Read** includes Inspect and provides additional ability to retrieve resource details and metadata.

For example, an auditor may need Inspect or Read access depending on the requirement.

________________________________________

### Q6. What is the difference between Read and Use?

**Answer:**

Read mainly provides visibility and retrieval of resource information.

Use includes Read and allows permitted operations on existing resources.

However, I would not assume that every update operation is covered by Use because OCI permissions are resource-specific.

So during troubleshooting, I check the **required operation and resource type** instead of assuming that Use always means full modification 
access.

________________________________________

### Q7. What does Manage mean?

**Answer:**

Manage provides the broadest level of permissions for the specified resource type.

Depending on the resource type, it can include operations such as:

•	Create

•	Update

•	Delete

•	Other administrative operations

I use Manage only when the business requirement actually requires administrative access.

________________________________________

### Q8. What is a Resource Type?

**Answer:**

A Resource Type identifies the OCI resource or resource family to which the policy applies.

Examples:

•	instance-family

•	volume-family

•	virtual-network-family

•	object-family

A family resource type covers multiple related resources.

For example:

virtual-network-family

can cover networking resources such as VCNs, subnets, route tables and security lists.

________________________________________

### Q9. What is a Compartment in an IAM Policy?

**Answer:**

The compartment in a policy statement defines the **resource scope** where the permission applies.

Example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

Here, **Production** is the policy's resource scope.

________________________________________

### Q10. What is the difference between in compartment and in tenancy?

**Answer:**

in compartment limits the permission to the specified compartment scope.

Example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

In tenancy gives the specified permission across the tenancy for that resource type.

Example:

```
Allow group Network-Admins to manage virtual-network-family in tenancy
```

Because tenancy-level scope can be much broader, I would use it only when the requirement genuinely needs that level of access.

OCI policy syntax supports both compartment and tenancy locations.

________________________________________

### Q11. What is a where condition?

**Answer:**

A where condition provides an additional restriction to a policy statement.

Basic structure:

```
Allow <subject> to <verb> <resource-type> in <location> where <condition>
```

It is useful when the access requirement is more granular than simply allowing access to all matching resources within a compartment.

During troubleshooting, if a user has the correct group, verb and resource type but access is still denied, I also check the where condition.

________________________________________

### Q12. Does creating a Group automatically provide access?

**Answer:**

No.

A Group is used to organize users.

The actual permissions come from IAM Policies.

For example:

```
User
 ↓
Group
 ↓
IAM Policy
 ↓
Permission
 ↓
OCI Resource
```

So adding a user to a group does not automatically give access unless an applicable policy grants that group permissions.
________________________________________

### Q13. What is the difference between a Group and a Dynamic Group?

**Answer:**

A **Group** is generally used for human users.

A **Dynamic Group** is used to identify OCI resources such as Compute Instances or other supported resource principals based on matching rules.

Both can be referenced as policy subjects.

Example:

Allow group Network-Admins to ...

or:

Allow dynamic-group App-Instances to ...

________________________________________

### Q14. Does creating a Dynamic Group automatically provide permissions?

**Answer:**

No.

A Dynamic Group only identifies resources that match its rule.

An IAM Policy is still required to define what those resources are allowed to access.

For example:

```
Dynamic Group
      ↓
IAM Policy
      ↓
Object Storage
```



### Q15. Can IAM Policies be applied to Dynamic Groups?

**Answer:**

Yes.

A Dynamic Group can be used as the subject of an IAM Policy.

This is commonly used when a Compute Instance needs to access another OCI service without storing user credentials on the server.

________________________________________

### Q16. What is Policy Inheritance in OCI?

**Answer:**

OCI compartments inherit applicable policies from their parent compartments.

For example:

```
Production
   |
   +--- Application
   |
   +--- Database
```

If a policy applies at the Production compartment level, the permissions can also apply to resources in its child compartments.

Therefore, when troubleshooting access, I don't check only the policy directly associated with the target compartment. I also check policies 
inherited from parent compartments.

OCI documents this as a core IAM policy behavior.

________________________________________

### Q17. What is the difference between policy location and policy scope?

**Answer:**

This is an important real-time concept.

A policy is **attached to a compartment** or to the tenancy/root compartment.

Inside the policy statement, I specify the **location where the permission applies**.

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

The policy itself has an attachment location, while the statement specifies the resource scope.

When troubleshooting, I check both because they affect how the policy is administered and applied.

OCI requires a policy to be attached to either the tenancy/root compartment or a child compartment.
________________________________________

### Q18. Can a policy created in a parent compartment affect child compartments?

**Answer:**

Yes.

OCI supports policy inheritance.

If a policy applies to a parent compartment, the applicable permissions can be inherited by child compartments.

Therefore, before reducing or changing permissions, I check whether the access is coming from an inherited policy.

________________________________________

### Q19. What is the Principle of Least Privilege?

**Answer:**

Least Privilege means granting only the minimum permissions required to perform a specific job.

For example, if the Network team only needs to manage networking resources, I would prefer:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

instead of:

```
Allow group Network-Admins to manage all-resources in compartment Production
```

The second policy is much broader and may give unnecessary access to Compute, Database and other resources.
________________________________________

### Q20. Why should we avoid unnecessarily broad tenancy-level policies?

**Answer:**

Because they can provide access across a much wider scope than required.

In production, I would first understand:

•	What resource is required?

•	Which team needs access?

•	Which operation is required?

•	Which compartment contains the resource?

•	Is access required across the entire tenancy?

Then I would create the narrowest policy that satisfies the requirement.

________________________________________

### Real-Time IAM Scenario – Network Team

**Scenario 1: Network Team Needs Production Network Access**

**Interviewer:**

You are working as an OCI Administrator in a production environment.

The Network team needs to manage:

•	VCNs

•	Subnets

•	Route Tables

•	Security Lists

•	Other networking resources

They should not receive unnecessary access to Compute or Database resources.

How would you implement this?

**Answer:**

First, I would create or use a dedicated group:

Network-Admins

I would add the required Network administrators to this group.

Then I would create an IAM Policy with the required networking permissions.

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

I would then validate:

1.	The correct users are members of Network-Admins.

2.	The policy references the correct group.

3.	The resource type is correct.

4.	The Production compartment is correct.



5.	The Network team can perform the required operations.

6.	The policy does not unnecessarily grant Compute or Database permissions.

7.	No inherited policy is unintentionally providing broader access.

This follows the principle of least privilege.

________________________________________

**Follow-up 1: Why did you create a separate Network-Admins group?**

**Answer:**

Because multiple administrators have similar responsibilities and require similar permissions.

Instead of creating separate policies for every user, I can centrally manage access through the group.

This makes access management easier to maintain and audit.

________________________________________

**Follow-up 2: Why didn't you give Manage access to all resources?**

**Answer:**

Because the Network team does not require administrative access to every OCI resource.

Their requirement is limited to networking.

Therefore, I would scope the policy to:

virtual-network-family

rather than:

all-resources

This reduces unnecessary permissions.

________________________________________

**Follow-up 3: Can Network-Admins manage Compute instances with this policy?**

**Answer:**

No.

A policy on:

virtual-network-family

does not automatically provide Compute management permissions.

If Compute access is required, I would create a separate policy based on the actual requirement.

________________________________________

###  Real-Time Troubleshooting – User Can See VCN but Cannot Modify It

**Scenario 2**

**Interviewer:**

A Network Administrator says:

"I can see the VCN in Production, but I cannot modify it."

How would you troubleshoot this?

**Answer:**

I would troubleshoot it systematically rather than immediately changing the policy.

**Step 1 – Check User Group Membership**

First, I would verify that the user is actually a member of the expected group.

For example:

Network-Admins

**Step 2 – Check Applicable IAM Policies**

I would check all policies that could apply to the user, including policies inherited from parent compartments.

**Step 3 – Check the Verb**

If the user only has:

inspect

or:

read

they may be able to view the resource but may not have the permission required for the requested modification.

I would identify the exact operation the user is trying to perform and check which permission is required.

**Step 4 – Check Resource Type**

I would verify that the policy applies to the correct resource type.

For example:

virtual-network-family

**Step 5 – Check Compartment Scope**

I would verify that the VCN is within the compartment/resource scope covered by the policy.

**Step 6 – Check Policy Attachment and Inheritance**

I would check where the policy is attached and whether the permission is inherited from a parent compartment.

**Step 7 – Check where Conditions**

If the policy contains a condition, I would verify that the requested operation and target resource satisfy the condition.



**Step 8 – Identify the Exact Missing Permission**

Before changing anything, I would identify exactly which permission is missing.

**Step 9 – Make the Minimum Required Change**

I would modify the policy only if required, following least privilege.


**Step 10 – Retest**

Finally, I would ask the user to retry the operation and confirm that the required action now works.

**Possible RCA**

The root cause could be:

•	Incorrect group membership

•	Missing policy

•	Incorrect verb

•	Incorrect resource type

•	Incorrect compartment scope

•	Policy inheritance

•	Restrictive where condition

•	Incorrect policy attachment

•	The requested operation requires a higher permission than currently granted

________________________________________

### Real-Time Scenario – Compute Instance Needs Object Storage

**Scenario 3**

**Interviewer:**

A production Compute Instance needs to read objects from Object Storage.

The security team does not allow OCI user credentials to be stored on the server.

How would you provide access?

**Answer:**

I would use a **Dynamic Group with Instance Principal**.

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

Then I would create an IAM Policy that grants the Dynamic Group the minimum required Object Storage permission.

If the application only needs to read objects, I would not provide unnecessary write or delete permissions.

Then I would configure the application to use the supported instance identity mechanism and test the access.

**Follow-up: Why not create an OCI user and store its credentials?**

**Answer:**

Because storing long-lived user credentials on a production server increases credential-management and security risks.

For OCI resource-to-resource access, I would prefer an appropriate resource identity mechanism such as Instance Principal when supported by the 
service and requirement.

________________________________________

### Real-Time Troubleshooting – Dynamic Group Access Denied

**Scenario 4**

**Interviewer:**

A Compute Instance was previously able to access Object Storage, but now the application receives:

Access Denied

How would you troubleshoot it?

**Answer:**

I would follow this sequence:

```
Compute Instance
      ↓
Dynamic Group Rule
      ↓
Dynamic Group Membership
      ↓
IAM Policy
      ↓
Policy Permission
      ↓
Policy Scope
      ↓
Object Storage Target
      ↓
Application Operation
      ↓
Authentication
```

**Step 1 – Check Dynamic Group Rule**

I would verify whether the Compute Instance still matches the Dynamic Group rule.

**Step 2 – Check Dynamic Group**

I would confirm that the correct Dynamic Group is being used.

**Step 3 – Check IAM Policy**

I would verify that the policy references the correct Dynamic Group.

**Step 4 – Check Permission**

I would verify that the policy allows the required Object Storage operation.

For example, if the application is reading an object, I would confirm that the required read permission exists.

**Step 5 – Check Scope**

I would verify that the bucket/object is within the policy's applicable scope.

**Step 6 – Check Target Resource**

I would confirm that the application is accessing the expected bucket and object.

**Step 7 – Check Authentication**

I would verify that the application is actually using the expected Instance Principal/resource identity mechanism.

**Step 8 – Check Application Operation**

I would determine whether the application is trying to:

Read

Write

Delete

List

because different operations can require different permissions.

**Step 9 – Retest**

After identifying the exact issue, I would make the minimum required correction and retest.

________________________________________

### Q21. Why is IAM Policy considered the bridge between identity and resources?

**Answer:**

Because the IAM Policy connects the identity with the OCI resources and defines what actions that identity can perform and within what scope.

The flow is:

```
Identity
   ↓
IAM Policy
   ↓
Permission
   ↓
OCI Resource
```
________________________________________

### Q22. If a user has Read access, can the user necessarily modify the resource?

**Answer:**

No.

Read primarily provides access to resource information.

Modification requires the appropriate permission for the requested operation.

I would check the resource type and exact operation instead of assuming that Read allows modification.

________________________________________

### Q23. If a user has Manage access to networking resources, can they automatically manage Compute?

**Answer:**

No.

The resource type controls which resources the policy applies to.

For example:

```
Allow group Network-Admins to manage virtual-network-family in compartment Production
```

does not automatically give Compute management permissions.

________________________________________

### Q24. How would you troubleshoot an IAM issue before changing a policy?

**Answer:**

I would follow this sequence:

```
User
 ↓
Group Membership
 ↓
Applicable IAM Policies
 ↓
Policy Inheritance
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
 ↓
Requested Operation
```

I would identify the exact missing permission before changing the policy.

This prevents unnecessary privilege escalation.

________________________________________

### Q25. What would you check if the user has the correct group but still gets Unauthorized?

**Answer:**

I would check:

1.	Group membership

2.	Applicable IAM policy

3.	Policy subject

4.	Verb

5.	Resource type

6.	Compartment/tenancy scope

7.	Policy inheritance

8.	where conditions

9.	Target resource compartment

10.	Exact operation being attempted

11.	Whether the resource/service has any additional authorization requirements

Then I would identify the missing permission and make the minimum required change.

________________________________________


### Q26. Why is IAM policy design important in a production environment?

**Answer:**

IAM policy design is important because incorrect permissions can lead to excessive access and security risks.

In production, I consider:

•	Least privilege

•	Team responsibilities


•	Resource ownership


•	Compartment structure

•	Required resource types

•	Required operations


•	Policy inheritance

•	Security and governance

•	Auditability

My goal is to provide enough access for the team to perform its job without unnecessarily expanding its privileges.

________________________________________

### Real-Time Production Scenario – Access Request

**Scenario 5**

**Interviewer:**

An application team raises a request:

"We need access to a Production Object Storage bucket."

What would you do?

**Answer:**

I would not immediately provide Manage access.

First, I would clarify:

1.	Which application requires access?

2.	Which bucket?

3.	What operation is required?

4.	Read?

5.	Write?

6.	Delete?

7.	List?

8.	Is access required continuously or temporarily?

9.	Which identity will access the bucket?

10.	What is the required scope?

Then I would design the policy based on the actual requirement.

For example, if the application only needs to read objects, I would grant the minimum required read-level access instead of full administrative 
access.

Then I would test the application and document the access.

________________________________________

### Real-Time Production Scenario – User Suddenly Gets Access

**Scenario 6**

**Interviewer:**

A user suddenly gets access to a resource that they were not previously able to access. What would you check?

**Answer:**

I would investigate the source of the permission.

I would check:

```
User
 ↓
Group Membership
 ↓
New Group?
 ↓
IAM Policies
 ↓
Inherited Policies
 ↓
Dynamic Group / Resource Identity
 ↓
Policy Scope
 ↓
Recent IAM Changes
```

I would compare the current configuration with the previous configuration and identify what changed.

I would avoid simply removing permissions before understanding why the access was granted.

________________________________________

###  Real-Time Production Scenario – User Loses Access After Compartment Change

**Scenario 7**

**Interviewer:**

A user had access to a resource yesterday, but today the resource was moved to another compartment and the user cannot access it.

What would you check?

**Answer:**

I would first confirm the resource's current compartment.

Then I would check whether the user's policy scope covers the new compartment.

I would also check:

•	Group membership

•	Applicable policies

•	Parent compartment policies

•	Policy inheritance

•	Resource type

•	Verb

•	where conditions

If the resource moved outside the user's authorized scope, the existing policy may no longer provide the required access.

I would then determine whether the business requirement justifies extending access to the new compartment.

________________________________________

### Real-Time Scenario – Broad Access Request

**Scenario 8**

**Interviewer:**

A senior user asks:

"Give me Manage access to the entire tenancy. I need to troubleshoot a production issue."

How would you respond?

**Answer:**

I would first understand the exact troubleshooting requirement.

I would not automatically provide broad tenancy-level Manage access.

I would determine:

•	Which resource is affected?

•	Which operation is required?

•	Which compartment?

•	Which service?

•	What permissions are actually required?

•	Is temporary access sufficient?

Then I would provide the minimum required access according to the organization's approval and security process.

This follows least privilege.

________________________________________

### Interview Cross Questions

**Q: Why don't you directly modify the IAM policy when a user reports Access Denied?**

**Answer:**

Because Access Denied does not automatically mean that the user needs broader permissions.

The issue could be:

•	Wrong group

•	Wrong compartment

•	Wrong resource type

•	Wrong policy scope

•	Missing permission

•	Policy condition

•	Resource moved to another compartment

•	Dynamic Group rule issue

•	Application using the wrong identity

I first identify the root cause and then make the minimum required change.

________________________________________

**Q: What is your first step when troubleshooting an IAM issue?**

**Answer:**

My first step is to understand:

**Who is accessing what resource, what operation are they trying to perform, and where is the resource located?**

Then I trace:

Identity → Group → Policy → Permission → Scope → Resource → Operation

________________________________________

**Q: What is the most important IAM security principle you follow?**

**Answer:**

Least privilege.

I grant only the access required for the user's or application's actual responsibility.

________________________________________

**Q: How do you validate an IAM policy change?**

**Answer:**

I validate the change by:

1.	Confirming the intended user or dynamic group.

2.	Confirming the required resource.

3.	Confirming the exact operation.

4.	Verifying the policy scope.

5.	Checking that unnecessary permissions were not introduced.

6.	Testing the required operation.

7.	Confirming that unrelated resources remain inaccessible.

8.	Documenting the change according to the organization's change process.

________________________________________

### Quick Revision – IAM Policy

```
IAM Policy
    ↓
Defines access

Policy Statement
    ↓
Actual permission instruction
```

```
Subject
    ↓
Group / Dynamic Group

Verb
    ↓
Inspect / Read / Use / Manage
```

```
Resource Type
    ↓
Which OCI resource/service family

Location
    ↓
Compartment / Tenancy
```

```
Where Condition
    ↓
Additional restriction
```

```
Policy Attachment
    ↓
Where the policy is attached
```

```
Policy Inheritance
    ↓
Parent policy can apply to child compartments
```

```
Least Privilege
    ↓
Grant only required access
```

**Most Important Interview Formula**

```
WHO
 ↓
WHAT
 ↓
WHERE
 ↓
UNDER WHICH CONDITIONS
 ↓
FOR WHICH OPERATION
```

**IAM Troubleshooting Formula**

```
User / Resource Identity
        ↓
Group / Dynamic Group
        ↓
Applicable Policy
        ↓
Policy Inheritance
        ↓
Verb
        ↓
Resource Type
        ↓
Scope
        ↓
Where Condition
        ↓
Target Resource
        ↓
Requested Operation
        ↓
Retest
```

**Production Mindset**

When an interviewer gives me an IAM problem, I should not say:

"I will give Manage access."

Instead, I should say:

"First I will identify the exact operation, resource, identity and required permission. Then I will check the applicable policies and scope. If a 
permission is genuinely missing, I will make the minimum required policy change and retest."

That answer demonstrates **IAM knowledge + troubleshooting ability + production mindset + least privilege**.



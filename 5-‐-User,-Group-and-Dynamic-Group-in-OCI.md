# Lab  — User, Group and Dynamic Group in OCI

## 1. Objective

In this lab, we will create an **OCI IAM User**, create a **Group**, add the User to the Group, and understand how **Dynamic Groups** are used for OCI resources.

The objective is to understand the difference between **human identities and resource identities** and how they are used with **IAM Policies** to provide controlled access.

## 2. User

A **User** represents an identity that can interact with OCI resources and services according to the permissions assigned to that identity.

Users are managed within an **Identity Domain.**

For example:

```
Identity Domain
      │
      └── User
          └── Vivek
```

## 3. Group

A **Group** is a collection of users who require similar access.

For example:

```
Network-Admins
     │
     ├── User A
     ├── User B
     └── User C
```

Instead of managing similar permissions individually for every user, we can manage access through the **Group** using IAM Policies.

**Important**

A group itself does not automatically receive access to OCI resources.

The required permissions are defined through **IAM Policies.**


## 4. Create a User

### Step 1

Log in to the **OCI Console.**

Go to:

**Identity & Security → Identity → Domains**

Select the required **Identity Domain.**

### Step 2

Go to:

**Users → Create User**

### Step 3

Enter the required details:

•	**First Name**

•	**Last Name**

•	**Username**

•	**Email**

### Step 4

Click **Create.**

The user is now created in the selected Identity Domain.



## 5. Create a Group

### Step 1

Inside the Identity Domain, go to:

**Groups**

Click **Create Group.**

### Step 2

Enter:

•	**Group Name**

•	**Description**

**Example:**

Network-Admins

### Step 3

Click **Create Group.**

The group is now created.


## 6. Add User to Group

Open the required user's details.

Go to the **Groups** section.

Select **Add User to Groups.**

Select the required group and add the user.

For example:

```
Vivek
   ↓
Network-Admins
```

Now the user is a member of the **Network-Admins** group.

## 7. Group-Based Access Model

The normal user access model can be represented as:

```
User
  ↓
Group
  ↓
IAM Policy
  ↓
OCI Resource
```

For example:

```
Vivek
  ↓
Network-Admins
  ↓
IAM Policy
  ↓
VCN / Subnet / Route Table
```

The **IAM Policy** determines what the group is allowed to do.


## 8. What is a Dynamic Group?

A **Dynamic Group** is a logical collection of **OCI resources** that are identified dynamically using **matching rules.**

Unlike a normal group, a Dynamic Group does **not contain human users.**

For example:

```
Dynamic Group
      │
      ├── Compute Instance 1
      ├── Compute Instance 2
      └── Compute Instance 3
```

The resources become members of the Dynamic Group when they satisfy the configured **matching rule.**

## 9. Normal Group vs Dynamic Group


**Normal   Group** | **Dynamic   Group**
-- | --
Contains **Users** | Contains **OCI   Resources**
Used mainly   for human identities | Used mainly   for resource/workload identities
Users are   added to the group | Resources   match a **rule**
Example:   Network-Admins | Example:   Compute instances
Used with IAM   Policies | Used with IAM   Policies
Human access | Resource-based   access

**Remember**

**Group** = Users

**Dynamic Group** = OCI Resources



## 10. Why Do We Need Dynamic Groups?

Suppose a Compute Instance needs to access an OCI service such as **Object Storage.**

One approach would be to store user credentials on the instance.

That is not a good security practice.

Instead, we can use:

```
Compute Instance
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
Object Storage
```

The instance can then use a **resource identity / Instance Principal** to authenticate to OCI services without storing a user's OCI credentials on the instance.

## 11. Dynamic Group and Instance Principal

This is an important interview concept.


**Instance Principal** allows a Compute Instance to make authenticated API calls to OCI services without requiring a user's API key or password to 


be stored on the instance.

The relationship is:



```
Compute Instance
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
OCI Service
```

For example:

```
Compute Instance
       ↓
Dynamic Group
       ↓
Policy
       ↓
Object Storage
```

The Dynamic Group identifies **which instances are trusted**, while the IAM Policy defines **what those instances are allowed to do.**

## 12. Dynamic Group Matching Rule

A Dynamic Group uses a **matching rule** to determine which OCI resources belong to it.

Conceptually:


```
Matching Rule
      ↓
Find matching OCI resources
      ↓
Dynamic Group Membership
```

For example, a rule can be designed to include specific Compute Instances or instances based on defined resource attributes.

**The important interview point is:**

Dynamic Group membership is determined by matching rules rather than manually adding users.

## 13. Create a Dynamic Group

### Step 1

Open:


**Identity & Security → Identity → Dynamic Groups**

### Step 2

Click:

**Create Dynamic Group**

### Step 3

Provide:

•	**Name**

•	**Description** 

•	**Matching Rules**

### Step 4

Create the Dynamic Group.

The matching resources can then be treated as members of the Dynamic Group.



## 14. Dynamic Group Access Model

Suppose we have two Compute Instances:

App-Server-01

App-Server-02

**We can have:**

```
App-Server-01 ─┐
               ├──> Application-Instances
App-Server-02 ─┘
                      ↓
                 IAM Policy
                      ↓
                 Object Storage
```

The IAM Policy determines what those instances are allowed to access.

## 15. User Group vs Dynamic Group — Practical Example

**Human Administrator**

```
Vivek
  ↓
Network-Admins
  ↓
IAM Policy
  ↓
Network Resources
```

Here, **Vivek is a human user**, so we use a normal Group.

**Compute Instance**

```
Compute Instance
  ↓
Dynamic Group
  ↓
IAM Policy
  ↓
Object Storage
```

Here, the **Compute Instance is a resource**, so a Dynamic Group can be used.


## 16. Validation

For the normal Group, verify:

```
User
  ↓
Group
```
For the Dynamic Group, verify:

```
OCI Resource
  ↓
Matching Rule
  ↓
Dynamic Group
```

Then verify that the relevant IAM Policy grants the required permissions.

## 17. Important Security Concept

Dynamic Groups are useful because they avoid putting **user credentials or API keys directly on compute resources** for OCI service-to-service 
access.

This supports a more secure approach based on **resource identity and least privilege.**


## 18. Least Privilege

Whether we are managing users or resources, we should follow the principle of **Least Privilege.**

It means:

Give only the **minimum permissions required** to perform the required task.

For example, if a Compute Instance only needs to read objects from Object Storage, we should not give it unnecessary administrative permissions.


## 19. User, Group, Dynamic Group and Policy Relationship

This is the most important diagram from this lab:

```
                    IAM
                     │
          ┌──────────┴──────────┐
          │                     │
        Human                 Resource
        Identity              Identity
          │                     │
        User              OCI Resource
          │                     │
        Group            Dynamic Group
          │                     │
          └──────────┬──────────┘
                     ↓
                IAM Policy
                     ↓
              OCI Resources
```

**Simple Interview Version**

Users are organized into Groups, while OCI resources can be organized into Dynamic Groups. IAM Policies then define what those identities are allowed to do.


## 20. Interview Questions & Answers

### Q1. What is a User in OCI?

**Answer:**

An OCI **User** represents an identity that can interact with OCI resources and services based on the permissions granted through IAM policies.

A user can be assigned to one or more groups, and the user's effective access is determined by the applicable IAM policies.

**Interview Point:**

**User = Human Identity**

________________________________________

### Q2. What is a Group in OCI?

**Answer:**

A **Group** is a collection of IAM users who require similar access to OCI resources.

Instead of creating separate policies for every user, we can create a group and assign the required IAM policies to that group.

**Example:**

```
Network Admin 1 ─┐
Network Admin 2 ─┤
Network Admin 3 ─┼── Network-Admins Group
Network Admin 4 ─┘
                         ↓
                    IAM Policy
                         ↓
                 Network Resources
```

**Interview Point:**

**Group = Collection of Users**

________________________________________

### Q3. Why do we use Groups?

**Answer:**

We use Groups to provide **centralized and scalable access management**.

If multiple users have the same responsibilities, I can add them to a common group and assign the required IAM policy to that group.

This makes access management easier when users join, leave, or change roles.

________________________________________

### Q4. What is a Dynamic Group?

**Answer:**

A **Dynamic Group** is a logical collection of OCI resources, such as Compute Instances, whose membership is determined dynamically using 
**matching rules**.

Unlike a normal Group, we don't manually add users to a Dynamic Group.

OCI evaluates the matching rule and resources that satisfy the rule are treated as members.

**Example:**

```
Compute Instance
       ↓
Matching Rule
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
OCI Service Access
```

________________________________________

### Q5. What is the main difference between a Group and a Dynamic Group?

**Answer:**

A **normal Group** is primarily used to group **human users**, while a **Dynamic Group** is used to group **OCI resources** based on matching 
rules.

```
Group
  ↓
Users
```

```
Dynamic Group
  ↓
OCI Resources
```

**Interview Point:**

**Group = Users**

**Dynamic Group = OCI Resources**

________________________________________

### Q6. Can we add a user to a Dynamic Group?

**Answer:**



No.

A Dynamic Group is designed for **OCI resources**, not human users.

Its membership is determined automatically based on matching rules.

________________________________________

### Q7. Why do we use Dynamic Groups?

**Answer:**

We use Dynamic Groups when an OCI resource, such as a Compute Instance, needs to access another OCI service securely.

For example, if a Compute Instance needs to read objects from Object Storage, I can place the instance in a Dynamic Group and create an IAM Policy 
granting the required Object Storage permissions.

The application can then use **Instance Principal** instead of storing a user's API key or password on the instance.

________________________________________

### Q8. What is Instance Principal?

**Answer:**

**Instance Principal** is an OCI authentication mechanism that allows a Compute Instance to authenticate to OCI services using the instance's own 
resource identity.

This means I don't need to store a user's OCI API key, password, or configuration credentials on the Compute Instance for supported use cases.

**Example:**

```
Compute Instance
       ↓
Instance Principal
       ↓
Dynamic Group
       ↓
IAM Policy
       ↓
Object Storage
```

**Interview Point:**

**Instance Principal = Resource-based authentication for a Compute Instance**

________________________________________

### Q9. How does a Compute Instance get permission to access Object Storage?

**Answer:**

I would use a **Dynamic Group + IAM Policy + Instance Principal** approach.

My approach would be:

1.	Identify the Compute Instance.

2.	Create a Dynamic Group with an appropriate matching rule.

3.	Create an IAM Policy for that Dynamic Group.

4.	Grant only the required Object Storage permission.

5.	Configure the application to use Instance Principal.

6.	Test the required Object Storage operation.

For example, if the application only needs to read objects, I would grant only the required read access rather than unnecessary write or delete 
permissions.

________________________________________

### Q10. How is membership determined in a Dynamic Group?

**Answer:**

Membership is determined using **matching rules**.

OCI evaluates the rule against resources. Resources that satisfy the matching criteria become members of the Dynamic Group.

For example, a rule can identify instances based on:

•	Instance OCID

•	Compartment

•	Resource type

•	Tags

**Conceptually:**

```
Matching Rule
      ↓
Matching Resource
      ↓
Dynamic Group Membership
```
________________________________________

### Q11. Does creating a Dynamic Group automatically give permissions?

**Answer:**

No.

Creating a Dynamic Group only defines which resources are members of that group.

It does **not automatically grant access** to OCI services.

I still need to create an appropriate **IAM Policy** that grants the required permissions to the Dynamic Group.

**Important:**

```
Dynamic Group
      ≠
Permissions
```

The permission comes from the **IAM Policy**.

________________________________________

### Q12. Can a user belong to multiple normal Groups?

**Answer:**

Yes.

A user can belong to multiple groups depending on their responsibilities and access requirements.

For example, a user may belong to:

OCI-Network-Admins

OCI-Monitoring-Admins

OCI-Compute-Admins

The user's effective access is based on the applicable policies associated with those groups.

________________________________________

### Q13. Why is group-based access preferred?

**Answer:**

Group-based access provides **centralized, scalable, and easier-to-manage access control**.

Instead of managing permissions individually for every user, I can manage access through groups.

For example:

```
User
 ↓
Group
 ↓
IAM Policy
 ↓
OCI Resource
```

If a user changes roles, I can update their group membership instead of modifying multiple individual permissions.

________________________________________

### Q14. What is the difference between User, Group and Dynamic Group?

**Answer:**

A **User** represents an individual identity.

A **Group** is a collection of users who require similar access.

A **Dynamic Group** is a collection of OCI resources identified dynamically using matching rules.

**Interview Summary:**

User          = Human Identity

Group         = Collection of Users

Dynamic Group = Collection of OCI Resources

________________________________________

### Q15. What is the difference between Dynamic Group and Instance Principal?
**Answer:**

A **Dynamic Group** determines which OCI resources are treated as members based on matching rules.

**Instance Principal** is the authentication mechanism that allows a Compute Instance to authenticate to OCI services using its resource identity.

So they solve different problems.

```
Dynamic Group
     ↓
Defines Resource Membership
```

```
Instance Principal
     ↓
Provides Resource Authentication
```

In a typical Compute-to-OCI-service setup, they work together with an IAM Policy.

________________________________________

### Q16. Why should we not store OCI user credentials on a Compute Instance?

**Answer:**

Storing user API keys, passwords, or other credentials on a Compute Instance creates unnecessary security and credential-management risk.

If the instance or credentials are compromised, those credentials could potentially be misused.

For supported OCI resource-to-service access, I would prefer **Instance Principal** with a **Dynamic Group and IAM Policy**.

This allows the application to authenticate using the instance's resource identity instead of a user's credentials.

________________________________________

### Q17. What happens if a Compute Instance no longer matches the Dynamic Group matching rule?

**Answer:**

If the Compute Instance no longer satisfies the Dynamic Group's matching rule, it will no longer be treated as a member of that Dynamic Group.

Therefore, the permissions granted through policies for that Dynamic Group would no longer apply to the instance through that membership.

In a production access issue, I would verify the matching rule first if the instance unexpectedly loses access.

________________________________________

### Q18. Can a Compute Instance belong to multiple Dynamic Groups?

**Answer:**

Yes.

A Compute Instance can satisfy the matching rules of multiple Dynamic Groups.

If it belongs to multiple Dynamic Groups, the applicable IAM policies associated with those Dynamic Groups can contribute to the permissions 
available to the instance.

Therefore, I would design matching rules and policies carefully and follow the **principle of least privilege**.

________________________________________

### Q19. What is the difference between Group-based access and Dynamic Group-based access?

**Answer:**

**Group-based access** is primarily used for human users.

**Dynamic Group-based access** is used for OCI resources such as Compute Instances and other supported resource identities.

```
Human User
    ↓
Group
    ↓
IAM Policy
    ↓
Access
```

```
OCI Resource
    ↓
Dynamic Group
    ↓
IAM Policy
    ↓
Access
```
________________________________________

### Q20. What is an IAM Policy?





**Answer:**

An **IAM Policy** defines what actions a user, group, dynamic group, or other supported principal can perform on OCI resources and where those 
permissions apply.

In simple terms:

**IAM Policy = Authorization**

For example:

```
Dynamic Group
      ↓
IAM Policy
      ↓
Read Object Storage Objects
```
________________________________________

### Q21. How would you implement Least Privilege for a Compute Instance?

**Answer:**

First, I would identify exactly what the application needs to access.

For example, if the application only needs to read objects from Object Storage, I would grant only the required read permission.

I would avoid unnecessary permissions such as:

•	Write

•	Delete

•	Manage

•	Administrative access

My approach would be:

1. Identify requirement

2. Identify resource

3. Create/use Dynamic Group

4. Configure precise matching rule

5. Create IAM Policy

6. Grant minimum required permission

7. Test access

8. Verify unnecessary access is not available

**Production Principle:**

**Give only the permissions required for the business operation.**

________________________________________

### Q22. What is the purpose of a Dynamic Group Matching Rule?

**Answer:**

A **matching rule** determines which OCI resources become members of the Dynamic Group.

For example, I can create a rule that identifies:

•	A specific Compute Instance

•	Instances in a specific compartment

•	Instances with a specific tag

Conceptually:

```
Matching Rule
      ↓
Identify Matching Resources
      ↓
Dynamic Group Membership
      ↓
IAM Policy
      ↓
Access
```

Resources are not manually added like users are added to a normal Group.

________________________________________

### Q23. What are common Dynamic Group matching criteria?

**Answer:**

Depending on the supported resource type and rule syntax, matching can be based on criteria such as:

•	**Instance OCID**

•	**Compartment OCID**

•	**Resource OCID**

•	**Resource type**

•	**Tags**

For example, a common Compute Instance rule can identify instances in a specific compartment.

________________________________________

### Q24. What is the difference between ALL and ANY in Dynamic Group matching rules?

**Answer:**

When multiple conditions are used:

**ALL** means the resource must satisfy **all specified conditions**.

**ANY** means the resource can satisfy **any of the specified conditions**.

Conceptually:

```
ALL

Condition 1 AND Condition 2 AND Condition 3
```

```
ANY
Condition 1 OR Condition 2 OR Condition 3
```

In production, I would use the narrowest rule that correctly identifies the required resources.

________________________________________
### Q25. A Dynamic Group and IAM Policy are correctly created, but the application still cannot access Object Storage. What would you check?

**Answer:**



I would troubleshoot it systematically.

**Step 1 – Check the Compute Instance**

Verify that I am troubleshooting the correct Compute Instance.

**Step 2 – Check Dynamic Group Matching**

Verify that the instance still satisfies the Dynamic Group matching rule.

**Step 3 – Check Dynamic Group**

Verify that the intended Dynamic Group is being used.

**Step 4 – Check IAM Policy**

Verify:

•	Dynamic Group reference

•	Policy statement

•	Required permission

•	Policy scope

•	Target compartment

**Step 5 – Check Object Storage Target**

Verify:

•	Tenancy

•	Compartment

•	Bucket

•	Object

**Step 6 – Check Authentication**

Verify that the application is actually using the expected **Instance Principal/resource identity** mechanism.

**Step 7 – Check Operation**

Verify the exact operation being requested.

For example:

Read Object

Write Object

Delete Object

List Objects

The required authorization can differ depending on the operation.

**Step 8 – Check Logs**

Review relevant OCI and application logs for authorization or authentication errors.

________________________________________

### Q26. A Compute Instance was working previously but suddenly receives Access Denied. How would you troubleshoot it?

**Answer:**

I would compare the current configuration with the previously working configuration.

My troubleshooting flow would be:

```
Compute Instance
      ↓
Dynamic Group Matching Rule
      ↓
Dynamic Group Membership
      ↓
IAM Policy
      ↓
Policy Scope
      ↓
Required Permission
      ↓
Bucket/Object
      ↓
Authentication
      ↓
Application Request
```

I would particularly check whether:

•	The instance was replaced.

•	The instance moved to another compartment.

•	Tags changed.

•	The matching rule changed.

•	The IAM policy changed.

•	Required permissions were removed.

•	The application changed its authentication method.

•	The application is now requesting a different operation.

________________________________________

### Q27. What could be the RCA for a Dynamic Group access issue?

**Answer:**

Possible root causes could include:

•	Incorrect Dynamic Group matching rule

•	Compute Instance no longer matching the rule

•	Incorrect IAM Policy

•	Missing permission

•	Incorrect policy scope

•	Wrong compartment

•	Wrong Object Storage bucket or object

•	Incorrect authentication method

•	Application requesting an operation that is not permitted

I would confirm the actual root cause from configuration and logs before documenting the RCA.

________________________________________

### Scenario 1 – Multiple Network Administrators

**Question:**

You have 10 Network Administrators who need the same OCI permissions. What would you do?

**Answer:**

I would create a **Network-Admins Group**, add the required users to that group, and create the appropriate IAM Policy for the group.

This avoids managing the same permissions individually for each user.

```
10 Users
   ↓
Network-Admins Group
   ↓
IAM Policy
   ↓
Network Resources
```
________________________________________

### Scenario 2 – Compute Instance Needs Object Storage Access

**Question:**

A production application running on a Compute Instance needs to read files from Object Storage. Security does not allow OCI user credentials to be 
stored on the server. What would you do?

**Answer:**

I would use **Dynamic Group + Instance Principal + IAM Policy**.

My approach would be:

1.	Identify the production Compute Instance.

2.	Create a Dynamic Group with an appropriate matching rule.

3.	Create an IAM Policy for the Dynamic Group.

4.	Grant only the required Object Storage read permission.

5.	Configure the application to use Instance Principal.

6.	Test access to the required objects.

7.	Verify that unnecessary permissions are not available.

**Interview Conclusion:**

I would avoid storing user API keys on the server and use the Compute Instance's resource identity with least-privilege IAM permissions.

________________________________________

### Scenario 3 – Two Compute Instances Need the Same Access

**Question:**

Two Compute Instances need the same Object Storage access. How would you implement it?

**Answer:**

I would create a Dynamic Group whose matching rule identifies both required Compute Instances.

Then I would create one IAM Policy for that Dynamic Group.

```
App-Server-01 ─┐
               ├── Dynamic Group
App-Server-02 ─┘
                     ↓
                 IAM Policy
                     ↓
               Object Storage
```

This avoids creating separate policies for each instance.
________________________________________

### Scenario 4 – Only One Instance Should Have Access

**Question:**

What if only one Compute Instance should have access?

**Answer:**

I would configure the Dynamic Group matching rule so that only the required Compute Instance satisfies the rule.

Then I would grant the minimum required permission to that Dynamic Group.

This provides more targeted access and follows the principle of least privilege.

________________________________________

### Scenario 5 – Application Needs Read and Write

**Question:**

What if the application needs both read and write access?

**Answer:**

I would first confirm that both operations are genuinely required.

If they are required, I would grant the required read and write permissions to the Dynamic Group.

I would still avoid unnecessary permissions such as delete or administrative access unless the business requirement specifically requires them.

________________________________________

### Scenario 6 – Instance No Longer Matches the Rule

**Question:**

A Compute Instance was accessing Object Storage successfully, but after a configuration change it lost access. What would you check?

**Answer:**

First, I would verify whether the instance still satisfies the Dynamic Group matching rule.

I would check:

•	Instance OCID

•	Compartment

•	Tags

•	Matching rule

•	Dynamic Group

•	IAM Policy

•	Policy scope

•	Object Storage target

If the instance no longer matches the Dynamic Group, the permissions granted through that Dynamic Group would no longer apply to it.

________________________________________

### Scenario 7 – Production Application Gets Authorization Error

**Question:**

A production application is getting an authorization error while accessing Object Storage. How would you troubleshoot it?

**Answer:**

I would follow a structured approach.

```
Application
    ↓
Authentication
    ↓
Instance Principal
    ↓
Dynamic Group Membership
    ↓
IAM Policy
    ↓
Permission
    ↓
Compartment
    ↓
Bucket
    ↓
Object
    ↓
Requested Operation
```

I would identify exactly where the authorization chain is failing.

I would also review application and OCI logs to confirm the actual error.
________________________________________

### Q28. Why did you choose Dynamic Group instead of a normal Group?

**Answer:**

Because the identity requiring access is a **Compute Instance**, which is an OCI resource rather than a human user.

A normal Group is primarily used for users, while a Dynamic Group is used for OCI resources based on matching rules.

________________________________________

### Q29. Why didn't you create a user and configure an API key on the Compute Instance?

**Answer:**

That would introduce unnecessary user credential management and security risk.

Since the Compute Instance can use its resource identity, I would prefer **Instance Principal with a Dynamic Group and IAM Policy** for supported 
use cases.

________________________________________

### Q30. Does Instance Principal itself provide permissions?

**Answer:**
No.

Instance Principal provides the **authentication mechanism** for the Compute Instance.

The actual authorization comes from the applicable **IAM Policy**, typically through the Dynamic Group.

```
Instance Principal
       ↓
Authentication
```

```
IAM Policy
       ↓
Authorization
```
________________________________________

### Q31. Does Dynamic Group itself provide permissions?



**Answer:**



No.

Dynamic Group only determines which resources are members of the group.

The permissions are granted through **IAM Policies** associated with that Dynamic Group.

________________________________________

### Q32. What happens if the IAM Policy is deleted?

**Answer:**

The Dynamic Group may still exist and the Compute Instance may still satisfy the matching rule, but the permissions previously granted through 
that policy would no longer be available through that policy.

I would therefore check the IAM Policy when troubleshooting access issues.

________________________________________

### Q33. What happens if the matching rule is changed?

**Answer:**

The membership of the Dynamic Group can change.

If a Compute Instance no longer satisfies the updated matching rule, it will no longer receive permissions through that Dynamic Group.

________________________________________

### Q34. Can Dynamic Group membership change automatically?

**Answer:**
Yes.

Because membership is determined by matching rules, resources can become members or stop being members when they start or stop satisfying the 
rule.

This is one of the main differences from a normal Group, where users are explicitly added or removed.

________________________________________

### Q35. What is the security benefit of Dynamic Groups and Instance Principal?

**Answer:**

The main security benefit is that applications running on OCI resources can access supported OCI services **without storing user credentials on 
the resource**.

It also allows us to control access through IAM Policies and follow the **principle of least privilege**.

________________________________________

### Q36. How would you explain this architecture to a Security Team?

**Answer:**


I would explain it as follows:

“We are not storing a user's API key or password on the production server. Instead, the Compute Instance is identified through a Dynamic Group 
based on a controlled matching rule. The application authenticates using Instance Principal, and the IAM Policy grants only the required 
permissions to the Dynamic Group. This provides resource-based access while following least privilege.”

________________________________________

### Q37. How would you validate that least privilege is actually working?

**Answer:**

I would test both the **required access** and the **unnecessary access**.

For example, if the application requires only Object Storage read access:

Read Object       → Allowed

Write Object      → Denied

Delete Object     → Denied

Administrative    → Denied

The exact tests would depend on the application's requirement and the permissions granted by the policy.

________________________________________

### Q38. What would you check before making an IAM change in production?

**Answer:**

Before a production IAM change, I would:

1.	Understand the business requirement.

2.	Identify the affected users/resources.

3.	Review the existing policy.

4.	Identify the required permission.

5.	Apply the principle of least privilege.

6.	Follow the organization's change-management process.

7.	Implement the change during the approved window if required.

8.	Validate the required access.

9.	Verify that unrelated access has not been unintentionally granted.

10.	Document the change.

________________________________________

### Important Interview Concepts

**User**

A human identity that can access OCI resources according to applicable permissions.

**Group**

A collection of users who require similar access.

**Dynamic Group**

A logical collection of OCI resources whose membership is determined by matching rules.

**Matching Rule**

A rule that determines which OCI resources become members of a Dynamic Group.

**IAM Policy**

Defines what actions a principal is authorized to perform on OCI resources and where those permissions apply.

**Instance Principal**

Allows a Compute Instance to authenticate to supported OCI services using its resource identity instead of a user's credentials.

**Least Privilege**

Grant only the permissions required to perform the required business operation.

________________________________________

###  Most Important Difference

Remember this clearly for the interview:

```
USER
  ↓
GROUP
  ↓
IAM POLICY
  ↓
ACCESS
```

For a Compute Instance:

```
COMPUTE INSTANCE
       ↓
DYNAMIC GROUP
       ↓
IAM POLICY
       ↓
INSTANCE PRINCIPAL
       ↓
OCI SERVICE ACCESS
```

But remember:

**Dynamic Group = Membership**

**Instance Principal = Authentication**

**IAM Policy = Authorization**

________________________________________

###  Quick Revision

**User →** Human Identity

**Group →** Collection of Users

**Dynamic Group →** Collection of OCI Resources

**Matching Rule →** Determines Dynamic Group Membership

**IAM Policy →** Defines Authorization

**Instance Principal →** Resource-based Authentication

**Least Privilege →** Only Required Permissions

________________________________________

### Most Important Interview Points

Group = Users

Dynamic Group = OCI Resources

Matching Rule = Determines Membership

IAM Policy = Permissions / Authorization

Instance Principal = Resource Authentication

Dynamic Group does NOT automatically provide permissions

Instance Principal does NOT automatically provide authorization

IAM Policy is required to grant the required access

________________________________________

### Final Real-Time Flow

**Human User Access**

```
User
 ↓
Group
 ↓
IAM Policy
 ↓
OCI Resource
```

**Compute Instance Access**

```
Compute Instance
 ↓
Matching Rule
 ↓
Dynamic Group
 ↓
IAM Policy
 ↓
Instance Principal
 ↓
OCI Service
```

**Production Troubleshooting Flow**

```
Application
    ↓
Authentication
    ↓
Instance Principal
    ↓
Dynamic Group Matching
    ↓
Dynamic Group Membership
    ↓
IAM Policy
    ↓
Policy Scope
    ↓
Required Permission
    ↓
Compartment
    ↓
OCI Resource
    ↓
Requested Operation
    ↓
Logs

```
**One-Line Interview Answer**

“For human access, I normally use User → Group → IAM Policy → Resource. For resource-to-resource access, such as a Compute Instance accessing Object Storage, I use Dynamic Group → IAM Policy with Instance Principal authentication, while following the principle of least privilege.”


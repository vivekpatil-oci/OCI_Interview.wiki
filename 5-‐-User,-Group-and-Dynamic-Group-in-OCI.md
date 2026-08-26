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

A User represents an identity that can interact with OCI resources and services according to the applicable permissions.

### Q2. What is a Group?

A Group is a collection of users who require similar access.

### Q3. Why do we use Groups?

Groups provide centralized and scalable access management for users with similar responsibilities.

### Q4. What is a Dynamic Group?

A Dynamic Group is a logical collection of OCI resources identified dynamically using matching rules.

### Q5. What is the main difference between Group and Dynamic Group?

A normal Group contains users, while a Dynamic Group contains OCI resources identified through matching rules.

### Q6. Can we add a user to a Dynamic Group?

No. Dynamic Groups are designed to contain OCI resources, not human users.

### Q7. Why do we use Dynamic Groups?

Dynamic Groups are used when OCI resources need to access other OCI services securely, commonly through resource principals, without storing user 
credentials on the resource.

### Q8. What is Instance Principal?

Instance Principal allows a Compute Instance to authenticate to OCI services using its resource identity instead of storing a user's OCI 
credentials on the instance.

### Q9. How does a Compute Instance get permission to access Object Storage?

We can place the Compute Instance in a Dynamic Group, create an appropriate IAM Policy for that Dynamic Group, and then the instance can access 
Object Storage according to the policy.

### Q10. How is membership determined in a Dynamic Group?

Membership is determined using matching rules. Resources that satisfy the rule are treated as members of the Dynamic Group.

### Q11. Does creating a Dynamic Group automatically give permissions?

No. The Dynamic Group needs an appropriate IAM Policy to receive permissions on OCI resources.

### Q12. Can a user belong to multiple normal Groups?

Yes. A user can belong to multiple groups based on their different access requirements.

### Q13. Why is group-based access preferred?

It provides centralized, scalable and easier-to-manage access control.

### Q14. What is the difference between a User, Group and Dynamic Group?

**Answer:**

A User represents a human identity that can interact with OCI.

A Group is a collection of users who require similar access.

A Dynamic Group is a logical collection of OCI resources identified using matching rules.

Interview Summary:

**User =** Human Identity

**Group =** Collection of Users

**Dynamic Group =** Collection of OCI Resources

### Q15. Why should we not store OCI user credentials on a Compute Instance?

**Answer:**

Storing user API keys, passwords, or other credentials directly on a Compute Instance creates a security risk.

If the instance or credentials are compromised, those credentials could potentially be misused.

Instead, for supported OCI resource-to-service access, I would use a Dynamic Group with Instance Principal.

This allows the instance to authenticate using its resource identity instead of storing a user's credentials on the instance.




### Q16. Does creating a Dynamic Group automatically give permissions to the resources?

**Answer:**

No.

Creating a Dynamic Group only establishes a logical collection of OCI resources based on matching rules.

The required access is provided through an appropriate IAM Policy.


### Q17. What happens if a Compute Instance no longer matches the Dynamic Group matching rule?

**Answer:**

If the Compute Instance no longer satisfies the Dynamic Group's matching rule, it will no longer be treated as a member of that Dynamic Group.

Therefore, permissions granted through IAM Policies to that Dynamic Group would no longer apply to that instance through that membership.


### Q18. Can a Compute Instance belong to multiple Dynamic Groups?

**Answer:**

A Compute Instance can satisfy the matching rules of multiple Dynamic Groups.

In such a case, the IAM Policies associated with those Dynamic Groups can contribute to the permissions available to the instance.

Therefore, matching rules and policies should be designed carefully to follow the principle of least privilege.

### Q19. What is the difference between Group-based access and Dynamic Group-based access?

**Answer:**

Group-based access is mainly used for human identities, while Dynamic Group-based access is mainly used for OCI resource identities.


### Q20. How would you implement Least Privilege for a Compute Instance?

**Answer:**

First, I would identify exactly what the Compute Instance needs to access.

For example, if the application only needs to read objects from Object Storage, I would provide only the required read permissions.

I would avoid granting unnecessary permissions such as write, delete, or administrative access.

The approach would be:

1.	Identify the required OCI service.

2.	Create or use an appropriate Dynamic Group.

3.	Configure a precise matching rule.

4.	Create an IAM Policy with only the required permissions.

5.	Test the access.

6.	Verify that unnecessary access is not available.



### Q21. What is the purpose of a Dynamic Group Matching Rule?

**Answer:**

A matching rule determines which OCI resources become members of the Dynamic Group.

Conceptually:

```
Matching Rule

      ↓
Identify Matching Resources
      ↓
Dynamic Group Membership
      ↓
IAM Policy
```

The resources are not manually added like users are added to a normal Group.

### Q22. If the Dynamic Group and IAM Policy are correctly created, but the application still cannot access Object Storage, what would you check?

**Answer:**

I would troubleshoot it step by step:

1.	Verify that the Compute Instance matches the Dynamic Group rule.

2.	Verify that the Dynamic Group is referenced correctly in the IAM Policy.

3.	Verify the policy scope and target compartment.

4.	Verify that the required Object Storage permission is included.

5.	Verify the Object Storage bucket and compartment.

6.	Verify that the application is using the appropriate instance/resource principal authentication method.

7.	Check whether the application is requesting the correct Object Storage operation.

8.	Review relevant OCI/application logs for authorization errors.

I would then test the access again after correcting the identified issue.


## 21. Scenario-Based Questions

### Scenario 1

**You have 10 network administrators who need the same OCI permissions. What would you do?**

I would create a Network-Admins Group, add the required users to it, and create an appropriate IAM Policy for that group.

### Scenario 2

**A Compute Instance needs to read objects from Object Storage. You don't want to store OCI user credentials on the instance. What would you use?**

I would use a Dynamic Group with Instance Principal and create an IAM Policy that allows the Dynamic Group to read the required Object Storage resources.


### Scenario 3

**What happens if a Compute Instance no longer matches the Dynamic Group's matching rule?**

The instance will no longer satisfy the Dynamic Group membership criteria, so the permissions granted to that Dynamic Group would no longer apply 
to that instance through that membership.


### Scenario: Compute Instance Needs Object Storage Access

Interviewer:

You are supporting a production application running on an OCI Compute Instance.

The application needs to read files from an Object Storage bucket.

The Security team has a requirement that:

No OCI user API key, password, or other user credentials should be stored on the Compute Instance.

As an OCI Administrator, how would you provide the required access?

**Answer:**

I would use a Dynamic Group with Instance Principal instead of storing a user's OCI credentials on the Compute Instance.

My approach would be:

**Step 1 – Identify the Compute Instance**

I would identify the production Compute Instance that requires access.

**Step 2 – Create a Dynamic Group**

I would create a Dynamic Group for the required Compute Instance or instances.

The Dynamic Group would use an appropriate matching rule to identify the trusted Compute Instance.

**Step 3 – Configure IAM Policy**

I would create an IAM Policy that grants the Dynamic Group only the required Object Storage permissions.

Since the application only needs to read objects, I would provide the required read access rather than unnecessary write or administrative 
permissions.

**Step 4 – Configure the Application**

The application would use the supported Instance Principal / resource identity mechanism to authenticate to OCI rather than using a user's API key 
or password.

**Step 5 – Validate**

I would verify:

•	Compute Instance matches the Dynamic Group rule.

•	Dynamic Group is referenced correctly in the IAM Policy.

•	Policy has the required permissions.


•	Policy scope is correct.

•	Target Object Storage bucket is correct.

•	Application can successfully read the required objects.

**Interview Conclusion**

I would use Dynamic Group + Instance Principal + IAM Policy because it provides resource-based authentication and avoids storing user credentials 
on the Compute Instance while allowing us to follow the principle of least privilege.



### Scenario: Compute Instance Gets Access Denied

Interviewer:

A production Compute Instance was configured to access Object Storage using a Dynamic Group and Instance Principal.

The configuration was working previously, but now the application is receiving an authorization/access denied error.

How would you troubleshoot it?

**Answer:**

I would troubleshoot it systematically.

**Step 1 – Check Dynamic Group Membership**

First, I would verify whether the Compute Instance still satisfies the Dynamic Group's matching rule.

If the instance no longer matches the rule, it may no longer receive the permissions associated with that Dynamic Group.

**Step 2 – Check the Matching Rule**

I would verify that the matching rule is still based on the correct resource attributes.

For example, I would check whether the instance was changed, replaced, moved, or otherwise no longer satisfies the rule.

**Step 3 – Check IAM Policy**

I would verify:

•	Dynamic Group name/reference

•	Policy statement

•	Target compartment

•	Required Object Storage permissions

•	Policy scope

**Step 4 – Check Object Storage Target**

I would verify that the application is accessing the correct:

•	Tenancy

•	Compartment

•	Bucket

•	Object

**Step 5 – Check Authentication Method**

I would verify that the application is actually using the expected Instance Principal / resource identity mechanism and is not trying to use an 
invalid or expired user credential.

**Step 6 – Check Application Request**

I would verify the exact operation being requested.

**For example:**

Read Object

**may require different permission than:**

Write Object

Delete Object

List Objects

Therefore, I would compare the required operation with the permissions granted by the IAM Policy.

**Step 7 – Test Again**

After identifying and correcting the issue, I would test the application again and verify that Object Storage access is restored.

**Possible RCA**

**A likely root cause could be:**

•	Incorrect Dynamic Group matching rule

•	Compute Instance no longer matching the rule

•	Incorrect IAM Policy

•	Missing permission

•	Wrong policy scope

•	Incorrect Object Storage target

•	Application using an incorrect authentication method


**Q1. Why did you choose Dynamic Group instead of a normal Group?**

**Answer:**

Because the identity requiring access is a Compute Instance, which is an OCI resource rather than a human user.

A normal Group is used for human users, while a Dynamic Group is used for OCI resources.



**Q2. Why didn't you create a user and configure an API key on the Compute Instance?**

**Answer:**

That would introduce user credential management and security risk.

Since the Compute Instance can use its resource identity, I would prefer Instance Principal with a Dynamic Group and IAM Policy.



**Q3. What if the application needs both read and write access?**

**Answer:**

I would first confirm the business requirement.

If write access is genuinely required, I would grant the required write permission to the Dynamic Group.

I would still avoid granting unnecessary delete or administrative permissions.



**Q4. What if two Compute Instances need the same Object Storage access?**

**Answer:**

I can create a Dynamic Group whose matching rule identifies both required Compute Instances.

Then I can apply one IAM Policy to that Dynamic Group.

```
App-Server-01 ─┐
               ├── Dynamic Group
App-Server-02 ─┘
                    ↓
                IAM Policy
                    ↓
              Object Storage
```


This avoids managing the permissions separately for each instance.


**Q5. What if only one Compute Instance should have access?**

**Answer:**

I would configure the Dynamic Group matching rule so that only the required Compute Instance satisfies the rule.

Then I would grant the required permissions to that Dynamic Group.

This provides more targeted access and follows least privilege.



**Q6. What is the main security benefit of this architecture?**

**Answer:**

The main benefit is that we can provide resource-based access without storing user credentials on the Compute Instance.

It also allows us to control the resource's permissions using IAM Policies and follow least privilege.


## 22. Quick Revision

**User →** Human/identity

**Group →** Collection of Users

**Dynamic Group →** Collection of OCI Resources

**Matching Rule →** Determines Dynamic Group membership

**IAM Policy →** Defines permissions

**Instance Principal →** Allows Compute Instance to authenticate using its resource identity

**Least Privilege →** Give only required permissions

**Most Important:**

**Group = Users**

**Dynamic Group = OCI Resources**

**IAM Policy = Permissions**

**Instance Principal = Resource-based authentication**

**User → Group → Policy → Access**

**Compute Instance → Dynamic Group → Policy → Access**




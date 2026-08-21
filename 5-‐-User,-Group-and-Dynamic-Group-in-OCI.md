# Lab 2 — User, Group and Dynamic Group in OCI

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




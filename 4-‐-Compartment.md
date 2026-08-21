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



## 8. Interview Scenario

**How would you structure compartments for a production environment?**

**Answer:**

I would first understand the organization's resource and access requirements. Based on that, I could create a top-level compartment such as 
**Production** and then create child compartments for different areas, such as **Application** and **Database**. I would then use appropriate 
**IAM policies** to control access to resources within those compartments.


## 9. Quick Revision

**Compartment →** Logical container for OCI resources.

**Parent Compartment →** Determines the hierarchy.

**Child Compartment →** Compartment created under another compartment.

**Compartment Hierarchy →** Helps organize resources logically.

**IAM Policy →** Controls access to resources.

**Remember:**

Compartment organizes resources; IAM policies control access.





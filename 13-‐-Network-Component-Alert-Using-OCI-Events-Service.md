# Lab – Network Component Alert Using OCI Events Service

## 1. What is OCI Events Service?

OCI **Events Service** is used to detect specific actions or changes that occur in OCI resources and trigger a configured action.

An **Event** is generated when a specific action or change occurs in an OCI resource.

Events are **stateless**, meaning they are generated for a particular action rather than continuously monitoring a resource.


## 2. What is an Event?

An **Event** represents a specific action or change that occurred in an OCI resource.

**Examples:**

•	Security List updated

•	Route Table updated

•	Network Security Group updated

•	Instance started or stopped

•	Resource created or deleted

•	IAM configuration changed

The important point is that an Event focuses on an **action or change** rather than continuously measuring a metric.


## 3. Event vs Monitoring Alarm

This is an important interview concept.

**Event**

An Event is generated when a specific **action or change** occurs.

**Example:**

```
Security List → Update
Monitoring Alarm
```

A Monitoring Alarm evaluates a **metric or condition** over time.

**Example:**

```
CPU Utilization > 80%
Easy way to remember
Event → Action / Change
Alarm → Metric / Condition
```


## 4. What is an Event Rule?

An **Event Rule** defines which events OCI should detect and what action should be performed when a matching event occurs.

In this lab, the Event Rule is configured to detect changes to OCI networking components.

The rule then triggers the **Notifications** action.


## 5. Why Use Events for Network Changes?

Network configuration changes can have a direct impact on application connectivity and security.

**For example:**

•	A Security List rule is changed.

•	A Route Table is modified.

•	An NSG configuration is changed.

Using Events, we can generate a notification when these changes occur.

This helps the team become aware of important network configuration changes.


## 6. Event Working Flow

```     
         OCI Network Component
                       │
                       │ Configuration Change
                       ▼
                ┌───────────────
                │  Events       │
                │   Service     │
                └───────┬───────┘
                        │
                        │ Matching Event
                        ▼
                ┌───────────────┐
                │  Event Rule   │
                │ Network_Config│
                │ Change_Alert  │
                └───────┬───────┘
                        │
                        │ Action
                        ▼
                ┌───────────────┐
                │ Notifications │
                │     Topic     │
                └───────┬───────┘
                        │
                        ▼
                ┌───────────────┐
                │ Subscription  │
                │     Email     │
                └───────┬───────┘
                        │
                        ▼
                       Alert
```

**Short Flow**

```
Network Change → Event → Event Rule → Notification Topic → Subscription → Email
```

## 7. – Create Network Configuration Alert

### Step 1: Open Events Rules

1.	Log in to the OCI Console.

2.	Open the **Navigation Menu.**

3.	Select **Observability & Management.**

4.	Under **Events Service**, select **Rules.**



### Step 2: Create Rule

1.	Click **Create Rule.**

2.	Enter the Display Name:

```
Network_Config_Change_Alert
```

3.	Enter the description:

```
Alerts when security rules or routing changes.
```

### Step 3: Configure Rule Conditions

Under **Rule Conditions:**

1.	Select **Condition: Event Type.**

2.	Select **Service Name: Networking.**

3.	Select the following event types:

```
•	Security List - Update Begin
•	Route Table - Update Begin
•	Network Security Group - Update Begin
```

These are the event types configured in the source lab.

# 8. Configure Action – Notification

Under **Actions:**

1.	Select **Action Type: Notifications.**

2.	Select the **Compartment** where the Topic exists.

3.	Select the required **Topic.**

4.	Click **Create Rule.**



# 9. What Happens After the Rule is Created?

Suppose a Security List is updated.

**The following flow takes place:**

```
Security List Update
↓
Security List - Update Begin Event
↓
Event Rule Matches the Event
↓
Notifications Action
↓
Notification Topic
↓
Email Subscription
↓
Email Notification
```

The same flow applies to Route Table and Network Security Group updates configured in this rule.


## 10. Practical Validation

**After creating the Event Rule:**

1.	Open the Event Rule.

2.	Verify that the rule is enabled.

3.	Verify the **Networking** service.

4.	Verify the configured event types.

5.	Verify the **Notifications** action.

6.	Verify the selected Topic.

7.	Verify that the Topic has an active subscription.

Then perform a test network configuration change and verify whether the notification is received.



## 12. Troubleshooting

### Scenario 1: Network Change Occurred but No Notification was Received

If a network configuration change occurs but no notification is received, I would first verify that the **Event Rule is enabled** and that the 
correct **Networking service and event type** are configured.

For example, if a Security List was updated, I would verify that **Security List - Update Begin** is included in the rule.

I would then verify the **Notification Topic, Subscription, and email endpoint.**



### Scenario 2: Security List Change is Not Triggering the Rule

If a Security List change is not generating the expected notification, I would verify that the Event Rule contains:

**Security List - Update Begin**

under the **Networking** service.

I would also verify that the Event Rule is enabled and that the change is occurring on the expected resource.

### Scenario 3: Route Table Change is Not Generating Notification

If a Route Table change is not generating a notification, I would verify that:

**Route Table - Update Begin**

is selected in the Event Rule.

I would then verify the configured **Notification Topic and Subscription.**



### Scenario 4: NSG Change is Not Generating Notification

If a Network Security Group change is not generating a notification, I would verify that:

**Network Security Group - Update Begin**

is configured under the Networking event types.

I would then verify the Notification action and Topic.



### Scenario 5: Event Rule is Working but Email is Not Received

If the Event Rule is correctly matching the event but the email is not received, I would focus on the notification delivery path:

**Event Rule → Topic → Subscription → Email**

I would verify the **Topic, subscription status, email endpoint, and subscription confirmation.**



### 13. Real-Time Troubleshooting Scenario

**Scenario**

Someone modified a Security List in the production environment, but the Network team did not receive an alert.

**Answer**

"I would first verify whether the **Event Rule** is enabled and whether **Security List - Update Begin** is configured under the **Networking** 
service. Then I would verify the **Notification action, Topic, and Subscription**. If those configurations are correct, I would check the complete 
flow from **network change → event → Event Rule → Topic → Subscription → email** to identify where the notification was missed."

## 14. Event vs Alarm – Interview Comparison


**Event** | **Alarm**
-- | --
Detects an action or change | Evaluates a metric
Generated when a specific action occurs | Continuously evaluates the configured condition
Stateless | Metric-based evaluation
Example: Security List updated | Example: CPU > 80%
Useful for activity/change monitoring | Useful for performance monitoring


**Interview Answer**

**Events** are used when I want to react to a specific **action or change**, such as a Security List update. **Alarms** are used when I want to monitor a **metric or condition**, such as CPU utilization exceeding a threshold.


## 15. Interview Questions and Answers

### Q1. What is OCI Events Service?

OCI Events Service detects specific **actions or changes** occurring in OCI resources and can trigger configured actions.



### Q2. What is an Event?

An Event represents a specific action or change that occurred in an OCI resource.

### Q3. What is an Event Rule?

An Event Rule defines which events should be matched and what action should be performed when a matching event occurs.



### Q4. What is the difference between Event and Alarm?

An **Event** is generated for a specific **action or change**, while an **Alarm** evaluates a **metric against a configured condition.**

### Q5. How can you monitor Security List changes?

I can create an **Event Rule** for the **Networking** service and select **Security List - Update Begin** as the event type. I can then configure 
**Notifications** as the action.


### Q6. How can you monitor Route Table changes?

I can create an Event Rule for the **Networking** service and select **Route Table - Update Begin.**



### Q7. How can you monitor NSG changes?

I can create an Event Rule for the **Networking** service and select **Network Security Group - Update Begin.**



### Q8. What action are we using in this lab?

We are using **Notifications** as the action and sending the event to a configured **Notification Topic.**



### Q9. Does the Events Service itself send the email?

The Event Rule triggers the configured action. In this lab, the action is **Notifications**, which sends the event to the configured Topic and its 
subscriptions.



## 16. Follow-up / Cross Questions

### Q: Why would you use Events instead of a Monitoring Alarm for Security List changes?

Because a Security List update is an **action/change**, not a continuously measured metric. Events are designed to react to such changes.

### Q: What happens when a Security List is updated?

A corresponding **Security List - Update Begin** event can be generated. If it matches the Event Rule, the configured Notification action is triggered.


### Q: Can one Event Rule monitor multiple network components?

Yes. In this lab, one Event Rule monitors **Security List, Route Table, and Network Security Group** update events.

### Q: What happens if the Event Rule is correct but there is no email?

I would check the **Notification Topic, Subscription, email endpoint, and subscription confirmation.**

### Q: What is the purpose of the Topic in this configuration?

The Topic acts as the communication channel between the Event Rule's Notification action and the configured subscriptions.

## 17. Quick Revision

**Core Concept**

```
Event = Action / Change
Alarm = Metric / Condition
```

Network Alert Flow

```
Security List / Route Table / NSG Change
↓
Event
↓
Event Rule
↓
Notifications
↓
Topic
↓
Subscription
↓
Email
```

**Event Types in This Lab**

•	Security List - Update Begin

•	Route Table - Update Begin

•	Network Security Group - Update Begin

Rule Configuration

```
Display Name: Network_Config_Change_Alert
Service: Networking
Condition: Event Type
Action: Notifications
Destination: Notification Topic
```

## 18. 30-Second Interview Answer

"I use OCI **Events Service** to monitor important **actions and configuration changes** in the environment. For example, for network monitoring, I can create an **Event Rule** for the **Networking** service and select events such as **Security List, Route Table, and Network Security Group updates**. When a matching event occurs, the rule triggers the **Notifications** action, which sends the event to a **Topic** and then to the configured **Subscription**, such as email. For troubleshooting, I check the complete flow from **network change → event → Event Rule → Topic → Subscription → email."**


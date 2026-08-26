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



## 12. Interview Questions & Scenario 

### Q1. What is OCI Events Service?

**Answer:**

OCI Events Service detects specific actions or changes occurring in OCI resources and can trigger a configured action.

### Q2. What is an Event in OCI?

**Answer:**

An Event represents a specific action or change that occurred in an OCI resource, such as a Security List update, Route Table update, or NSG 
change.

### Q3. What is an Event Rule?

**Answer:**

An Event Rule defines which events OCI should detect and what action should be performed when a matching event occurs.


### Q4. What is the difference between an Event and a Monitoring Alarm?

**Answer:**

An **Event** is generated when a specific action or change occurs, while a **Monitoring** **Alarm** evaluates a metric or condition over time.


### Q5. What is a stateless Event?

**Answer:**

An Event is stateless because it represents a specific action or change that occurred rather than continuously monitoring the resource.

### Q6. What is the role of Notifications in OCI Events?

**Answer:**

Notifications can be configured as an action for a matching Event Rule. The notification is sent to a Topic and then delivered through its 
configured subscriptions.

### Q7. What is the basic flow of OCI Events with Notifications?

**Answer:**

In OCI Events, when a configured action or change occurs on an OCI resource, it generates an **Event**. The **Event** **Rule** identifies the 
matching event and triggers the configured **Notification** **action**. The notification is then sent to a **Topic**, which delivers the message 
to its configured **Subscription**, such as an email endpoint.



**The basic flow is:**

```
Network Change → Event → Event Rule → Notification Topic → Subscription → Email.
```

### Q8. How can you monitor Security List changes in OCI?

**Answer:**

I can create an Event Rule for the **Networking** service and configure **Security** **List** **-** **Update** **Begin** as the event type. I can 
then configure Notifications as the action.

### Q9. How can you monitor Route Table changes?

**Answer:**

I can create an Event Rule for the **Networking** service and select **Route** **Table** **-** **Update** **Begin** as the event type.

### Q10. How can you monitor NSG changes?

**Answer:**

I can create an Event Rule for the **Networking** service and select **Network** **Security** **Group** **-** **Update** **Begin** as the event 
type.

### Q11. Can one Event Rule monitor multiple network components?

**Answer:**

Yes. One Event Rule can be configured with multiple matching event types. In this setup, it can monitor Security List, Route Table, and NSG update 
events.

### Q12. Does the Events Service itself send the email?

**Answer:**

The Event Rule triggers the configured action. When Notifications is selected as the action, the event is sent to the configured Topic and its 
subscriptions, such as an email subscription.

### Q13. What is the purpose of the Topic in an Events configuration?

**Answer:**

The Topic acts as the communication channel between the Event Rule's Notification action and the configured subscriptions.

### Q14. Why would you use Events instead of a Monitoring Alarm for Security List changes?

**Answer:**

A Security List update is an **action** **or** **configuration** **change**, not a continuously measured metric. Events are designed to react to 
such actions or changes, whereas Alarms are used for metric-based conditions.

### Q15. What type of network changes can you monitor using the Event Rule in this setup?

**Answer:**

The Event Rule can monitor:

•	Security List updates

•	Route Table updates

•	Network Security Group updates

These are configured under the Networking service.



### Q16. Why would you use OCI Events for production network change monitoring?

**Answer:**

I would use Events to become aware of important network configuration changes such as Security List, Route Table, or NSG updates. This helps the 
support team identify configuration changes that could affect connectivity or security.

### Q17. What is the difference between monitoring a network change and monitoring network performance?

**Answer:**

A network configuration change, such as updating a Security List, is handled using **Events**. Network performance or a metric-based condition is 
handled using **Monitoring** **Alarms**.

For example:

**Event →** Security List updated

**Alarm →** Metric/condition exceeds threshold

### Q18. Why is Event Rule configuration important in a production environment?

**Answer:**

The Event Rule determines which events should be detected and what action should be triggered. An incorrect event type or service selection can result in important configuration changes not generating notifications.

### Q19. What would happen if the Event Rule is disabled?

**Answer:**

The rule would not process matching events while it is disabled, so the configured notification action would not be triggered through that rule.

### Q20. What would you verify when creating a network configuration alert?

**Answer:**

I would verify the **Networking** **service**, required event types, Event Rule status, Notifications action, selected Topic, and active 
Subscription.

### Q21. Can one Event Rule send notifications to multiple destinations?

**Answer:**

The Event Rule can trigger a Notification Topic, and the Topic can have multiple subscriptions. This allows the same event notification to be 
delivered to multiple configured destinations.



### Q22. A Security List was modified in production, but no notification was received. How would you troubleshoot?

**Answer:**

I would first verify that the Event Rule is enabled and that **Security** **List** **-** **Update** **Begin** is configured under the Networking 
service.

Then I would verify the Notifications action, Topic, Subscription, and email endpoint.

I would trace the complete flow:

Security List Change → Event → Event Rule → Topic → Subscription → Email.

### Q23. A Security List change is not triggering the Event Rule. What would you check?


**Answer:**

I would verify that **Security** **List** **-** **Update** **Begin** is configured under the Networking service. I would also verify that the 
Event Rule is enabled and that the change is occurring on the expected resource.

### Q24. A Route Table change is not generating a notification. What would you check?

**Answer:**

I would verify that **Route** **Table** **-** **Update** **Begin** is configured in the Event Rule. Then I would check the Notification Topic and 
Subscription.

### Q25. An NSG change is not generating a notification. How would you troubleshoot it?

**Answer:**

I would verify that **Network** **Security** **Group** **-** **Update** **Begin** is configured under the Networking service. Then I would check 
the Notifications action and selected Topic.

### Q26. The Event Rule is correctly matching the event, but the email is not received. What would you check?

**Answer:**

At this point, I would focus on the notification delivery path:

Event Rule → Topic → Subscription → Email

I would verify the Topic, subscription status, email endpoint, and subscription confirmation.



### Q27. Scenario: Unauthorized Production Network Change

**Question:**


Someone modifies a Security List in the production environment. The Network team needs to be alerted immediately. How would you design this?

**Answer:**

I would create an Event Rule for the **Networking** service and configure the appropriate Security List update event. I would use 


**Notifications** as the action and connect it to a Topic with the required subscriptions.

The flow would be:

```
Security List Update → Event → Event Rule → Notifications → Topic → Subscription → Email.
```

### Q28. Scenario: Network Configuration Monitoring

**Question:**

You are supporting a production environment and want to receive alerts whenever a Security List, Route Table, or NSG is updated. How would you 
implement it?

**Answer:**

I would create an Event Rule for the **Networking** service and configure the required update event types for Security List, Route Table, and NSG. 

Then I would configure Notifications as the action and associate the required Topic and subscriptions.

One Event Rule can monitor multiple network component update events.



### Q29. Scenario: Alert Not Received After Route Table Change

**Question:**


A Route Table was modified, but the Network team did not receive an email. What would be your troubleshooting approach?

**Answer:**



I would verify that the Event Rule is enabled and that **Route** **Table** **-** **Update** **Begin** is configured.

If that is correct, I would check the Notifications action, Topic, Subscription, and email endpoint.

I would isolate the issue by tracing:

```
Route Table Change → Event → Event Rule → Topic → Subscription → Email.
```

### Q30. Scenario: Event vs Alarm Decision

**Question:**

The requirement is to alert the Network team whenever a Security List rule is changed. Would you use an Event or a Monitoring Alarm?

**Answer:**

I would use **OCI** **Events**, because the requirement is based on a specific configuration change. A Monitoring Alarm would be more appropriate 
for a metric or condition such as CPU utilization exceeding a threshold.

### Q31. If the Event Rule is correct, can the email still fail?

**Answer:**

Yes. The Event Rule can correctly match the event while the notification delivery fails because of an issue with the Topic, Subscription, email 
endpoint, or subscription confirmation.

### Q32. If a Topic exists, does that guarantee that an event notification will be delivered?

**Answer:**

No. The Event Rule must trigger the Notification action, and the Topic must have an appropriate active subscription for delivery.

### Q33. Why would you create separate Event Rules instead of one rule for everything?

**Answer:**

I would decide based on operational and notification requirements. If different teams or actions are required for different event categories, 
separate rules can provide clearer control. If the requirements are similar, one rule can monitor multiple related event types.

### Q34. What would you check first when a network-change alert stops working?

**Answer:**

I would first verify whether the expected Event Rule is enabled and whether the required event type is configured. Then I would trace the 
notification path through the Topic, Subscription, and endpoint.

### Q35. What is your general troubleshooting approach for OCI Events notifications?

**Answer:**

I first verify that the expected **resource** **action** **change** **occurred** and that the corresponding event type is configured. Then I check 
the **Event** **Rule**, followed by the **Notifications** **action** **,** **Topic** **,** **Subscription** **,** **and** **endpoint**.

This allows me to determine whether the problem is with event detection, rule matching, or notification delivery.

### Q36. Explain OCI Events in a production interview in 30 seconds.

**Answer:**

OCI Events Service is used to detect specific actions or configuration changes in OCI resources. For example, I can monitor Security List, Route 
Table, or NSG updates using an Event Rule. When a matching event occurs, the rule triggers the Notifications action, which sends the event through 
a Topic to configured subscriptions such as email. For troubleshooting, I follow the complete flow from the resource change to the final 
notification.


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


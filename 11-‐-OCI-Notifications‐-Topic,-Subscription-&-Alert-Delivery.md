# Lab – OCI Notifications: Topic, Subscription & Alert Delivery

## 1. What is OCI Notifications?

OCI Notifications is a managed **Publish/Subscribe (Pub/Sub)** service used to send messages and alerts to subscribers.

It provides a communication mechanism between a message publisher and one or more subscribers.

**A typical notification flow is:**

```
Publisher → Topic → Subscription → Endpoint
```

**For example:**

```
OCI Monitoring Alarm → Topic → Email Subscription → Email Inbox
```


## 2. What is a Topic?

A **Topic** is a logical communication channel used to group and distribute messages.

The Topic acts as a central point where publishers send messages and subscribers receive them.

**For example:**

```
Network_Alarms_Topic
```

An alarm or event can publish a message to this Topic, and multiple subscriptions can receive that message.

**Important Point**

A Topic is not the final destination.

It is the communication channel between the **publisher** and **subscriber.**


## 3. What is a Subscription?

A **Subscription** defines where messages published to a Topic should be delivered.

The destination is called an **Endpoint.**

**Examples:**

•	Email

•	SMS

•	Other supported notification endpoints

**For example:**

```
Topic: Network_Alarms_Topic
Subscription: Email
Endpoint: admin@example.com
```

The Topic can have multiple subscriptions.

**For example:**

```
Network_Alarms_Topic
→ Email Subscription
→ SMS Subscription
→ Other configured endpoints
```

## 4. Topic vs Subscription

**Topic** | **Subscription**
-- | --
Logical   communication channel | Delivery   configuration
Receives   published messages | Receives   messages from the Topic
Acts as a   central communication point | Defines the   destination
Can have   multiple subscriptions | Belongs to a   specific Topic
Does not   represent the final endpoint | Points to the   endpoint

**Easy way to remember**

**Topic** = Where the message is published

**Subscription** = Where the message should be delivered



## 5. What is a Notification Message?

A notification message is the actual message or alert delivered through the OCI Notifications service.

For example, when an OCI Monitoring Alarm is triggered, the alarm can publish a message to a Topic.

The Topic then distributes that message to its active subscriptions.



## 6. Publisher


A **Publisher** is the source that sends a message to the Topic.

**Examples include:**

•	OCI Monitoring Alarm

•	OCI Events

**Example:**

```
CPU Alarm → publishes message → Network_Alarms_Topic
```

The Topic does not normally create the alert itself.

The publisher generates or publishes the message.


## 7. Subscriber

A **Subscriber** is the configured destination that receives messages from the Topic.

**For example:**

```
Email subscription → user email address
```

The subscriber receives the message after the subscription is configured and confirmed where confirmation is required.

## 8. End-to-End Notification Flow

**The complete flow can be understood as:**

```
Monitoring Alarm / Event
↓
Topic
↓
Subscription
↓
Endpoint
↓
Email / Notification
```

**Example**

Suppose CPU utilization becomes very high.

**OCI Monitoring Alarm**

```
detects the configured condition.
↓
The alarm publishes a message to:

CPU_Alarm_Topic
↓
The Topic sends the message to:

Email Subscription
↓
```
The subscriber receives the notification in the configured email address.

## 9. When Do We Use OCI Notifications?

**Monitoring Alerts**

Notifications can be used when monitoring conditions require attention.

**Example:**


•	High CPU utilization

•	Resource availability issue


•	Database-related monitoring alert

**Infrastructure Changes**

Notifications can be used when important infrastructure changes occur.

**Examples:**

•	Resource deleted

•	Security rule changed

•	Configuration changed

**Automation**

Notifications can also be integrated with automation workflows.

For example, a notification can be used as part of a workflow involving an OCI Function.

The original lab identifies monitoring alerts, infrastructure changes, and automation as key use cases.


## 10. – Create a Notification Topic

### Step 1: Open Notifications

1.	Log in to the OCI Console.

2.	Open the **Navigation Menu.**

3.	Go to **Developer Services.**

4.	Under **Application Integration**, select **Notifications.**




## Step 2: Select Compartment

1.	Select the required compartment.

2.	Verify that you are working in the correct compartment.



## Step 3: Create Topic

1.	Click **Create Topic.**

2.	Enter the Topic name.

3.	Enter a description if required.

4.	Click **Create.**

The Topic should now appear in the Topic list with its status.



## 11. – Create an Email Subscription

### Step 1: Open the Topic

1.	Click the Topic name.

2.	Click **Create Subscription.**

## Step 2: Configure Subscription

1.	Select the required **Protocol.**

2.	For this lab, select: **Email**

3.	Enter the required email address in **Endpoint.**

4.	Click **Create.**
The original lab uses Email as the subscription protocol and the email address as the endpoint.



## 12. Email Subscription Confirmation

**After creating the email subscription:**

1.	Check the subscription status.

2.	Initially, the subscription can show **Pending.**

3.	Open the configured email inbox.

4.	Find the OCI notification subscription confirmation email.

5.	Open the confirmation email.

6.	Click the **Confirm Subscription** link.

7.	Return to OCI Console.

8.	Refresh the subscription page.

9.	Verify the subscription status.

The original lab specifically identifies the confirmation process for Email/SMS subscriptions and notes that the subscription initially appears as 
Pending.



## 13. Why is Subscription Confirmation Required?

For email-based subscriptions, the recipient needs to confirm that they want to receive messages from the Topic.

Therefore, simply creating the subscription does not mean that notification delivery is immediately active.

The subscription must reach the appropriate active/confirmed state before relying on it for notification delivery.



## 14. – Connect an Alarm to the Topic

Creating a Topic and Subscription alone does not generate alerts.

A publisher such as an OCI Monitoring Alarm needs to publish a message to the Topic.

**The general configuration flow is:**

```
Monitoring → Alarm → Notification Topic → Email Subscription
```

**For an alarm-based notification:**

1.	Create or open an OCI Monitoring Alarm.

2.	Configure the required metric.

3.	Configure the alarm condition.

4.	Select the notification destination.

5.	Select the previously created Topic.

6.	Save the alarm configuration.

The exact alarm configuration depends on the monitored resource and metric.



## 15. Example Notification Scenario

Suppose we want an alert when CPU utilization becomes high.

**Example:**

```
Metric: CPU Utilization
Condition: CPU utilization exceeds the configured threshold
Alarm State: FIRING
Notification Topic: CPU_Alarm_Topic
Subscription: Email
Endpoint: Administrator email address
```

**The resulting flow is:**

```
CPU Metric → Alarm → Topic → Email Subscription → Email
```

## 16. How Notification Delivery Works

**When the configured condition occurs:**

1.	Monitoring evaluates the metric.

2.	The alarm changes state according to the configured condition.

3.	The alarm publishes a message to the selected Topic.

4.	The Topic distributes the message to its subscriptions.

5.	The active subscription delivers the message to its configured endpoint.

This is the main **Publish/Subscribe** model used by OCI Notifications.



## 17. Interview Questions and Scenarios

### Q1. What is OCI Notifications?

**Answer:**

OCI Notifications is a managed **Publish/Subscribe service** used to deliver messages and alerts to configured subscribers.

### Q2. What is a Topic in OCI Notifications?

**Answer:**

A Topic is a logical communication channel where publishers send messages and from which messages are distributed to configured subscriptions.

### Q3. What is a Subscription?

**Answer:**

A Subscription defines where messages published to a Topic should be delivered. The destination is called an endpoint.

### Q4. What is an Endpoint?

**Answer:**

An Endpoint is the actual destination associated with a subscription, such as an email address.

### Q5. What is a Publisher?

**Answer:**

A Publisher is the source that publishes a message to a Topic. For example, an OCI Monitoring Alarm or OCI Event can act as a publisher.

### Q6. What is a Subscriber?

**Answer:**

A Subscriber is the configured destination that receives messages through a subscription.

### Q7. What is the basic OCI Notifications flow?

**Answer:**

**The basic flow is:**

```
Publisher → Topic → Subscription → Endpoint
```

**For example:**

```
Monitoring Alarm → Topic → Email Subscription → Email
```

### Q8. What is the difference between a Topic and a Subscription?

**Answer:**

A **Topic** is the communication channel where messages are published, while a **Subscription** defines where those messages should be delivered.



### Q9. Does creating a Topic automatically send notifications?

**Answer:**

No. A Topic only acts as the communication channel. A publisher must publish a message to it, and an active subscription must be configured for 
delivery.

### Q10. Can one Topic have multiple subscriptions?

**Answer:**

Yes. A Topic can distribute the same message to multiple configured subscriptions.

### Q11. Can multiple alarms use the same Topic?

**Answer:**

Yes. Multiple notification sources can use the same Topic when they have a common notification requirement.

### Q12. Why would you use separate Topics?

**Answer:**

I would use separate Topics to logically separate notification categories such as Network, Compute, Database, or Security alerts. This makes 
notification management easier.

### Q13. What happens when an Email Subscription is created?

**Answer:**

The subscription can initially remain in a **Pending** state. The recipient needs to confirm the subscription through the confirmation email 
before it becomes usable for notification delivery.

### Q14. Why is email subscription confirmation required?

**Answer:**

It confirms that the recipient wants to receive notifications from the Topic. Creating the subscription alone does not make email delivery 
immediately active.

### Q15. How does a Monitoring Alarm send an email notification?

**Answer:**

The Monitoring Alarm publishes a message to the configured Topic. The Topic distributes it to the active Email Subscription, which delivers it to 
the configured email endpoint.

### Q16. What are common use cases for OCI Notifications?

**Answer:**

Common use cases include monitoring alerts, infrastructure changes, and automation workflows. For example, high CPU utilization, resource changes, 
or security-related events can trigger notifications.



### Q17. An alarm is FIRING, but the email notification is not received. How would you troubleshoot it?

**Answer:**

I would check the complete notification path:

```
Alarm → Topic → Subscription → Endpoint
```

I would verify the alarm's selected Topic, subscription status, email endpoint, and confirmation status. Since the alarm is already FIRING, I 
would focus mainly on the notification configuration and delivery path.

### Q18. A Subscription is Active, but no notification is received. What would you check?

**Answer:**

I would verify the subscription status, Topic configuration, alarm configuration, selected Topic, endpoint, and alarm state. I would also confirm 
that the alarm is publishing to the same Topic where the subscription is configured.

### Q19. A Topic exists, but no notification is being received. What could be wrong?

**Answer:**

A Topic alone does not deliver notifications. I would verify that a publisher is configured to use the correct Topic and that an active 
subscription with the correct endpoint exists.

### Q20. A subscription is in Pending state. How would you troubleshoot it?

**Answer:**

I would check whether the confirmation email was received. If it is available, I would confirm the subscription and then verify that the 
subscription status changes to the appropriate active state.

### Q21. What would you check if the notification is going to the wrong email address?

**Answer:**

I would verify the email endpoint configured in the subscription. If the endpoint is incorrect, I would correct the subscription configuration and 
retest notification delivery.

### Q22. How would you troubleshoot a notification issue without immediately changing the configuration?

**Answer:**

I would first trace the notification flow from **Publisher** **→** **Topic** **→** **Subscription** **→** **Endpoint** and identify the exact 
layer where delivery is failing. Then I would make the minimum required change and retest.

### Q23. How would you design notification Topics for a production environment?

**Answer:**

I would group notifications logically based on operational requirements. For example, I could have separate Topics for Network, Compute, Database, 
and Security alerts. If multiple teams need the same alert, I could use multiple subscriptions under the appropriate Topic.

### Q24. What would you do if multiple teams need to receive the same alarm?

**Answer:**

I would use a common Topic and configure multiple appropriate subscriptions so the same published message can be delivered to the required 
destinations.



### Q25. Scenario: CPU Alarm Is FIRING but Email Is Not Received

**Question:**

A production Compute Instance has high CPU utilization. The OCI Monitoring Alarm is showing **FIRING**, but the support team has not received an 
email. How would you troubleshoot?

**Answer:**

I would first verify that the alarm is configured with the correct Notification Topic. Then I would check whether the Topic has an active Email 
Subscription and whether the email endpoint is correct and confirmed.

I would trace:

```
Alarm → Topic → Subscription → Email Endpoint
```

This helps identify exactly where the notification delivery is failing.

### Q26. Scenario: Subscription Is Pending

**Question:**

You created an Email Subscription, but its status remains Pending. What would you do?

**Answer:**

I would check the configured email inbox for the OCI subscription confirmation email. I would confirm the subscription and then verify its status 
in the OCI Console.

### Q27. Scenario: Wrong Topic Configured

**Question:**

The alarm is FIRING and the subscription is Active, but no email is received. You discover that the alarm is configured with a different Topic. 
What is the RCA?

**Answer:**

The alarm is publishing to a Topic that does not have the expected Email Subscription. I would correct the alarm's Notification Topic to the 
intended Topic and retest the notification flow.

### Q28. Scenario: Multiple Notification Requirements

**Question:**


A production environment needs separate notifications for Network, Compute, Database, and Security alerts. How would you design it?

**Answer:**

I would logically separate the notification channels using appropriate Topics, for example:

**Network Topic**

**Compute Topic**

**Database Topic**

**Security Topic**

Then I would configure the required subscriptions for each Topic based on the teams that need those notifications.

### Q29. Scenario: Topic Exists but No Alert Is Delivered

**Question:**

The Topic exists and the application team assumes notifications should work, but nothing is being delivered. What would you explain?

**Answer:**

I would explain that a Topic by itself does not generate or deliver notifications. We need a **publisher** to publish a message and an **active** 
**subscription** to define the delivery destination.

### Q30. Scenario: Notification Stops Working After a Configuration Change

**Question:**

Notifications were working earlier, but after a monitoring configuration change they stopped. How would you approach the RCA?

**Answer:**

I would compare the current configuration with the previous working configuration. I would verify the alarm condition, selected Topic, 
subscription status, and endpoint. I would identify the configuration change that broke the notification path and correct only the affected 
component.



Cross Questions

### Q31. If the alarm is FIRING, does it guarantee that an email will be received?

**Answer:**

No. FIRING confirms that the alarm condition has been triggered, but notification delivery still depends on the correct Topic, active 
Subscription, and valid endpoint.

### Q32. If a Topic exists, does it mean notification delivery is configured?

**Answer:**

No. A Topic is only the communication channel. We also need a publisher and an appropriate active subscription.

### Q33. What is the most important troubleshooting model for OCI Notifications?

**Answer:**

I use:

```
Publisher → Topic → Subscription → Endpoint
```

I identify which component in this chain is failing and troubleshoot that layer first.

### Q34. Why is the Topic important in a production notification design?

**Answer:**

The Topic provides a central communication channel between notification publishers and subscribers. It also allows the same message to be 
distributed to multiple subscriptions when required.

### Q35. How would you explain OCI Notifications in a real interview?

**Answer:**

OCI Notifications is a managed Publish/Subscribe service used for alerts and messages. A publisher such as a Monitoring Alarm publishes a message 
to a Topic, and the Topic distributes it through configured subscriptions to endpoints such as email. For troubleshooting, I follow the complete 
**Publisher** **→** **Topic** **→** **Subscription** **→** **Endpoint** flow.





## 18. Quick Revision

**Core Flow**

```
Publisher → Topic → Subscription → Endpoint
```

**Alarm Flow**

```
Monitoring Alarm → Topic → Email Subscription → Email
```

**Remember**

•	**Notification →** Managed Publish/Subscribe service

•	**Topic →** Communication channel

•	**Publisher →** Sends message

•	**Subscription →** Defines delivery destination

•	**Endpoint →** Actual destination

•	**Alarm →** Can act as a notification source

•	**Email Subscription →** Requires confirmation

•	**Pending →** Subscription requires confirmation

•	**Active →** Subscription is ready for delivery



## 19. 30-Second Interview Answer

"OCI Notifications is a managed **Publish/Subscribe service** used to deliver alerts and messages. A **Publisher**, such as a Monitoring Alarm or 
Event, publishes a message to a **Topic**. The Topic acts as a communication channel, and the configured **Subscription** defines where the message should be delivered, such as an **Email endpoint**. For troubleshooting, I check the complete flow from **Publisher → Topic → Subscription → Endpoint**, including the **alarm configuration, Topic, subscription status, and endpoint confirmation.**"

**OCI Notifications working flow diagram**

```
                    OCI Monitoring
                         │
                         │ CPU > 80%
                         ▼
                  ┌──────────────┐
                  │     Alarm    │
                  │   FIRING     │
                  └──────┬───────┘
                         │
                         │ Publish Message
                         ▼
                  ┌──────────────┐
                  │     Topic    │
                  │ CPU_Alarm    │
                  └──────┬───────┘
                         │
                         │
                         ▼
                  ┌──────────────┐
                  │ Subscription │
                  │    Email     │
                  └──────┬───────┘
                         │
                         │ Deliver
                         ▼
                  ┌──────────────┐
                  │   Endpoint   │
                  │ Email Address│
                  └──────┬───────┘
                         │
                         ▼
                  Notification
```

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



## 17. Troubleshooting

### Scenario 1: Subscription is Pending

If the subscription is in **Pending** state, I would check whether the confirmation email has been received and whether the subscription has been 
confirmed. If the email is not confirmed, I would open the confirmation email and click the confirmation link, then verify the subscription status 
again.



### Scenario 2: Subscription is Active but Email Notification is Not Received

If the subscription is **Active** but the email notification is not received, I would verify the **subscription status, Topic configuration, alarm 
configuration, selected notification Topic, email endpoint, and alarm state.**

I would mainly check whether the alarm is publishing the message to the same Topic where the email subscription is configured.

A possible issue could be that the alarm is configured with a different Topic or the alarm condition has not actually been triggered.



### Scenario 3: Alarm is FIRING but No Email is Received

If the alarm is **FIRING** but no email is received, I would verify the complete notification flow:

```
Alarm → Topic → Subscription → Endpoint
```

I would check the **alarm configuration, notification Topic, Topic name, subscription status, email endpoint, and subscription confirmation.**

The main purpose is to identify where the notification flow is breaking. If the alarm is already FIRING, I would focus more on the **notification configuration and delivery path.**

### Scenario 4: Topic Exists but No Notification is Received

If the Topic exists but notifications are not being received, I would verify whether a **subscription exists,** whether it is **active**, whether 
the **endpoint is correct**, and whether the **publisher is configured to use the correct Topic.**

A Topic alone does not deliver notifications. There must be a configured publisher and an active subscription.

### Scenario 5: Wrong Email Address Configured

If the notification is being sent but the intended recipient is not receiving it, I would check the **email endpoint configured in the 
subscription.**

I would verify that the email address is correct. If the wrong endpoint is configured, I would correct the subscription configuration and verify 
the notification again.



## 22. Troubleshooting Summary

**When a notification is not received, think about the complete flow:**

```
Publisher → Topic → Subscription → Endpoint
```

**Ask:**

**Publisher**

Is the alarm/event actually generating a message?

**Topic**

Is the publisher configured to use the correct Topic?

**Subscription**

Does the Topic have an active subscription?

**Endpoint**

Is the endpoint correct and confirmed?

This approach helps identify exactly where the notification flow is failing.



## 23. Interview Questions and Answers

### Q1. What is OCI Notifications?

OCI Notifications is a managed Publish/Subscribe service used to send messages and alerts to configured subscribers.



### Q2. What is a Topic?

A Topic is a logical communication channel where publishers send messages and subscribers receive them through subscriptions.



### Q3. What is a Subscription?

A Subscription defines the destination where messages published to a Topic should be delivered.



### Q4. What is an Endpoint?

An Endpoint is the destination associated with a subscription.

For an email subscription, the endpoint is the configured email address.



### Q5. What is the difference between Topic and Subscription?

A Topic is the communication channel, while a Subscription defines where messages from that Topic should be delivered.



### Q6. Does creating a Topic automatically send notifications?

No.

A publisher must publish a message to the Topic, and the Topic must have an appropriate subscription for message delivery.



### Q7. What can act as a publisher?

Services such as OCI Monitoring Alarm or OCI Events can publish messages to a Topic.



### Q8. What happens when an Email subscription is created?

The subscription can initially remain in a pending state. The recipient needs to confirm the subscription through the confirmation email before it 
becomes usable for notification delivery.



### Q9. How does an OCI Monitoring Alarm send an email notification?

The alarm publishes a message to a configured Notification Topic. The Topic then sends the message to the active email subscription, which 
delivers it to the configured email endpoint.

### Q10. Can one Topic have multiple subscriptions?

Yes.

A Topic can be used to distribute messages to multiple configured subscriptions.



## 24. Follow-up / Cross Questions

### Q: If the alarm is FIRING but the email is not received, what will you check?

I will check the complete notification path: Alarm → Topic → Subscription → Endpoint. I will verify that the alarm is using the correct Topic, the 
subscription is active, and the email endpoint is correct and confirmed.

### Q: Topic is created but no notification is coming. Why?

A Topic only acts as the communication channel. We also need a configured publisher and an active subscription.

### Q: Subscription is Pending. What does it mean?

It generally means the email subscription has not yet been confirmed by the recipient.

### Q: Can multiple alarms use the same Topic?

Yes. Multiple notification sources can use the same Topic when they have a common notification requirement.

### Q: Why would you use separate Topics?

We can use separate Topics to logically separate different types of notifications, such as:

•	Network alerts

•	Compute alerts

•	Database alerts

•	Security alerts

This makes notification management easier.



## 25. Real-Time Interview Scenario

**Scenario**

"Suppose the CPU alarm is showing FIRING, but the application support team has not received an email. How will you troubleshoot?"

**Answer**

"I will first verify that the alarm is actually in the **FIRING** state and is configured with the correct **Notification Topic**. Then I will 
check whether the Topic has an **active Subscription** and whether the **email endpoint** is correct and confirmed. I will then verify the 
complete notification flow from **Alarm → Topic → Subscription → Endpoint** to identify where the message delivery is failing."



## 26. Quick Revision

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



## 27. 30-Second Interview Answer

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

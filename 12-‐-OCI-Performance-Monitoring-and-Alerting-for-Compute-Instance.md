# Lab – OCI Performance Monitoring and Alerting for Compute Instance

## 1. What is OCI Monitoring?

**OCI Monitoring** is used to collect and monitor metrics from OCI resources.

**For a Compute Instance, metrics can be used to monitor performance-related information such as:**

•	CPU utilization

•	Memory usage

•	Disk-related metrics

•	Network-related metrics

Monitoring helps identify performance issues and allows us to configure alarms when a metric crosses a defined threshold.


## 2. What is an Alarm?

An **Alarm** continuously evaluates a metric over a configured time period.

When the metric satisfies the configured trigger condition, the alarm changes state and can generate a notification.

**For example:**

```
CPU Utilization > 80% for 15 minutes
```

The alarm evaluates the CPU metric and triggers when the configured condition is met.


## 3. Important Monitoring Concepts

### Metric

A **Metric** is a numerical measurement collected from an OCI resource.

**Examples:**



•	CPU utilization

•	Memory utilization

•	Network traffic

For this lab, the main metric is:

**CpuUtilization**



### Namespace

A **Namespace** identifies the source/category of metrics.


**For the Compute Agent metric used in this lab:**


```
Namespace: oci_computeagent
```


### Metric Name

The **Metric Name** identifies the specific metric being monitored.

**Example:**

```
CpuUtilization
```

### Metric Dimension

A **Dimension** helps identify the specific resource or characteristic to which the metric belongs.

For example, when multiple compute instances exist, dimensions help identify the particular instance whose metric is being evaluated.

### Interval

The **Interval** determines the time period over which metric data is evaluated.

**In this lab:**

```
Interval: 1 minute
```

### Statistic

A **Statistic** determines how the metric data is aggregated for evaluation.

**In this lab:**

```
Statistic: Mean
```

This means the alarm evaluates the mean value of the metric over the selected interval.


### Trigger Condition

The trigger condition defines when the alarm should change state.


**Example:**

```
CpuUtilization > 80

with the condition sustained for:
15 minutes
```

## 4. Alarm Use Cases

OCI Monitoring Alarms can be used for different performance and health conditions.

**CPU Utilization**

Example:

```
CPU Utilization > 80%
```

**Memory Usage**

Example:

```
A memory utilization threshold is crossed.
```

**Disk Usage**

Example:

```
Disk utilization becomes high.
```

**Network Traffic**

Example:

```
Network traffic behaves abnormally.
```

The source lab identifies CPU, memory, disk, and network conditions as common alarm use cases.



## 5. Alarm Working Flow

```

         OCI Compute Instance
                       │
                       │
                       ▼
                  OCI Metrics
                       │
                       │ CpuUtilization
                       ▼
                ┌───────────────┐
                │ Monitoring    │
                │    Alarm      │
                └───────┬───────┘
                        │
                Condition Met
               CPU > 80% / 15 min
                        │
                        ▼
                Alarm State Change
                        │
                        ▼
                OCI Notifications
                        │
                        ▼
                     Topic
                        │
                        ▼
                  Subscription
                        │
                        ▼
                     Email
```

**Short Flow**

```
Instance → Metric → Alarm → Condition → State Change → Notification → Topic → Subscription → Email
```


## 6. Alarm States

The alarm evaluates the configured metric and condition.

When the condition is not breached, the alarm can remain in its normal state.

When the configured threshold is breached according to the alarm condition, the alarm changes to a firing state and can send a notification if 
notification is configured.

**For interview purposes, remember:**

```
Normal condition → Alarm OK
Condition breached → Alarm FIRING
```

## 7.Method 1 – Create Alarm from Metrics

This is the quick method.


It is useful when you are already viewing the metric of the required instance and want to create an alarm directly from that metric.

The original lab describes this as the quick method and notes that OCI automatically fills metric details, reducing manual configuration.


### Step 1: Open Instance Monitoring

1.	Go to **Compute → Instances.**

2.	Click the required instance.

3.	Open the **Monitoring** tab.

4.	Scroll to the **Metrics** section.

5.	Locate the **CPU Utilization** graph.

6.	Click the three-dot menu on the graph.

7.	Select **Create an alarm on this query.**


## Step 2: Configure Alarm

1.	Enter the **Alarm Name.**

2.	Enter the **Alarm Summary.**

3.	Verify the automatically populated:

```
o	Namespace
o	Metric Name
o	Resource
```

OCI automatically fills these metric details when creating the alarm from the metric query.

### Step 3: Configure Condition

1.	Set the condition:

```
CPU Utilization > 80%
```

2.	Set the trigger delay/time condition:

```
15 minutes
```

3.	Select the required severity such as **Warning** or **Critical**, according to the requirement.

The original lab uses CPU Utilization greater than 80% with a 15-minute trigger delay.

### Step 4: Configure Notification

1.	Set **Destination Service to Notification.**

2.	Select the required compartment.

3.	Select an existing Topic or create a new Topic.

4.	Save the alarm.

The source lab uses the Notification service and an existing or newly created Topic as the alarm destination.



## 8. Method 2 – Create Alarm from Alarm Definitions

This method provides more manual control over the alarm configuration.

It is useful when you want to explicitly configure the metric, namespace, dimensions, interval, and statistic.

The original lab describes this as the manual method that provides full control.



### Step 1: Open Alarm Definitions

1.	Open the **Navigation Menu.**

2.	Go to **Observability & Management.**

3.	Select **Alarm Definitions.**



### Step 2: Create Alarm

1.	Click **Create Alarm.**



### Step 3: Configure Basic Information

1.	Enter the **Alarm Name.**

2.	Enter the **Description.**


### Step 4: Configure Metric

1.	Select the required **Compartment.**

2.	Select the **Namespace:**


```
oci_computeagent
```

3.	Select the **Metric Name:**

```
CpuUtilization
```

4.	Set the **Interval:**

```
1 minute
```

5.	Set the **Statistic:**

```
Mean
```

The original lab uses these exact values for the CPU metric configuration.


### Step 5: Configure Metric Dimension

1.	Select the required **Dimension Name.**

2.	Select the corresponding **Dimension Value.**

3.	Verify that the dimension identifies the required compute resource.



### Step 6: Configure Trigger Condition



1.	Set:

```
CpuUtilization > 80
```

2.	Set the duration:

```
15 minutes
```


### Step 7: Configure Notification

1.	Set **Destination Service** to **Notification.**

2.	Select the required compartment.

3.	Select an existing Topic or create a new Topic.

4.	Save the Alarm.

The source lab follows the same Notification configuration in the manual method.


## 9. Method 1 vs Method 2




**Method   1 – From Metrics** | **Method   2 – Alarm Definitions**
-- | --
Quick   configuration | Manual   configuration
Start from   the metric graph | Start from   Alarm Definitions
OCI   automatically fills metric details | Metric   details are selected manually
Faster for   common monitoring tasks | More control   over configuration
Good for   quick alarm creation | Good when   specific metric configuration is required



**Interview Answer**

"I can create an alarm directly from an existing metric graph, which is the quicker approach because OCI automatically populates the metric details. Alternatively, I can create the alarm from Alarm Definitions when I need more control over the namespace, metric, dimensions, interval, and statistic."


## 10. CPU Monitoring Example

Suppose we want to monitor a production compute instance.

**Requirement:**

Send an alert when CPU utilization remains above 80% for 15 minutes.

**Configuration:**

```
Namespace: oci_computeagent
Metric: CpuUtilization
Interval: 1 minute
Statistic: Mean
Condition: CPU Utilization > 80%
Duration: 15 minutes
Destination: OCI Notifications Topic
Subscription: Email
```


## 11. Memory Monitoring

Memory monitoring follows the same general alarm concept.

The monitoring requirement can be based on the available memory metric exposed for the compute environment.

**The general configuration flow is:**

```

Memory Metric → Alarm Condition → Notification Topic → Subscription

```

**For example:**

Trigger an alarm when memory utilization remains above the defined threshold for the configured duration.

**Important**

The exact metric name and available memory metric depend on the metrics exposed by the OCI monitoring agent/configuration.

Therefore, before creating a memory alarm, verify the available memory metric in the instance's Monitoring → Metrics section rather than assuming the CPU metric configuration.


## 12. Validation

**After creating the alarm:**

1.	Open the alarm details.

2.	Verify the alarm name.

3.	Verify the metric.

4.	Verify the trigger condition.


5.	Verify the notification destination.

6.	Verify the Topic.

7.	Verify the alarm state.

8.	Verify the configured subscription.

9.	Verify the email notification when the condition is triggered.


## 13. Troubleshooting

### Scenario 1: Alarm is not triggering

If the alarm is not triggering, I would first verify the **metric, threshold, interval, statistic, dimension, and evaluation duration.**

**For example, if the condition is:**

```
CPU > 80% for 15 minutes
```

The CPU must satisfy the configured condition according to the alarm evaluation before the alarm changes state.

I would also verify that the selected dimension points to the correct compute instance.

### Scenario 2: Alarm is FIRING but Email is Not Received

If the alarm is **FIRING** but the email is not received, I would check the notification configuration.

I would verify the **Notification Topic, subscription status, email endpoint, and subscription confirmation.**

**The troubleshooting path would be:**

```
Alarm → Topic → Subscription → Email
```


### Scenario 3: Alarm is Monitoring the Wrong Instance

If the alarm is evaluating metrics from the wrong instance, I would check the **Metric Dimension.**

The dimension should identify the intended compute resource.

I would verify the dimension name and dimension value configured in the alarm.


### Scenario 4: Alarm is Triggering Unexpectedly

If an alarm is triggering more frequently than expected, I would verify the **threshold, interval, statistic, and evaluation duration.**

For example, a low threshold or a short evaluation period may cause the alarm to trigger during normal temporary fluctuations.


### Scenario 5: Metric Data is Not Available

If the required metric is not available, I would verify that the required metric is being collected and that I am looking at the correct 
**compartment, namespace, resource, and metric.**

For Compute Agent-based metrics, I would also verify the relevant monitoring agent configuration.


## 14. Real-Time Scenario

**Scenario**

The production server is experiencing high CPU utilization, but we did not receive an alert.

**Interview Answer**

"I would first check whether the **CpuUtilization metric** is being collected for the correct instance. Then I would verify the **alarm condition, 
threshold, interval, statistic, dimension, and evaluation duration**. If the alarm is already in the **FIRING state**, I would focus on the **Notification Topic, subscription status, and email endpoint**. This helps me determine whether the problem is with metric collection, alarm evaluation, or notification delivery."

## 15. Interview Questions and Answers

### Q1. What is OCI Monitoring?


OCI Monitoring is a service used to collect and monitor metrics from OCI resources and evaluate those metrics for operational and performance monitoring.

### Q2. What is an Alarm?

An Alarm continuously evaluates a metric against a configured condition and changes state when the condition is met.

It can also send notifications when configured with the Notification service.



### Q3. What is a Metric?

A Metric is a numerical measurement collected from an OCI resource.

Examples include CPU utilization, memory-related metrics, disk metrics, and network metrics.



### Q4. What is a Namespace?

A Namespace identifies the source or category of the metric.

**For the Compute Agent metric used in this lab:**

```
oci_computeagent
```

### Q5. What is the difference between Metric and Alarm?

A **Metric provides the measurement.

An **Alarm** evaluates that measurement against a configured condition and generates an alert when the condition is met.



### Q6. What is a Dimension?

A Dimension helps identify the specific resource or characteristic associated with a metric.

It is useful when multiple resources expose the same type of metric.



### Q7. What is the purpose of the Statistic?

The Statistic defines how metric data is aggregated for evaluation.

**Examples can include:**

•	Mean

•	Sum

•	Minimum

•	Maximum

In this lab, the configured statistic is **Mean.**



### Q8. What is the purpose of the Interval?

The Interval defines the time period over which metric data is evaluated.

In this lab, the interval is **1 minute.**



### Q9. What is a Trigger Condition?

A trigger condition defines when the alarm should change state.

**Example:**

```
CPU Utilization > 80% for 15 minutes
```

### Q10. What is the difference between the two alarm creation methods?

The first method creates an alarm directly from an existing metric and is faster.

The second method starts from Alarm Definitions and allows more manual control over metric configuration.



### Q11. How do you send an alarm notification through email?

I configure the alarm with the **Notification service**, select a **Topic**, and associate an active **Email Subscription** with that Topic.



### Q12. What will you check if an alarm is not triggering?

I would check the **metric, namespace, dimension, interval, statistic, threshold, and evaluation duration** and verify that the correct resource 
is being monitored.



## 16. Follow-up / Cross Questions

### Q: CPU is currently 85%, but the alarm is not FIRING. Why?

I would check whether the condition requires CPU to remain above 80% for a specific duration, such as 15 minutes. A short CPU spike may not 
satisfy the configured evaluation period.

### Q: Alarm is FIRING but email is not received. What will you check?


I would check the **Notification Topic, subscription status, email endpoint, and subscription confirmation.**

### Q: Why do we use Mean as the statistic?


Mean provides the average value of the metric during the configured evaluation interval. The appropriate statistic depends on the monitoring 
requirement.

### Q: Why do we configure a duration such as 15 minutes?

It helps avoid triggering an alarm for a short-lived spike when the requirement is to detect a sustained performance issue.

### Q: What is the purpose of a dimension?

A dimension helps identify the specific resource or metric characteristic being evaluated, which is especially important when multiple resources 
have similar metrics.

### Q: What is the difference between monitoring and alerting?

**Monitoring** observes and collects metrics.

**Alerting** uses configured conditions to determine when an issue requires attention and can generate a notification.



## 17. Quick Revision

**Monitoring Flow**

```
Instance → Metric → Alarm → Condition → State Change → Notification
```


**CPU Alarm Configuration**

```
Namespace: oci_computeagent
Metric: CpuUtilization
Interval: 1 minute
Statistic: Mean
Condition: CPU > 80%
Duration: 15 minutes
Destination: Notification Topic
```

**Troubleshooting Flow**

```
Metric → Dimension → Threshold → Interval → Statistic → Duration → Alarm State → Topic → Subscription → Email
```

**Remember**

•	**Metric →** Measurement

•	**Namespace →** Metric source/category

•	**Dimension →** Identifies resource/metric characteristic

•	**Interval →** Evaluation time period

•	**Statistic →** Aggregation method

•	**Condition →** Trigger rule

•	**Alarm →** Evaluates the metric

•	**Topic →** Notification communication channel

•	**Subscription →** Notification destination configuration



## 18. 30-Second Interview Answer

"I use OCI **Monitoring** to collect and evaluate performance **metrics** from compute instances. For example, I can create an **Alarm** on the 
**CpuUtilization** metric and configure a condition such as **CPU above 80% for 15 minutes.** While configuring the alarm, I verify the 
**namespace, metric, dimension, interval, and statistic** so that the correct resource is monitored. I can then configure the **Notification 
service** with a **Topic and Subscription** to send an alert. If the alert is not working, I troubleshoot from **metric collection → alarm 
condition → alarm state → notification Topic → subscription → email endpoint.**"


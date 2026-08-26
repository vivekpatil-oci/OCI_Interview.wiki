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


## 13. Interview Questions & Scenario 

### Q1. What is OCI Monitoring?

**Answer:**

OCI Monitoring is a service used to collect and monitor metrics from OCI resources and evaluate their performance and operational health.

### Q2. What is an Alarm in OCI Monitoring?

**Answer:**

An Alarm continuously evaluates a metric against a configured condition. When the condition is met, the alarm changes state and can generate a 
notification.

### Q3. What is a Metric?

**Answer:**

A Metric is a numerical measurement collected from an OCI resource, such as CPU utilization, memory-related metrics, disk metrics, or network 
metrics.

### Q4. What is a Namespace?

**Answer:**

A Namespace identifies the source or category of a metric. For the Compute Agent metric in this setup, the namespace is oci_computeagent.

### Q5. What is a Metric Dimension?

**Answer:**

A Dimension helps identify the specific resource or characteristic associated with a metric. It is especially useful when multiple resources 
expose similar metrics.

### Q6. What is a Statistic?

**Answer:**

A Statistic defines how metric data is aggregated for evaluation. Examples include Mean, Sum, Minimum, and Maximum.

### Q7. What is an Interval in an Alarm?

**Answer:**

An Interval defines the time period over which metric data is evaluated.

### Q8. What is a Trigger Condition?

**Answer:**

A Trigger Condition defines when an alarm should change state based on the monitored metric.

For example:

```
CPU Utilization > 80% for 15 minutes
```

## Q9. What is the difference between a Metric and an Alarm?

**Answer:**

A **Metric** **provides** **the** **measurement**, while an **Alarm** **evaluates** **that** **measurement** **against** **a** **configured** 
**condition** and changes state when the condition is satisfied.

### Q10. What is the difference between Monitoring and Alerting?

**Answer:**

**Monitoring** collects and observes metrics, while **Alerting** uses configured conditions to identify when attention is required and can 

generate notifications.



### Q11. What metrics would you commonly monitor for a Compute Instance?

**Answer:**

I would commonly monitor CPU utilization, memory-related metrics, disk-related metrics, and network-related metrics, depending on the workload and 
available metrics.

### Q12. How would you configure an alarm for high CPU utilization?

**Answer:**

I would select the appropriate CPU metric and resource dimension, define the threshold and evaluation duration, and configure a Notification Topic 
if an alert is required.

For example, the requirement could be CPU above 80% for 15 minutes.

### Q13. Why would you configure a duration such as 15 minutes instead of triggering immediately?

**Answer:**

A duration helps identify a sustained performance issue instead of triggering an alarm for a short-lived CPU spike.

### Q14. What is the purpose of a Dimension when creating an alarm?

**Answer:**

A Dimension helps ensure that the alarm evaluates the metric for the intended resource, which is important when multiple Compute Instances have similar metrics.

### Q15. What is the difference between creating an alarm from a metric graph and from Alarm Definitions?

**Answer:**

Creating an alarm from an existing metric graph is quicker because OCI can populate metric details automatically. Creating it from Alarm 
Definitions provides more manual control over the namespace, metric, dimensions, interval, and statistic.

### Q16. How do you send an alarm notification through email?

**Answer:**

I configure the alarm with the **Notification** **service**, select a **Topic**, and associate an active **Email** **Subscription** with that 
Topic.

### Q17. What happens when an alarm condition is satisfied?

**Answer:**

The alarm changes state based on the configured condition. If notifications are configured, the alarm publishes a notification through the 
configured Notification Topic and subscription.



### Q18. CPU utilization is currently 85%, but the alarm is not FIRING. Why?

**Answer:**

I would check whether the alarm requires the CPU to remain above the threshold for a specific duration. For example, if the condition is CPU above 
80% for 15 minutes, a short 85% spike may not satisfy the configured evaluation period. I would also verify the metric, dimension, interval, and 
statistic.

### Q19. An alarm is FIRING but the email notification is not received. What would you check?

**Answer:**

Since the alarm is already FIRING, I would focus on the notification path. I would verify the Notification Topic, subscription status, email 
endpoint, and subscription confirmation.

Alarm → Topic → Subscription → Email

### Q20. An alarm is monitoring the wrong Compute Instance. How would you troubleshoot it?

**Answer:**

I would check the **Metric** **Dimension**, specifically the configured dimension name and value, and verify that they identify the intended 
Compute Instance.

### Q21. An alarm is triggering more frequently than expected. What would you check?

**Answer:**

I would verify the threshold, interval, statistic, and evaluation duration. A low threshold or short evaluation period can cause alerts during 
temporary performance fluctuations.

### Q22. The required metric is not available for a Compute Instance. What would you check?

**Answer:**

I would verify the compartment, namespace, resource, and metric selection. For Compute Agent-based metrics, I would also verify the relevant 
monitoring agent configuration.

### Q23. How would you troubleshoot an alarm that is not triggering?

**Answer:**

I would verify the metric, namespace, dimension, interval, statistic, threshold, and evaluation duration. I would also confirm that the alarm is 
monitoring the correct Compute Instance.

### Q24. Why is choosing the correct Statistic important?

**Answer:**

The Statistic determines how the metric data is aggregated for evaluation. I would select it based on the monitoring requirement because Mean, 
Maximum, Minimum, or Sum can produce different alarm behavior.

### Q25. How would you decide whether an alarm should use a short or long evaluation duration?

**Answer:**

I would base it on the nature of the workload and the requirement. For a condition where short spikes are acceptable, I would use a duration that 
avoids unnecessary alerts. For a sustained performance issue, I would configure an appropriate longer evaluation period.



### Q26. Scenario: Production CPU Alert Not Received

**Question:**

A production server is experiencing high CPU utilization, but the support team did not receive an alert. How would you troubleshoot?

**Answer:**

I would first verify whether the CpuUtilization metric is being collected for the correct instance. Then I would check the alarm threshold, 
interval, statistic, dimension, and evaluation duration.

If the alarm is already **FIRING**, I would move to the notification layer and check the Topic, subscription status, and email endpoint.

This helps me determine whether the issue is with metric collection, alarm evaluation, or notification delivery.

### Q27. Scenario: CPU Is High but Alarm Remains OK

**Question:**

The application team reports CPU is continuously high, but the OCI alarm remains in OK state. What would you check?

**Answer:**

I would verify that the alarm is monitoring the correct Compute Instance and metric. Then I would check the threshold, interval, statistic, dimension, and evaluation duration.

If the configured condition is CPU above 80% for 15 minutes, I would verify whether the CPU actually remained above the threshold for the required 
duration.

### Q28. Scenario: Alarm Is FIRING but No Notification

**Question:**

The alarm is clearly in FIRING state, but no email was received. What would be your troubleshooting approach?

**Answer:**

I would consider metric collection and alarm evaluation already working because the alarm is FIRING. I would therefore focus on:

1.	Notification Topic

2.	Subscription status

3.	Email endpoint

4.	Subscription confirmation

I would trace:

Alarm → Topic → Subscription → Email

### Q29. Scenario: Wrong Instance Is Being Monitored

**Question:**

You created a CPU alarm, but it is evaluating another Compute Instance. What is the likely area of investigation?

**Answer:**

I would check the Metric Dimension because the dimension identifies the specific resource associated with the metric. I would verify the 
configured dimension name and value.

### Q30. Scenario: Too Many CPU Alerts

**Question:**

A production CPU alarm is generating too many alerts even though the application is functioning normally. What would you investigate?

**Answer:**

I would review the threshold, statistic, interval, and evaluation duration. I would check whether the threshold is too low or the evaluation 
period is too short, causing temporary CPU spikes to trigger alerts.

### Q31. Scenario: Designing Monitoring for a Production Compute Instance

**Question:**

You are responsible for monitoring a production Compute Instance. How would you approach the monitoring design?

**Answer:**

I would identify the important performance indicators for the workload, such as CPU, memory, disk, and network metrics. Then I would define 
meaningful thresholds and evaluation periods to avoid unnecessary alerts.

For important conditions, I would configure alarms and connect them to OCI Notifications so the support team receives alerts.

### Q32. Scenario: Alarm Worked Earlier but Stopped Triggering

**Question:**

A CPU alarm was working earlier but has stopped triggering. How would you investigate?

**Answer:**

I would compare the current alarm configuration with the previous working configuration. I would check the metric, namespace, dimension, 
threshold, interval, statistic, evaluation duration, and notification configuration.

I would also verify that the required metric is still being collected for the intended resource.



### Q33. If CPU is above the threshold for a few seconds, will an alarm configured for 15 minutes necessarily fire?

**Answer:**

No. The configured evaluation duration must be satisfied. A short spike may not trigger an alarm configured to detect a sustained condition such 
as CPU above 80% for 15 minutes.

### Q34. If an alarm is FIRING, does that mean the notification was successfully delivered?

**Answer:**

No. FIRING indicates that the alarm condition was met. Notification delivery is a separate path involving the Notification Topic, Subscription, and endpoint.

### Q35. If the metric is available but the alarm is not triggering, where would you focus?

**Answer:**

I would focus on the alarm configuration, especially the dimension, threshold, interval, statistic, and evaluation duration.

### Q36. If the alarm is FIRING, which troubleshooting layer would you check first?

**Answer:**

I would focus on the notification layer because the metric evaluation and alarm condition have already resulted in the FIRING state.

### Q37. Why should you verify the Dimension when troubleshooting an alarm?

**Answer:**

Because the Dimension identifies the resource associated with the metric. An incorrect dimension can cause the alarm to evaluate a different 
resource than intended.

### Q38. What is your general troubleshooting flow for OCI Monitoring alarms?

**Answer:**

I troubleshoot an OCI Monitoring alarm by first verifying that the **metric** **is** **being** **collected** **for** **the** **correct** **resource**. Then I check the **metric** **dimension** **,** **threshold** **,** **interval** **,** **statistic** **,** **and** **evaluation** **duration** to confirm that the alarm condition is configured correctly.

After that, I check the **alarm** **state**. If the alarm is FIRING but the notification is not received, I move to the notification configuration and verify the **Notification** **Topic** **,** **Subscription** **,** **and** **email** **endpoint**.

```
Metric Collection
      ↓
Correct Resource / Dimension
      ↓
Threshold
      ↓
Interval
      ↓
Statistic
      ↓
Evaluation Duration
      ↓
Alarm State
      ↓
Notification Topic
      ↓
Subscription
      ↓
Email Endpoint
```

I use this flow to isolate whether the issue is with **metric** **collection** **,** **alarm** **evaluation** **,** **or** **notification** 
**delivery**.




## 14. Quick Revision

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



## 15. 30-Second Interview Answer

"I use OCI **Monitoring** to collect and evaluate performance **metrics** from compute instances. For example, I can create an **Alarm** on the 
**CpuUtilization** metric and configure a condition such as **CPU above 80% for 15 minutes.** While configuring the alarm, I verify the 
**namespace, metric, dimension, interval, and statistic** so that the correct resource is monitored. I can then configure the **Notification 
service** with a **Topic and Subscription** to send an alert. If the alert is not working, I troubleshoot from **metric collection → alarm 
condition → alarm state → notification Topic → subscription → email endpoint.**"


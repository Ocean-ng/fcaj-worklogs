---
title: "Blog 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

# Time-Based Task Automation on AWS with Amazon EventBridge Scheduler

* **Published on:** [AWS Study Group VN Facebook Group Post](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351200155644943)
* **Author:** Thuy Nga

---

In real-world projects such as sending end-of-day revenue summaries, exporting weekly database backups, revoking expired sessions, or cancelling subscriptions at renewal time, time-based task scheduling comes up constantly. Keeping an EC2 instance running 24/7 just to run `crontab` wastes idle compute budget and creates an availability risk whenever that instance fails.

**Amazon EventBridge Scheduler** solves this problem in a fully Serverless way, centrally managing everything from a few recurring jobs in a small project to millions of independent schedules with zero server maintenance.

![Time-Based Serverless Scheduling with Amazon EventBridge Scheduler, AWS Lambda, and DynamoDB](/images/3-BlogsPosted/blog5-eventbridge-scheduler.png)

### 1. Notable Capabilities of EventBridge Scheduler

* **Supports Both Recurring and Auto-Deleting One-Time Schedules:** Alongside `cron()` and `rate()` expressions, an application can use AWS Lambda to create a one-time `at(yyyy-mm-ddThh:mm:ss)` schedule for a specific event and enable `ActionAfterCompletion = DELETE` so the schedule removes itself automatically upon completion.
* **Local Timezone Support:** Lets you pick local timezones directly such as `Asia/Ho_Chi_Minh` instead of converting offsets manually to UTC.
* **Direct Integration Across 270+ AWS Services:** Beyond invoking AWS Lambda, Scheduler can call APIs directly on Amazon SNS, SQS, Step Functions, or DynamoDB `ExportTableToPointInTime`.

### 2. Reliability and Least-Privilege Access Control

* **Retry Policy & Dead-Letter Queue:** If the target Lambda function hits a transient error when the schedule fires, Scheduler retries automatically according to your policy and sends failed events to an Amazon SQS DLQ so background jobs are never silently lost.
* **Flexible Time Window:** For reports or backups that do not need to fire at the exact `00:00:00` second, enabling a flexible window such as 15 minutes spreads load evenly and avoids sudden traffic spikes on downstream DynamoDB tables or databases.
* **Least-Privilege IAM Permissions:** Each schedule uses a dedicated IAM Execution Role scoped solely to invoke the exact target Lambda ARN or resource needed.

### Project Implementation Checklist

* Enable automatic post-run deletion via `ActionAfterCompletion = DELETE` on one-time schedules to avoid leftover clutter.
* Set the exact business timezone `Asia/Ho_Chi_Minh` on daily and weekly summary schedules.
* Attach an SQS Dead-Letter Queue and monitor error alarms in CloudWatch for critical workflows such as data backups.
* Design target Lambda functions to be idempotent so retries keep data consistent without writing duplicate records.

### References

1. [Introducing Amazon EventBridge Scheduler - AWS Compute Blog](https://aws.amazon.com/blogs/compute/introducing-amazon-eventbridge-scheduler/)
2. [What is Amazon EventBridge Scheduler? - User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
3. [Managing schedule retries and dead-letter queues - EventBridge Scheduler User Guide](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-dlq.html)
4. [Identity and Access Management for Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/security-iam.html)

`#AWS` `#Serverless` `#EventBridge` `#AWSLambda`

---

### Post Screenshots on AWS Study Group VN

![Blog 5 Facebook Post Part 1 on AWS Study Group VN](/images/3-BlogsPosted/blog5-fb-post-1.jpg)

![Blog 5 Facebook Post Part 2 on AWS Study Group VN](/images/3-BlogsPosted/blog5-fb-post-2.jpg)

Notification alerts have become an inseparable part of our daily lives. From breaking news to shopping offers, events and more. There are few more notification approaches rather than only mobile push notifications. There could also be SMS and Email as well.

### Step 1. Understand the problem
Sending million of notifications is not an easy task. The things which should be clarified first are:
- What type of notifications should the system support? - push, SMS or/and Email
- Is it a real-time notification or could afford some delays? - on high workload
- What are the supported devices? - laptop/desktop, android, iOS...
- What triggers the notification event? - user logs in or scheduled job
- Should be able for the users to opt-out? - don't send notifications to those users
- How many notifications are expected to be sent per day? - 10 million mobile push, 1 million SMS messages and 5 million emails

### Step 2. Propose high level design
As a whole, most of the notification systems designs required:
- Provider - constructs the notification as including the device token and the payload data in it
- Remote, 3rd party service which propagate the notifications to the related devices
- End client, which receives the notification
#### Contact info gathering
When a user installs the app for first time, or register for first time, we need to store user contact and device info into a database.
#### Notification sending/receiving flow
- Provider1, Provider2, Provider3 - could be a microservice or a cron job, or distributed system, and it triggers the notification event.
- Cache - keep notification templates, user and device info.
- DB - store data about user, devices etc
- Message queues - buffer for high volume, each notification type is assigned for a distinct queue, which will ensure that failure in one of the 3rd party services won't affect the others.
- Workers - list of servers which pulls the notification events from the queues and sends them to the corresponding 3rd parties.
<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-init.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-init.png" />
  </a>
  (Figure 10.1 - Notification System initial design)
</p>

### Step 3. Design deep-dive
#### Reliability
- Notifications could be delayed or re-ordered, but never lost.
  - store notification data in a database log 
  - implement retry mechanism on failures
#### Use dedupe logic to reduce duplication of notifications sent to the same user
  - Generate unique key for the notification : `dedupe_key = user_id + notification_type + event_id`
  - Check a store -  if key exist - drop the message. If not - insert the key in the store with TTL (time-to-live)
  - Send the notification
  - If sending fails - remove the dedupe key from the store, so the system can retry
#### Notification templates
A template is a pre‑designed message with placeholders you can fill in. Without it the system will be slow, inconsistent and error-prone.
#### Notification settings
Used to prevent spam and respect user privacy. Before sending any notification, the system check if the user is opted-in for the specified channel.
#### Rate limiting
To prevent sending too many notifications, we can rule for example no more than 3 push notifications per hour or 1 email per day or 5 SMS per week.
#### Retry mechanism
When using 3rd party services, network issues and downtime could be a major problem. When the 3rd party fails to send, the notification is added back to the queue.
#### Security
To ensure that only verified clients can send push notifications, the use of app key and secret is unavoidable
#### Monitoring
If the total number of queued notifications is too large, this might mean that the workers doesn't process the events fast enough - means we should add more workers.
#### Event tracking
Metrics such as click rate and engagement are required for understanding customer behavior. In most cases analytics service is need to be integrated alongside the notification system.

<p align="center">
  <a href="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-final.png">
    <img src="https://raw.githubusercontent.com/BaiGanio/SDI/master/images/notification-system-final.png" />
  </a>
  (Figure 10.1 - Notification System with additional components)
</p>

### Step 4. Wrap up
In this chapter we saw several notification formats like mobile push notifications, SMS messages and emails. Also, we saw several techniques to decouple the system components like message queues. Besides, we comfort important components like reliability, security, monitoring, rate limiting etc. And most importantly, now we know how to spam users each way ;/
# AWS Automated Incident Response System

This project demonstrates an automated incident response system using AWS services. It detects when a CloudWatch alarm changes state (e.g., high CPU usage on an EC2 instance) and automatically sends an email notification via SNS using a Lambda function.

---

## 🏗 Architecture

The system uses the following AWS services:

1. **CloudWatch Alarm** – Monitors EC2 instance metrics (like CPU utilization).  
2. **EventBridge Rule** – Listens for CloudWatch alarm state changes and triggers the Lambda function.  
3. **AWS Lambda** – Executes the automation code to send notifications.  
4. **SNS Topic** – Sends email notifications to subscribed recipients.


---

## ⚙️ How It Works

1. **CloudWatch Alarm** is created to monitor an EC2 instance metric (e.g., CPU > 0.1%).  
2. When the alarm enters the **ALARM** state, **EventBridge** triggers the Lambda function.  
3. **Lambda function** uses the SNS topic ARN to publish a message.  
4. The subscribed email receives a notification about the incident.

---

## 📂 Project Contents

- `lambda_function.py` – Lambda code that publishes to SNS.  
- `screenshots/` – Screenshots of CloudWatch alarms and email notifications.  
- `README.md` – Project overview and instructions.  
- `test-event.json` – Sample test event for Lambda.  

---

## 📝 How to Deploy

1. Create an **SNS topic** and subscribe your email. Confirm the subscription.  
2. Deploy the Lambda function using `lambda_function.py`.  
3. Create a **CloudWatch alarm** for your EC2 instance or metric.  
4. Set up an **EventBridge rule** to trigger the Lambda function on alarm state changes.  
5. Test the system by forcing a metric breach or using a test event in Lambda.

---



---


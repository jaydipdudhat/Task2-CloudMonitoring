# Task 2 – Cloud Monitoring & Alerts (AWS CloudWatch)

## 📌 Objective
Set up monitoring and alerts for a cloud-based application using **AWS CloudWatch**.

## 🚀 Steps Followed
1. Launched an **EC2 Instance** for monitoring.
2. Opened **CloudWatch** → Navigated to **Metrics**.
3. Created a **Dashboard** showing CPU utilization.
4. Configured an **Alarm**:
   - Metric: CPU Utilization
   - Threshold: >70% for 5 minutes
   - Action: Send notification via SNS Email.
5. Subscribed email to SNS topic and verified alerts.

## 📷 Screenshots
- CloudWatch Dashboard → ![Dashboard](./screenshots/dashboard.png)  
- Alarm Configuration → ![Alarm](./screenshots/alarm.png)

## ✅ Outcome
- CloudWatch dashboard successfully monitored EC2 instance.
- Alerts configured to notify via email when CPU crosses threshold.

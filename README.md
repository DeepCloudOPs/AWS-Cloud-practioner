# AWS-Cloud-practioner
# AWS-Hosted Cloud & DevOps Portfolio

An automated, secure, and highly available static portfolio website built entirely on Amazon Web Services (AWS). This project demonstrates cloud infrastructure best practices including object versioning, proactive resource monitoring, budget guardrails, and industry-standard security compliance.

## 🚀 Architecture Overview

The system architecture showcases a secure static hosting pattern utilizing the following AWS services:

* **Storage & Hosting:** Amazon S3 (Simple Storage Service) configured for static website hosting with object versioning enabled to prevent accidental overwrites or data loss.
* **Monitoring & Observability:** Amazon CloudWatch metrics dashboard tracking operational health alongside customized CloudWatch alarms monitoring bucket byte size.
* **Security & Identity:** Dedicated Identity and Access Management (IAM) administrative accounts enforced with Multi-Factor Authentication (MFA), verified against AWS Trusted Advisor core compliance checks.
* **Governance & Alerts:** AWS Budgets configured with real-time proactive notification thresholds synced to Amazon SNS (Simple Notification Service) for cost management optimization.
* **Auditability:** AWS CloudTrail monitoring continuously logging system and management events across the entire infrastructure footprint.

---

## 🛠️ Infrastructure Technical Core

### 1. Storage Configuration (Amazon S3)
* **Bucket Name:** `portfolio-dipanshu-2026`
* **Region:** US East (N. Virginia) `us-east-1`
* **Data Integrity:** Object Versioning is explicitly **Enabled** to allow recovery from unintended user or application errors.

### 2. Observability Setup (CloudWatch & SNS)
* **Custom Metrics Dashboard:** `portfolio-dashboard` actively graphing `BucketSizeBytes` storage consumption trends.
* **Alarms:** Configured `portfolio-size-alarm` to trigger defensive actions when sizing metrics stray from historical norms.
* **Notification Engine:** Amazon SNS topic `portfolio-alerts` mapped to an verified operational email subscriber pool for instantaneous alert dispatches.

### 3. Identity and Governance Safeguards
* **Admin Principle:** Decoupled `portfolio-admin` account isolating explicit operational responsibilities.
* **MFA Mandate:** Strict Virtual Multi-Factor Authentication enforced for administrative console access.
* **Cost Containment:** Dual tier zero-spend and monthly buffer thresholds configured within AWS Budgets to intercept unexpected billing runaway conditions.

---

## 📂 Project Structure

```text
├── index.html          # Core portfolio webpage interface
├── assets/             # Images, styling frameworks, and visual media 
├── documentation/      # Architectural review screenshots and project proof logs
└── README.md           # Structural documentation guide

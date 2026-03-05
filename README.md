# 🎣 Corporate Phishing Simulation & Security Awareness (Internee.pk - Assignment 7)

## 📌 Objective
The objective of this project was to architect and execute a controlled phishing simulation to test employee security awareness. The campaign was designed to evaluate the organization's vulnerability to credential harvesting attacks and to generate actionable metrics for a Security Awareness Report.

## 🛠️ Tools & Infrastructure
* **Operating System:** Kali Linux
* **Simulation Framework:** GoPhish (Open-Source Phishing Toolkit)
* **Mail Server Setup:** Mailtrap (Local SMTP Sandbox for safe execution)
* **Web Technologies:** Custom HTML/CSS (Cloned Employee Portal)

## 🎯 Target Environment & Scenario
* **Scenario:** "Suspicious Login Detected" alert requiring immediate employee action.
* **Target:** Simulated Internee.pk employee accounts (`admin@internee.pk`).
* *Engagement Note:* To adhere strictly to rules of engagement and ensure zero risk to actual corporate infrastructure, this simulation was executed within a controlled, sandboxed local environment using Mailtrap's SMTP trap and localized hosting (`127.0.0.1`).

---

## 🔍 Campaign Execution & Evidence

### 1. Campaign Architecture & Configuration
The campaign was structured using four core pillars: a custom Sending Profile (spoofing the IT department), an imported target group, a custom HTML email lure, and a cloned credential-harvesting landing page.
**Configuration Evidence:**
![Campaign Configuration](Campaign_Configuration.png)

### 2. Email Delivery & The Lure
The phishing email successfully bypassed local filters. The lure utilized a false sense of urgency (a standard social engineering tactic) to manipulate the target into clicking the malicious link.
**Delivery Evidence:**
![Phishing Email Delivery](Phishing_Email_Delivery.png)

### 3. Attack Analytics & Dashboard
The campaign yielded a 100% engagement rate on the test targets. The GoPhish dashboard successfully tracked the complete attack lifecycle: Email Sent $\rightarrow$ Email Opened $\rightarrow$ Link Clicked $\rightarrow$ Data Submitted.
**Dashboard Metrics:**
![Campaign Dashboard](Campaign_Dashboard.png)

### 4. Credential Harvesting & Timeline Analysis
Upon clicking the link, the target was directed to a custom-built "Internee.pk Employee Portal" where dummy credentials (`12345678`) were successfully captured by the framework.
**Capture Timeline:**
![Data Capture Timeline](Data_Capture_Timeline.png)

---
*This security simulation was completed as part of a Cyber Security virtual internship.*

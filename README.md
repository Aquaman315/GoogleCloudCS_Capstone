# GoogleCloudCS_Capstone
This project was completed as part of the Google Cloud Cybersecurity Professional Certificate. The objective was to design and secure a cloud-based environment within Google Cloud Platform (GCP) while applying core cybersecurity principles including IAM control, network security, monitoring, and incident response.
🎯 Project Objectives

Build and secure a cloud environment following GCP best practices.

Implement identity and access management using least privilege.

Monitor and detect suspicious activity using Google Cloud’s security tools.

Demonstrate an incident response workflow within the cloud environment.

🧰 Tools & Technologies
Category	Tools / Services
Cloud Platform	Google Cloud Platform (GCP)
Security Services	IAM, Cloud Logging, Cloud Monitoring, Security Command Center
Network Configuration	VPC, Firewall Rules, Cloud Router
Monitoring & Analysis	Chronicle SIEM / Cloud Logging / Security Command Center
Scripting / Automation	Bash / Python (if applicable)
Other Tools	Wireshark, Nmap, draw.io for diagrams
🏗️ Project Implementation
1️⃣ Environment Setup

Created a secure Virtual Private Cloud (VPC) with subnets for public and private access.

Configured IAM roles and service accounts with least privilege access.

Enabled logging and monitoring at both project and network levels.

2️⃣ Security Hardening

Applied firewall rules to restrict inbound/outbound traffic.

Enabled Security Command Center for threat detection.

Configured audit logs for all admin activity.

3️⃣ Incident Simulation

Simulated unauthorized login or suspicious traffic event.

Used Cloud Logging / SIEM to detect, analyze, and respond.

Documented the steps of the incident response workflow (detect → analyze → contain → recover).

📊 Results & Findings

Strengthened access control using principle of least privilege.

Detected simulated attacks using native GCP tools.

Improved visibility into user activity and potential misconfigurations.

Developed a repeatable process for cloud security monitoring and incident handling.

💡 Lessons Learned

Importance of consistent logging and monitoring in a cloud environment.

How IAM misconfigurations can lead to privilege escalation.

Best practices for network segmentation and firewall management.

Improved understanding of GCP’s shared responsibility model.

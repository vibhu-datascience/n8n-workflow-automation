# E-commerce Complaint Management Automation

**An automated customer complaint management and SLA escalation system built using n8n, Google Forms, Google Sheets, and Gmail.**

---

## 1. Project Overview

This project automates the customer complaint management process for an e-commerce business using workflow automation.

The system captures customer complaints, categorizes them, assigns priority levels, routes them to relevant departments, sends acknowledgement emails, and monitors Service Level Agreement (SLA) deadlines.

The objective is to reduce manual work, improve complaint tracking, and ensure timely escalation of unresolved complaints.

## 2. Business Problem

Manual complaint management can create several operational challenges:

- Delayed responses to customer complaints.
- Lack of centralized complaint tracking.
- Difficulty identifying high-priority complaints.
- Missed SLA deadlines.
- Repetitive manual follow-ups and escalations.

## 3. Proposed Solution

The project consists of two n8n workflows that automate the complaint management lifecycle.

### Workflow 1: Complaint Intake & Routing

**Purpose:** Automate complaint registration, classification, routing, and customer communication.

**Process:**

1. Customer submits a complaint through Google Forms.
2. Google Sheets Trigger detects the newly submitted complaint.
3. A JavaScript Code node processes complaint information.
4. Complaint category, priority, and responsible department are assigned.
5. Complaint details are stored in Google Sheets.
6. Customer receives an acknowledgement email.
7. High-priority complaints trigger an additional escalation email.

### Workflow 2: SLA Monitoring & Escalation

**Purpose:** Monitor unresolved complaints and identify SLA breaches automatically.

**Process:**

1. Schedule Trigger runs the workflow periodically.
2. Complaint records are retrieved from Google Sheets.
3. The workflow filters complaints with Open status.
4. SLA deadlines are compared against the current date and time.
5. Overdue complaints trigger escalation emails.
6. The `Escalation Sent` field is updated to prevent repeated notifications.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Forms | Complaint submission |
| Google Sheets | Complaint database and tracking |
| Gmail | Customer notifications and escalation |
| JavaScript | Data processing and business rules |

## 5. Business Rules

- Complaints are categorized according to complaint details.
- Priority is assigned using predefined business rules.
- Complaints are routed to the relevant department.
- Customers receive acknowledgement emails after complaint registration.
- High-priority complaints trigger escalation notifications.
- Only unresolved complaints are considered for SLA monitoring.
- An escalation notification is sent when the SLA deadline has passed.
- The escalation status is updated to avoid repeated alerts.

## 6. Key Business Benefits

- Reduces manual complaint handling.
- Improves operational efficiency.
- Enables centralized complaint tracking.
- Supports priority-based complaint management.
- Improves visibility into overdue complaints.
- Helps teams respond to SLA breaches on time.

## 7. Repository Structure

```text
n8n-workflow-automation/
│
├── workflow-1-complaint-intake.json
├── workflow-2-sla-monitoring.json
└── README.md

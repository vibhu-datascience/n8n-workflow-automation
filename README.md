
# E-commerce Complaint Management Automation

An automated customer complaint management and SLA escalation system built using **n8n, Google Forms, Google Sheets, Gmail, and JavaScript**.

The project automates complaint intake, classification, priority assignment, department routing, customer acknowledgements, and escalation of overdue complaints.

---

## 1. Project Overview

Customer complaint management is an important business process for e-commerce companies. Delayed responses, missed follow-ups, and lack of visibility into unresolved complaints can negatively affect customer satisfaction.

This project demonstrates how workflow automation can streamline the complaint management lifecycle and improve operational efficiency.

The solution consists of two separate n8n workflows:

1. Complaint Intake & Routing
2. SLA Monitoring & Escalation

---

## 2. Business Problem

Manual complaint management can lead to:

- Delayed responses to customer complaints.
- Inconsistent complaint prioritization.
- Lack of visibility into complaint status.
- Difficulty tracking unresolved complaints.
- Missed SLA deadlines.
- Repetitive manual follow-ups and escalations.

The objective is to automate these activities and create a structured complaint tracking process.

---

## 3. Solution Architecture

The system uses two interconnected business automation workflows.

### Workflow 1: Complaint Intake & Routing

This workflow handles incoming customer complaints.

**Process:**

1. Customer submits a complaint through Google Forms.
2. The response is recorded in Google Sheets.
3. An n8n Google Sheets Trigger detects the newly added row.
4. A JavaScript Code node processes the complaint details.
5. The complaint is categorized and assigned a priority.
6. The complaint is routed to the appropriate department.
7. The complaint record is stored in the tracking sheet.
8. A customer acknowledgement email is sent through Gmail.
9. High-priority complaints trigger an additional escalation notification.

### Workflow 2: SLA Monitoring & Escalation

This workflow monitors unresolved complaints and identifies overdue cases.

**Process:**

1. Schedule Trigger starts the workflow periodically.
2. Google Sheets retrieves complaint records.
3. An IF node filters complaints with Open status.
4. Another IF node compares the SLA Deadline with the current time.
5. If the deadline has passed, an escalation email is sent.
6. Google Sheets updates the Escalation Sent field to Yes.
7. The workflow uses this field to prevent repeated escalation notifications for the same tracked record.

---

## 4. Key Features

- Automated complaint intake.
- Rule-based complaint categorization.
- Priority assignment.
- Department-based complaint routing.
- Centralized complaint tracking using Google Sheets.
- Automated customer acknowledgement emails.
- High-priority complaint notifications.
- Periodic SLA monitoring.
- Automatic identification of overdue complaints.
- Email-based SLA escalation.
- Escalation tracking to reduce duplicate notifications.

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Forms | Customer complaint intake |
| Google Sheets | Complaint tracking and data storage |
| Gmail | Customer notifications and escalation emails |
| JavaScript | Complaint processing and business rules |

---

## 6. Complaint Tracking Structure

The Google Sheets tracker maintains the following information:

| Field | Description |
|---|---|
| Timestamp | Complaint submission timestamp |
| Customer Name | Customer's name |
| Customer Email | Customer's email address |
| Order ID | Unique order reference |
| Complaint Description | Details of the complaint |
| Order Date | Original order date |
| Complaint Category | Assigned complaint category |
| Priority | Assigned complaint priority |
| Assigned Department | Responsible department |
| Complaint Status | Current complaint status |
| SLA Deadline | Target resolution deadline |
| Escalation Sent | Tracks whether escalation was sent |

---

## 7. Business Benefits

- Reduces repetitive manual complaint handling.
- Improves complaint tracking and visibility.
- Enables structured priority-based routing.
- Improves customer communication through automated acknowledgements.
- Helps identify overdue complaints.
- Supports timely escalation of unresolved cases.
- Provides a more organized complaint management process.

---

## 8. Repository Structure

```text
n8n-workflow-automation/
│
├── README.md
│
├── workflow-1-complaint-intake.json
│
├── workflow-2-sla-monitoring.json
│
└── screenshots/
    ├── workflow-1-complaint-intake.png
    ├── workflow-2-sla-monitoring.png
    ├── google-sheet-tracker.png
    └── escalation-email.png
```

---

## 9. Testing & Validation

The workflows were implemented and tested using sample complaint records.

Testing included:

- Submitting a customer complaint through Google Forms.
- Verifying that complaint details were captured in Google Sheets.
- Checking complaint categorization and priority assignment.
- Validating department routing.
- Verifying customer acknowledgement emails.
- Testing high-priority complaint notifications.
- Testing overdue complaint identification.
- Verifying SLA escalation emails.
- Checking that the Escalation Sent field is updated after escalation.

The workflows were published after implementation and testing.

---

## 10. Workflow Screenshots

### Workflow 1: Complaint Intake & Routing

![Complaint Intake Workflow](screenshots/workflow-1-complaint-intake.png)

### Workflow 2: SLA Monitoring & Escalation

![SLA Monitoring Workflow](screenshots/workflow-2-sla-monitoring.png)

### Google Sheets Complaint Tracker

![Complaint Tracker](screenshots/google-sheet-tracker.png)

### SLA Escalation Email

![SLA Escalation Email](screenshots/escalation-email.png)

---

## 11. Setup & Configuration

To run these workflows in another n8n environment:

1. Install or access an n8n instance.
2. Import the workflow JSON files from this repository.
3. Configure Google Sheets credentials.
4. Configure Gmail credentials.
5. Connect the appropriate Google Spreadsheet and worksheet.
6. Verify the Google Forms response integration.
7. Review the workflow expressions and business rules.
8. Configure the Schedule Trigger and timezone.
9. Test both workflows using sample complaint records.
10. Publish the workflows after successful validation.

**Important:** Exported n8n workflow JSON files do not include authentication credentials. Credentials must be configured separately after importing.

---

## 12. Important Notes & Limitations

- This project uses rule-based complaint categorization and priority assignment.
- Google Sheets is used as the central complaint tracking system.
- Gmail is used for customer communication and escalation notifications.
- The SLA monitoring workflow depends on the configured schedule and valid SLA Deadline values.
- Order IDs should be unique to ensure that row updates target the intended complaint record.
- The project was tested with sample data and is intended as a portfolio demonstration, not a production-ready enterprise deployment.
- Production deployment would require additional security, access control, error handling, monitoring, and data validation.

---

## 13. Project Status

**Status: Implemented and tested with sample data.**

The repository contains both n8n workflow exports and project documentation.

---

## 14. Author

**Vibhu Yadav**

Business Analyst | Data Analytics | Workflow Automation

GitHub: [vibhu-datascience](https://github.com/vibhu-datascience)

---

*This project was developed as a practical demonstration of business process automation, workflow design, operational tracking, and SLA management.*

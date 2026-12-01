E-commerce Complaint Management Automation

Project Overview

An automated complaint management solution built using n8n, Google Forms, Google Sheets, and Gmail. The system helps manage customer complaints, assign priorities, route complaints to departments, acknowledge customers, and escalate SLA breaches.

Business Problem

Manual complaint handling can cause delayed responses, missed escalations, and poor visibility into unresolved complaints.

Solution

Two n8n workflows automate the complaint lifecycle.

Workflow 1: Complaint Intake & Routing

* Captures complaints through Google Sheets Trigger.
* Processes complaint details using a Code node.
* Categorizes complaints and assigns priority.
* Routes complaints to the appropriate department.
* Stores complaint records in Google Sheets.
* Sends customer acknowledgement emails.
* Sends alerts for high-priority complaints.

Workflow 2: SLA Monitoring

* Runs periodically using Schedule Trigger.
* Retrieves complaint records from Google Sheets.
* Filters unresolved complaints.
* Checks whether the SLA deadline has passed.
* Sends escalation emails for overdue complaints.
* Updates the Escalation Sent field to avoid repeated alerts.

Technology Stack

* n8n – Workflow automation
* Google Forms – Complaint intake
* Google Sheets – Complaint tracking and storage
* Gmail – Customer notifications and escalation
* JavaScript – Data processing in Code node

Business Benefits

* Reduces manual complaint handling.
* Improves complaint visibility and tracking.
* Supports priority-based routing.
* Helps identify overdue complaints.
* Reduces the risk of repeated escalation notifications.

Repository Structure

* workflow-1-complaint-intake.json – Complaint intake and routing workflow
* workflow-2-sla-monitoring.json – SLA monitoring workflow

Testing

Workflows were tested using sample complaint records, including high-priority and overdue complaints.

Project Status

Implemented and tested with sample data.

Important Note

Exported workflow files do not include authentication credentials. Google Sheets and Gmail credentials must be configured separately when importing the workflows.

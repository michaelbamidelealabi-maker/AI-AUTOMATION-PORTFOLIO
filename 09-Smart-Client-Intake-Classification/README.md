Project 9: Smart Client Intake & Qualification System

Project Overview

This project is an AI-powered client intake and qualification system built using n8n, an AI Agent, Airtable, Telegram, and email automation.

The system automates the client enquiry process, from capturing incoming requests to analysing lead quality, making qualification decisions, sending personalised responses, and managing follow-up communication.

It was designed to help businesses prioritise valuable opportunities, reduce manual lead screening, and improve response times.

Project Objectives

- Automate client enquiry collection.
- Analyse and classify incoming leads using an AI Agent.
- Categorise leads as HIGH, MEDIUM, or LOW.
- Apply automated acceptance, further qualification, or rejection decisions.
- Store structured client information in Airtable.
- Send real-time Telegram notifications.
- Generate personalised email responses.
- Monitor client engagement.
- Automate follow-up communication after 24 hours when there is no response.

Workflow Architecture

1. Client Intake

Trigger: Webhook

Captures incoming client enquiries submitted through a form and passes the information into the n8n workflow.

2. AI-Powered Lead Qualification

The AI Agent analyses the submitted information and classifies each lead into one of three categories:

- HIGH: High-value opportunities requiring immediate attention.
- MEDIUM: Potential opportunities requiring further qualification.
- LOW: Requests that do not meet the qualification criteria.

3. Automated Decision Logic

The workflow uses conditional decision-making to determine how each lead should be handled.

- HIGH leads receive priority attention.
- MEDIUM leads are directed for further qualification.
- LOW leads receive a polite rejection response.

4. Telegram Notifications

Telegram sends real-time alerts to provide visibility into incoming leads and qualification outcomes.

5. Airtable Database Integration

Qualified lead information is stored in Airtable in a structured format, supporting organised lead management and tracking.

6. Personalised Email Responses

The system sends customised email responses based on the lead's classification and qualification outcome.

7. Automated 24-Hour Follow-Up

The workflow monitors client engagement and waits 24 hours.

If a client has not responded, the system automatically initiates a follow-up message.

Technologies Used

- n8n: Workflow automation and orchestration.
- AI Agent: Intelligent lead analysis and classification.
- Webhook: Client enquiry capture.
- Airtable: Structured lead database.
- Telegram: Real-time notifications.
- Email Integration: Personalised responses and follow-ups.

Key Features

- Automated client intake.
- AI-powered lead qualification.
- HIGH, MEDIUM, and LOW lead classification.
- Automated acceptance and rejection decisions.
- Real-time Telegram notifications.
- Centralised Airtable lead management.
- Personalised email communication.
- Client engagement monitoring.
- Automated 24-hour follow-ups.

Business Value

This system demonstrates how AI-powered automation can improve client acquisition and lead management.

By automatically evaluating incoming enquiries, businesses can prioritise high-value opportunities, reduce manual screening, respond faster, and maintain consistent follow-up communication.

The decision-making layer helps ensure that different lead categories receive appropriate attention instead of treating every enquiry the same way.

**Project Demonstration**

**Watch the full project demonstration:**

**"Watch the Smart Client Intake & Qualification System on Loom"** (https://www.loom.com/share/cc77a2864401418ea0b013c9d37cbdc7)

Project Evidence

Screenshots of the n8n workflow, AI Agent configuration, Airtable integration, and automated communication processes are available in the "screenshots" folder.

Project Status

Developed: An AI-powered client intake and qualification system with automated lead classification, personalised responses, and follow-up management.

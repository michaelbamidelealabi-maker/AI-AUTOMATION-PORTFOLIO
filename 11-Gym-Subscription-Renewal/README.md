Gym Subscription Renewal Automation

Project Overview

This project is an automated gym subscription management and renewal system built with n8n as part of a practical training assignment during my AI automation studies at TS Academy.

The system automates subscription expiry reminders, customer renewals, Airtable record updates, and email confirmations.

Project Objectives

- Identify subscriptions approaching their expiry dates.
- Send renewal reminders three days before expiry.
- Allow customers to submit renewal details through a form.
- Retrieve existing customer records from Airtable.
- Update subscription information and expiry dates automatically.
- Send email confirmations after successful renewal processing.

Workflow Architecture

The automation consists of two main processes.

1. Subscription Expiry Reminder

1. A Schedule Trigger runs the workflow periodically.
2. The workflow checks customer subscription records in Airtable.
3. It identifies subscriptions due to expire in three days.
4. An automated reminder is sent to the affected customers with a renewal link.

2. Subscription Renewal Processing

1. The customer opens the renewal link and submits the renewal form through a webhook.
2. The customer selects the renewal date and subscription duration.
3. After payment, the renewal information enters the n8n workflow.
4. Airtable searches for the customer's existing record.
5. Edit Fields nodes process and update the subscription information.
6. The new expiry date is calculated using the existing expiry date, preserving any remaining subscription period when the customer renews early.
7. A Wait node introduces a short delay of approximately 10–20 minutes.
8. Gmail sends the customer a confirmation email notifying them that their subscription renewal has been processed successfully.

Tools and Technologies

- n8n: Workflow automation and orchestration.
- Webhook: Receives customer renewal form submissions.
- Schedule Trigger: Checks subscription expiry dates.
- Airtable: Stores and updates customer subscription records.
- Edit Fields: Processes and updates customer information.
- Wait Node: Introduces a controlled delay before confirmation.
- Gmail: Sends subscription renewal confirmation emails.

Key Features

- Automated three-day subscription expiry reminders.
- Customer self-service renewal form.
- Automated customer record retrieval.
- Subscription duration and expiry-date calculations.
- Airtable record updates.
- Automated Gmail renewal confirmations.
- Reduced manual subscription administration.

Business Value

This automation demonstrates how businesses can reduce repetitive administrative tasks, improve subscription management, and provide timely communication to customers.

It also helps prevent customers from losing unused subscription time when they renew before their current subscription expires.

Training Assignment

This project was completed as a practical assignment during my AI automation training at TS Academy. It demonstrates my hands-on experience designing and building automated business workflows with n8n and connected applications.

**Project Demonstration**

**Loom video demonstration:** https://loom.com/share/1eb57d50a64c43e4ba4f64a59a0beb8d

**Workflow screenshots are included in the project's screenshots folder.**

Project Status

Training assignment completed. Loom demonstration and screenshots provide supporting evidence of the workflow.

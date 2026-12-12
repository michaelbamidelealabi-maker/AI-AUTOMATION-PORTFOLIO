Project 8: End-to-End AI Email Assistant – Reply, Follow-Up & Tracking

Project Overview

This project is an end-to-end AI-powered email automation system built using n8n, OpenAI, Gmail, and Airtable.

The system automates email communication by reading incoming messages, understanding their intent, generating personalised replies, tracking conversations, and sending follow-up emails when customers do not respond.

It also detects customer replies and automatically stops further follow-ups, allowing the system to manage ongoing email conversations more intelligently.

Project Objectives

- Automate incoming email processing.
- Identify new and returning email contacts.
- Understand the intent of sales-focused messages using AI.
- Generate personalised email responses.
- Store and track email conversations in Airtable.
- Send automated follow-up emails.
- Detect customer replies.
- Stop follow-ups automatically when a customer responds.
- Maintain structured records of email interactions.

System Architecture

The solution consists of three interconnected automation workflows.

1. Main Email Automation Workflow

Trigger: Gmail Trigger

This workflow handles incoming emails and generates automated responses.

Key operations:

- Detects new incoming emails.
- Checks whether the sender is new or returning.
- Uses OpenAI to understand the email's intent.
- Generates a relevant, human-like response.
- Sends the reply through Gmail.
- Stores the email conversation and AI-generated response in Airtable.

2. Automated Follow-Up Workflow

Trigger: Schedule Trigger

This workflow manages follow-up communication with customers who have not responded.

Key operations:

- Runs automatically on a daily schedule.
- Checks Airtable for contacts awaiting a response.
- Identifies customers eligible for follow-up.
- Generates and sends follow-up emails.
- Tracks the number of follow-ups sent.
- Updates follow-up records.

3. Customer Reply Detection Workflow

Trigger: Gmail Trigger

This workflow monitors incoming customer responses.

Key operations:

- Detects when a customer replies.
- Identifies the relevant conversation.
- Updates the customer's response status in Airtable.
- Stops further automated follow-ups once a response is received.

Airtable CRM Tracking

Airtable serves as the central database for managing email conversations.

The system tracks:

- Customer email address.
- Original customer message.
- AI-generated replies.
- Follow-up status (true/false).
- Customer response status.
- Follow-up count.

This provides a structured record of customer communication and follow-up activities.

Technologies Used

- n8n: Workflow automation and orchestration.
- OpenAI: AI-powered email understanding and response generation.
- Gmail: Incoming email monitoring and outgoing email communication.
- Airtable: Conversation tracking and follow-up management.
- Schedule Trigger: Automated daily follow-up execution.

Key Features

- Automated email reading and processing.
- AI-powered intent recognition.
- Personalised email response generation.
- New and returning sender identification.
- Automated email follow-ups.
- Customer response detection.
- Automatic follow-up cancellation.
- Centralised email conversation tracking.
- Follow-up activity monitoring.

Business Value

This system demonstrates how AI and automation can improve business email management.

It reduces repetitive communication tasks, helps businesses respond to enquiries faster, maintains organised customer records, and ensures that unanswered emails receive timely follow-ups.

The automatic follow-up cancellation feature also prevents unnecessary messages from being sent after a customer has responded.

**Project Demonstration**

**Watch the full project demonstration:**

**"Watch the AI Email Assistant on Loom"** (https://www.loom.com/share/462b35671beb4519aec771afa6c2861d)

Project Evidence

Screenshots of the three automation workflows, configurations, and Airtable integration are available in the "screenshots" folder.

Project Status

Developed: An end-to-end AI email automation system incorporating automated replies, follow-ups, conversation tracking, and customer response detection.

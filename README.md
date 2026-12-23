WhatsApp Customer Support Automation System

Project Overview

An AI-powered WhatsApp customer support automation system built with n8n, Twilio, Pinecone, Telegram and Google Sheets. The system helps businesses automate customer enquiries, provide knowledge-based responses and escalate conversations to human support when necessary.

Problem It Solves

Businesses often spend considerable time responding to repeated customer enquiries. This system reduces manual workload by automating common customer interactions while allowing human staff to intervene when required.

Tools and Technologies

- n8n – Workflow automation and orchestration
- Twilio – WhatsApp messaging integration
- OpenAI – AI-powered customer response generation
- Pinecone – Vector database for knowledge retrieval
- Telegram – Human support notifications and escalation
- Google Sheets – Customer interaction logging

Key Features

- AI-powered responses to customer enquiries.
- Knowledge-base-driven information retrieval.
- Business-hours logic for handling customer messages.
- Human escalation through Telegram.
- Two-way communication between customers and business owners.
- Google Sheets integration for interaction records.
- Notifications for customer and owner responses.

Workflow Summary

1. A customer sends a message through WhatsApp.
2. Twilio receives the message and passes it to the n8n workflow.
3. The AI agent processes the enquiry using the available knowledge base.
4. The system sends an automated response to the customer.
5. Where human intervention is required, the conversation is escalated through Telegram.
6. Customer interactions and relevant responses are recorded in Google Sheets.

Project Objective

To improve customer support efficiency, reduce repetitive manual tasks and provide businesses with a structured way to manage customer enquiries.

Developer

**Emmanuel Chibuike Duru**
Junior AI Automation Developer
## Project Architecture

The system connects multiple services through n8n:

- *Twilio:* Receives incoming WhatsApp messages.
- *n8n:* Coordinates the automation workflow and processes customer messages.
- *AI Agent:* Understands customer enquiries and generates responses.
- *Pinecone:* Retrieves relevant information from the knowledge base.
- *Telegram:* Enables human support escalation and owner notifications.
- *Google Sheets:* Stores customer interaction records.
## Workflow Screenshot

![WhatsApp Customer Support Automation Workflow](whatsapp-customer-support-workflow.png.png)

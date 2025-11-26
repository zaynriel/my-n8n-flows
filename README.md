📚 ScholarIQ – WhatsApp Scholarship Matching & Payment Assistant (n8n Workflow)

This repository contains the n8n automation workflow for ScholarIQ, an AI-powered WhatsApp assistant designed to help users discover scholarship opportunities, save their preferences, and optionally unlock premium results via Paystack payment.

The flow integrates WhatsApp, OpenAI, Google Sheets, HTTP API calls, and a conversational memory module to deliver a complete scholarship-matching experience inside WhatsApp.

🚀 Features
✅ 1. WhatsApp Chatbot Interface

Uses the WhatsApp Message Received and Send WhatsApp Response nodes to interact with users in real time.

✅ 2. AI-Powered Conversation (OpenAI)

An intelligent agent (ScholarIQ AI Agent) collects the user’s:

Level of study (Undergraduate, Master’s, PhD)

Field or course of study

Preferred country

The assistant asks questions one-by-one, stores answers, and never repeats previously provided information.

✅ 3. Persistent Conversation Memory

A Conversation Memory node ensures each WhatsApp user has a unique saved session linked by their phone number:

{{ $json.messages[0].from }}


This allows ScholarIQ to remember:

User parameters

Payment status

Previous interactions

✅ 4. Google Sheets Integration

After collecting the required parameters, the workflow:

Saves user data

Stores payment status

Logs timestamp and phone number

This enables analytics, tracking, and history.

✅ 5. Scholarship Retrieval API

The workflow includes an HTTP Request Tool for retrieving scholarships based on:

Level

Course

Country

Tier (free or paid)

Free tier: 2 scholarships
Premium tier: 6 additional scholarships

✅ 6. Paystack Payment Integration

When a user opts for premium access, the workflow:

Collects their email

Generates a Paystack payment link

Sends it back to the user

Continues after payment verification (manual or API-based depending on your setup)

✅ 7. WhatsApp-Optimized Response Formatting

Scholarship results are delivered in a compact, clean WhatsApp-friendly format:

📚 **Scholarship Name**
🔗 Apply: URL
📅 Deadline: Date
ℹ️ Brief description

🧩 Workflow Overview
WhatsApp Trigger
   ↓
Workflow Configuration (Set global values)
   ↓
ScholarIQ AI Agent (core logic)
   ↳ OpenAI Chat Model (LLM)
   ↳ Conversation Memory
   ↳ Google Sheets Tool – Save User Data
   ↳ HTTP Request Tool – Fetch Scholarships
   ↳ HTTP Request Tool – Generate Paystack Link
   ↓
Send WhatsApp Response

🔍 Node-by-Node Explanation
1. WhatsApp Message Received

Triggers when a user sends a message via WhatsApp Cloud API.

Extracts:

User phone number

User message text

Metadata

2. Workflow Configuration (Set Node)

Defines constants accessible inside the workflow:

freeScholarshipCount = 2

paidScholarshipCount = 6

paymentAmount = 1500

currency = "NGN"

3. Conversation Memory

Stores chat context per user using:

{{ $json.messages[0].from }}


This ensures multi-message flows work smoothly.

4. ScholarIQ AI Agent

The brain of the system.
Handles:

Collecting missing parameters

Validating responses

Calling Sheets, Scholarship API, Paystack tools

Generating user-friendly WhatsApp responses

5. OpenAI Chat Model

Model used: gpt-4o-mini
Powers natural conversation, reasoning, and decision-making.

6. Google Sheets Tool – Save User Data

Writes:

Phone

Level

Course

Country

Payment status

Timestamp

7. HTTP Request Tool – Fetch Scholarships

Queries a scholarship API endpoint using user parameters.

8. Paystack Payment Tool

Generates a payment URL for ₦1,500 (150000 kobo).

9. Send WhatsApp Response

Sends the final message back to the user.

🛠 Setup Instructions
1. Requirements

n8n Cloud or self-hosted instance

WhatsApp Cloud API account

Paystack Secret Key

Google Sheets API credentials

Scholarship API endpoint

2. Import This Workflow

Open n8n

Click Import

Upload the JSON file from this repository

3. Configure Credentials

You must set credentials for:

WhatsApp OAuth

OpenAI API

Google Sheets OAuth

Paystack API

4. Replace Placeholder Values

In the following nodes:

Scholarship API URL

HTTP Request Tool - Fetch Scholarships

Replace:

<__PLACEHOLDER_VALUE__Scholarship API Endpoint URL__>

Paystack Authorization Header
Authorization: Bearer YOUR_SECRET_KEY

🧪 Testing the Workflow

Send “Hi” from a WhatsApp number connected to your webhook.

ScholarIQ begins collecting parameters:

Level

Course

Country

After collecting all 3:

Saves to Google Sheets

Sends 2 free scholarships

Offers 6 more for ₦1500

After payment:

Sends 6 premium scholarships

📦 Included in This Repository

ScholarIQ Workflow JSON

Documentation (this README)

Tool logic (Prompts, API usage, memory logic)

⭐ Why ScholarIQ?

This workflow turns WhatsApp into a powerful scholarship discovery platform, using:

AI

Automation

Payment integration

Real-time personalized results

Perfect for:

NGOs

Education consultants

Student support organizations

EdTech startups

📄 License

This project is documented for repository inclusion.
Check your organization’s licensing policy if redistributing.

# AI Customer Support Automation

An AI-powered customer support automation system built with **n8n, Google Gemini, Shopify Admin API, Loop Subscriptions API, Gmail, and PostgreSQL**.

The solution automates customer support emails by understanding customer intent, retrieving relevant business information, generating accurate responses, and escalating complex or sensitive cases to human agents.

The goal is to reduce manual support workload, improve response times, and deliver consistent customer experiences while maintaining human oversight and reliable audit records.

## 🚀 Project Overview

Traditional customer support teams spend significant time handling repetitive customer inquiries, including:

- Order tracking and delivery status
- Order cancellations
- Refund requests
- Product exchanges
- Subscription management
- Frequently asked questions (FAQs)

This project uses AI and workflow automation to process these requests efficiently.

Google Gemini analyzes incoming emails, while n8n manages workflow execution, API integrations, business rules, and response routing.

## 🔄 System Workflow

```mermaid
flowchart TD
    A[Gmail Trigger: New Email] --> B[Extract and Normalize Email]
    B --> C[Google Gemini: Intent and Sentiment Analysis]
    C --> D[Validate Customer and Request]
    D --> E{Confidence and Eligibility Check}
    E -->|Valid| F[Route by Intent]
    E -->|Uncertain or Sensitive| H[Human Support Escalation]

    F --> G{Request Type}
    G -->|Order Tracking| I[Shopify API]
    G -->|Subscription| J[Loop API]
    G -->|FAQ| K[Approved Knowledge Base]
    G -->|Refund or Cancellation| L[Business Rules and Eligibility Checks]

    I --> M[Generate Verified Response]
    J --> M
    K --> M
    L --> M

    M --> N[Send Reply Through Gmail]
    H --> O[Human Agent Review]
    N --> P[PostgreSQL Audit Log]
    O --> P
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI intent classification and sentiment analysis |
| Gmail API | Receiving and sending customer emails |
| Shopify Admin API | Retrieving order and customer information |
| Loop API | Subscription information and management |
| PostgreSQL / Neon | Persistent records and audit logging |

## ⚙️ Key Features

### 1. Automated Email Processing
- Detects incoming customer emails through Gmail.
- Extracts and normalizes email content.
- Identifies customer questions and relevant order information.

### 2. AI Intent Classification
Google Gemini analyzes customer messages and classifies them into categories such as:

- Order Tracking
- Cancellation
- Refund Requests
- Subscription Questions
- Exchanges
- General FAQs

It also evaluates sentiment and confidence to help determine the appropriate workflow.

### 3. Intelligent API Integration
The system retrieves relevant information from connected business platforms.

- **Shopify:** Order details, fulfillment and tracking information.
- **Loop:** Subscription details and eligible subscription actions.
- **Knowledge Base:** Approved answers to common customer questions.

### 4. Automated Customer Responses
- Generates responses using verified business information.
- Sends supported responses through Gmail.
- Maintains email thread context where possible.
- Avoids generating unsupported order or policy information.

### 5. Human Escalation
Requests are escalated to a human support agent when:

- AI confidence is below the configured threshold.
- Customer identity cannot be verified.
- A request involves sensitive account actions.
- A request falls outside supported business rules.
- API or data retrieval fails.

### 6. PostgreSQL Audit Logging
Stores important workflow information, including:

- Email and message identifiers.
- Detected customer intent.
- AI classification and confidence.
- API operation status.
- Response and escalation status.
- Timestamps and error records.

## 🏗️ How It Works

1. A customer sends an email to the support Gmail account.
2. n8n detects the incoming email and extracts its content.
3. Gemini analyzes the message and identifies the customer's intent and sentiment.
4. The workflow validates the request and customer information.
5. Based on the intent, n8n routes the request to Shopify, Loop, or the approved FAQ knowledge base.
6. Business rules validate whether the requested action is permitted.
7. Gemini or predefined response templates generate an appropriate response using verified information.
8. Gmail sends the response, or the request is escalated to a human agent.
9. PostgreSQL records the workflow execution and its outcome.

## 🔐 Security and Reliability

The system is designed with safeguards to ensure reliable automation:

- API credentials are stored securely using n8n credentials.
- Customer identity and order ownership are validated before account actions.
- Confidence thresholds prevent uncertain AI responses from being sent automatically.
- Sensitive operations can require human approval.
- Retry mechanisms handle temporary API failures.
- Idempotency checks help prevent duplicate processing.
- PostgreSQL maintains an audit trail of important workflow events.

## 📋 Example Use Cases

| Customer Message | Automated Action |
|---|---|
| Where is my order? | Retrieve tracking details from Shopify |
| I want to cancel my subscription. | Check subscription through Loop and validate eligibility |
| Can I get a refund? | Validate refund policy and eligibility; escalate when approval is required |
| How do I exchange a product? | Retrieve approved exchange instructions |
| What are your shipping policies? | Retrieve the approved FAQ answer |

## 📦 Project Requirements

To implement this solution, you need:

- An n8n instance (self-hosted or cloud).
- A Google Gemini API key.
- Gmail API access.
- Shopify Admin API credentials.
- Loop API access.
- A PostgreSQL database or Neon account.
- An approved customer support knowledge base.

**Note:** API access, account permissions, and subscription plan availability may vary by provider.

## 🚧 Current Limitations

- AI classification accuracy depends on email quality and model performance.
- Shopify and Loop integrations require valid API permissions.
- Refunds and other sensitive account actions require additional eligibility checks.
- Gmail and external APIs may have rate limits.
- Automated responses should initially be tested with human review.
- FAQ answers must be grounded in an approved and maintained knowledge base.

## 🔮 Future Improvements

- Add a customer support dashboard.
- Integrate additional e-commerce platforms.
- Introduce multilingual customer support.
- Add advanced analytics and reporting.
- Implement knowledge-base search using vector embeddings.
- Add automated ticket prioritization.
- Introduce agent performance and resolution-time metrics.

## 🎯 Project Objective

The objective of this project is to demonstrate how AI and workflow automation can improve customer support operations by reducing repetitive manual work, accelerating response times, and ensuring reliable communication through API-based business integrations and human oversight.

## 👨‍💻 Project Architecture

**Architecture:** n8n-first, event-driven workflow automation.

**AI Engine:** Google Gemini.

**Database:** PostgreSQL / Neon.

**Integrations:** Gmail, Shopify Admin API, and Loop API.

**Automation Strategy:** Independent workflows with validation, conditional routing, error handling, and audit logging.

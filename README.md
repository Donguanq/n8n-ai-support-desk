# AI Support Desk — Ticket Intake & Routing

[English](README.md) | [Русский](README.ru.md)

AI-powered customer support automation built with **n8n**, **Groq**, **PostgreSQL**, **PGVector**, **Cohere Embeddings**, **Google Sheets**, and **Telegram**.

The system receives customer requests, classifies them using an LLM, assigns priorities, creates and updates support tickets, retrieves relevant information from a knowledge base, and routes AI-generated answers for human review.

## Overview

This project demonstrates a practical AI automation pipeline for customer support.

Instead of allowing an LLM to answer every question without restrictions, the system uses a RAG pipeline with an additional evidence-checking step.

When the knowledge base contains sufficient information, an AI-generated answer is prepared and sent to a support employee for review.

When the retrieved information is insufficient, the ticket is routed for manual handling.

The project also includes a separate error-handling workflow that sends execution failure notifications through Telegram.

## Key Features

- **AI Ticket Classification** — categorizes incoming requests into payment, delivery, account, technical, or other.
- **Priority Routing** — assigns low, medium, or high priority.
- **Telegram Notifications** — notifies support staff about high- and medium-priority tickets.
- **Ticket Management** — creates and updates tickets in Google Sheets.
- **RAG Retrieval** — searches a PostgreSQL / PGVector knowledge base using Cohere embeddings.
- **Evidence Checking** — evaluates whether retrieved context contains enough information to answer.
- **AI Answer Generation** — generates answers using retrieved knowledge.
- **Human Review** — sends prepared AI answers to a support employee.
- **Manual Escalation** — routes questions to a human when the knowledge base does not provide sufficient evidence.
- **Error Handling** — sends workflow execution error notifications through Telegram.

## Architecture

```mermaid
flowchart TD
    A[Customer Request] --> B[Webhook]
    B --> C[AI Classification]
    C --> D[Category Routing]
    D --> E[Merge Category Routes]
    E --> F[Prepare Ticket Data]
    F --> G[Google Sheets: Create Ticket]

    G --> H[Priority Routing]
    H --> I[Telegram Priority Alerts]

    G --> J[RAG Sub-workflow]
    J --> K[PGVector Retrieval]
    K --> L[Build Context]
    L --> M[Evidence Check]
    M --> N{Sufficient Evidence?}

    N -->|Yes| O[Generate AI Answer]
    N -->|No| P[Fallback Response]

    O --> Q[Update Ticket]
    P --> Q

    Q --> R{Approval Status}
    R -->|Pending| S[Telegram: AI Answer Review]
    R -->|Manual Required| T[Telegram: Manual Handling]

    U[Error Trigger] --> V[Telegram: Error Notification]
```

## Project Structure

```text
n8n-ai-support-desk/
├── workflows/
│   ├── AI Support Desk — Ticket Intake & Routing.json
│   ├── RAG — 02 Retrieval Test.json
│   └── AI Support Desk — Error Handler.json
├── screenshots/
│   ├── 01-support-desk-overview.png
│   ├── 02-rag-workflow.png
│   └── 03-error-handler.png
├── README.md
└── README.ru.md
```

## Screenshots

### Main Support Desk Workflow

![Main Support Desk Workflow](screenshots/01-support-desk-overview.png)

### RAG Knowledge Retrieval

![RAG Workflow](screenshots/02-rag-workflow.png)

### Error Handler

![Error Handler Workflow](screenshots/03-error-handler.png)

## Workflows

### 1. AI Support Desk — Ticket Intake & Routing

The main workflow receives customer requests through a Webhook.

The AI Agent uses a structured output schema to extract:

- Original customer message
- Request category
- Priority
- Short summary
- Customer name, email, and phone (when provided)

Supported categories:

| Category | Description |
|---|---|
| `payment` | Payments, charges, and refunds |
| `delivery` | Delivery, couriers, and order status |
| `account` | Account access, registration, and passwords |
| `technical` | Technical issues and service errors |
| `other` | Requests outside the defined categories |

Supported priorities:

| Priority | Description |
|---|---|
| `high` | Urgent or critical issues |
| `medium` | Standard support requests |
| `low` | General questions and informational requests |

The request is routed by category and stored in Google Sheets.

High- and medium-priority tickets generate Telegram notifications. Low-priority tickets do not trigger a priority alert.

The main workflow then calls the RAG sub-workflow and updates the existing ticket with the processing result.

### 2. RAG — Knowledge Retrieval

The RAG workflow performs the following steps:

1. Extracts the customer question from the incoming request.
2. Retrieves relevant documents from PostgreSQL / PGVector.
3. Uses Cohere embeddings for semantic retrieval.
4. Filters knowledge records by their active status.
5. Builds a context from the retrieved passages.
6. Checks whether the context contains sufficient evidence.
7. Generates an answer when the evidence is sufficient.
8. Returns a fallback response when the evidence is insufficient.

The evidence-checking step returns either `ANSWERABLE` or `UNANSWERABLE`.

The answer-generation prompt is restricted to the retrieved context to reduce unsupported responses.

The workflow returns:

- `answered` — an answer was generated from the available context.
- `needs_human` — the available information was insufficient.

### 3. AI Support Desk — Error Handler

A separate workflow starts with an Error Trigger and sends execution failure details to Telegram.

The notification includes available information such as:

- Workflow name
- Last executed node
- Execution ID
- Error message
- Execution URL

The Error Handler must be assigned in the main workflow's Error Workflow settings.

## Example Request

The main Webhook accepts a POST request with a JSON body containing a `message` field.

```json
{
  "message": "Hello! How long does delivery take in Saint Petersburg?"
}
```

Example question that may require manual handling:

```json
{
  "message": "Can I pay for an order in 12 monthly installments with no down payment?"
}
```

If the knowledge base does not contain sufficient information about this payment option, the RAG workflow should not invent an answer. Instead, it returns a fallback response and routes the ticket for manual handling.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Groq | LLM inference |
| PostgreSQL | Knowledge storage |
| PGVector | Vector similarity search |
| Cohere Embeddings | Text embeddings |
| Google Sheets | Ticket storage and status tracking |
| Telegram Bot API | Notifications and human handoff |
| JavaScript | Data transformation in n8n Code nodes |

## Requirements

To run the project, you need:

- A running n8n instance
- Groq API credentials
- Cohere API credentials
- PostgreSQL with the PGVector extension
- A populated knowledge table named `technodom_knowledge`, or an updated table configuration
- A Google Sheets document
- A configured Google Service Account
- A Telegram bot and Telegram credentials

The knowledge documents and database contents are not included in this repository. You must prepare and populate your own knowledge base before running RAG retrieval.

## Google Sheets Structure

The support ticket spreadsheet is expected to contain the following columns:

| Column | Purpose |
|---|---|
| `date` | Ticket creation date |
| `name` | Customer name |
| `email` | Customer email |
| `phone` | Customer phone |
| `category` | Classified category |
| `priority` | Assigned priority |
| `summary` | Short ticket summary |
| `message` | Original customer message |
| `category_status` | Category routing status |
| `ticket_id` | Unique ticket identifier |
| `answer` | Generated or fallback answer |
| `answer_status` | RAG processing result |
| `retrieved_count` | Number of retrieved passages |
| `approval_status` | Human review or escalation status |
| `reviewed_at` | Review timestamp |
| `reviewer_id` | Reviewer identifier |

The Google Sheets nodes use automatic field mapping and ticket ID matching for updates. Check the column configuration after importing the workflows.

## Setup

### 1. Import Workflows

Import the three JSON files into your n8n instance.

Recommended import order:

1. `RAG — 02 Retrieval Test.json`
2. `AI Support Desk — Ticket Intake & Routing.json`
3. `AI Support Desk — Error Handler.json`

### 2. Configure Credentials

Assign your own credentials to the relevant nodes:

- Groq Chat Model
- Cohere Embeddings
- PostgreSQL / PGVector
- Google Sheets
- Telegram

Credential references are intentionally omitted from the exported JSON files.

### 3. Configure PostgreSQL and PGVector

Install and enable the PGVector extension in PostgreSQL.

Prepare the `technodom_knowledge` table and populate it with your own documents and embeddings.

The RAG workflow uses the `status = active` metadata filter and retrieves up to three passages by default.

Update the table configuration if your database uses a different schema or table name.

### 4. Configure Google Sheets

Create a spreadsheet for support tickets and prepare the columns listed above.

Replace the `YOUR_GOOGLE_SHEET_ID` placeholder in the Google Sheets nodes.

Make sure your Google Service Account has access to the spreadsheet.

Review the automatic mapping and matching column configuration in both Google Sheets nodes.

### 5. Configure Telegram

Replace the `YOUR_TELEGRAM_CHAT_ID` placeholder in the Telegram nodes.

Select your own Telegram credentials for all Telegram nodes.

### 6. Connect the RAG Workflow

Open `Execute — RAG Answer Processing` in the main workflow and select the imported RAG workflow.

Make sure the RAG workflow has its PostgreSQL and Cohere credentials configured.

### 7. Configure Error Handling

Open the main workflow settings and assign `AI Support Desk — Error Handler` as the Error Workflow.

Configure Telegram credentials and Chat ID in the Error Handler.

### 8. Configure the Webhook

The exported workflow uses the demonstration path:

`support-ticket-intake-demo`

Configure the Webhook URL and suitable authentication for your environment.

Do not expose an unauthenticated webhook publicly. Add appropriate authentication and access controls before using it outside a trusted test environment.

Publish or activate the workflows according to your n8n version and deployment configuration.

## Human Review

When the RAG workflow finds sufficient evidence, the generated answer is stored with the `pending` approval status and sent to Telegram for review.

When evidence is insufficient, the ticket receives the `manual_required` status and a separate Telegram notification is sent.

**Approval is currently manual.** A support employee reviews the answer and updates the corresponding status in Google Sheets.

Automatic approval buttons and Telegram callback processing are not implemented.

## Security and Configuration Notes

- API keys, passwords, and credential secrets are not included in the exported workflows.
- Replace all placeholder values before running the workflows.
- Configure your own Google Sheets document and Telegram Chat ID.
- The demo Webhook path must be configured for your environment.
- The PostgreSQL knowledge base must be populated with documents and embeddings.
- The RAG sub-workflow must be selected after import.
- The Error Handler must be assigned in the main workflow settings.
- Do not expose an unauthenticated webhook to the public internet.

## Validation Status

The main ticket intake and RAG processing paths have been tested during development, including successful answer generation and insufficient-evidence fallback handling.

The Error Handler workflow is configured, but its automatic triggering should be verified in the target n8n environment using an actual failed execution.

## Project Status

A practical portfolio project demonstrating:

- AI-assisted ticket classification
- Priority-based routing
- RAG-based knowledge retrieval
- Evidence checking before answer generation
- Ticket creation and updates
- Human review and manual escalation
- Workflow error notifications

The project is a configurable n8n automation solution, not a hosted customer support service.

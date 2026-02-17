# Concept Note: TAP Automation Layer (n8n + OpenClaw)

**Vision**: A dual-layer architecture separating **Cognitive Reasoning (OpenClaw)** from **Operational Execution (n8n)** to accelerate feature velocity.

## 1. The Core Idea: "Brains & Hands"

We propose deploying **n8n** as the "Hands" of the system, exposed as **Tools** to the **OpenClaw** "Brain".

- **OpenClaw (The Brain)**: 
  - Handles complex reasoning, conversation context, RAG, and decision-making.
  - "The student is confused about fractions. I should send a remedial video and notify the teacher."
- **n8n (The Hands)**: 
  - Handles reliable execution of discrete tasks, integrations, and third-party APIs.
  - "I know how to format a PDF report, authenticate with Gmail, and retry if the API fails."

## 2. Architecture Diagram

```mermaid
graph TD
    User[Student/Teacher] -->|Chat| OpenClaw(OpenClaw Agent)
    
    subgraph "The Brain (OpenClaw)"
        Analyst[Analyst Agent]
        Mentor[Mentor Agent]
    end
    
    subgraph "The Hands (n8n)"
        WF1[n8n: Send Report]
        WF2[n8n: Update Sheet]
        WF3[n8n: Glific/WhatsApp]
    end
    
    OpenClaw -->|Call Tool| WF1
    OpenClaw -->|Call Tool| WF2
    WF1 -->|SMTP| Email
    WF2 -->|API| GSheets
    WF3 -->|API| SwiftChat
```

## 3. Use Case Examples

### Scenario A: Weekly Teacher Report
1.  **Trigger**: Cron Job in OpenClaw (Weekly).
2.  **OpenClaw (Brain)**: 
    - Queries DB for student progress.
    - Summarizes performance using LLM ("Class 6B is struggling with Algebra").
    - Decides: "Send report to Teacher Priya."
3.  **OpenClaw Action**: Calls `tool:send_teacher_report(email="priya@school.org", summary="...")`.
4.  **n8n (Hands)**: 
    - Receives Webhook.
    - Generates HTML Template.
    - Converts to PDF.
    - Sends via Gmail (handling OAuth).
    - Updates a log in Google Sheets.

### Scenario B: Remedial Content Delivery
1.  **Trigger**: Student fails Quiz.
2.  **OpenClaw (Brain)**:
    - **Analyst** diagnoses "ERR_FRACTION_ADDITION".
    - **Librarian** finds Video ID `v123`.
    - Decides: "Send video via WhatsApp."
3.  **OpenClaw Action**: Calls `tool:send_whatsapp_media(phone="...", url="...")`.
4.  **n8n (Hands)**:
    - Receives Webhook.
    - Calls SwiftChat API (handling retries/rate limits).
    - Logs delivery status to Frappe.

## 4. Why This Approach Wins
1.  **Rapid Tooling**: Adding a "Save to Google Sheet" tool takes 2 minutes in n8n UI, vs. writing 50 lines of Python + OAuth handling in OpenClaw.
2.  **Reliability**: n8n handles retries, timeouts, and API authentication logic visually. The "Brain" doesn't need to worry about `429 Too Many Requests`.
3.  **Clean Code**: OpenClaw Skills remain focused on *intelligence* (Prompts, RAG, Embeddings), keeping the codebase small and readable.

## 5. Implementation Plan
1.  **Deploy n8n**: Run via Docker Compose on the secondary server.
2.  **Define Webhooks**: Create standardized n8n workflows (`/webhook/send-email`, `/webhook/update-sheet`).
3.  **Register Skills**: Create simple OpenClaw Skills (`skills/n8n_tools.py`) that wrap these webhooks as function calls.
4.  **Test**: Trigger a tool call from OpenClaw and watch the n8n execution flow.

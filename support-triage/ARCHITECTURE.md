Problem statement: Support Ticket Triage Desk (Track A – Business Process Automation)

Many small support teams receive large volumes of unstructured support tickets via forms and email. Today, an agent must manually read every ticket, decide the category, guess the priority, pick an assignee, and type a first response. This is slow, inconsistent across agents, and leads to delayed replies for critical issues.

Build an agent-driven support ticket triage desk that automates the first pass over each ticket while keeping a human in control of the final decision:

The system should accept a free‑text support ticket (title + description, optionally tags or customer type).

An AI agent should classify the ticket (for example: Billing, Technical Issue, Account Access, Feedback), estimate priority (Low/Medium/High/Urgent), and suggest a responsible team or owner.

The agent should generate a draft response tailored to the ticket, which a human agent can edit before sending.

A triage dashboard must show a queue of tickets with: raw text, AI classification, draft reply, and recommended owner. The human can approve or override any field and then “Confirm triage” to finalize.

Every automated step must be traceable and auditable: the system should store what the AI suggested, what the human changed, and the final outcome, so reviewers can follow how each decision was made and verify that no response is sent without human approval.

+------------------------------------------------+
|                  FRONTEND                      |
|                                                |
|  Ticket Submission Form                        |
|  AI Triage View (per ticket)                   |
|  Agent Triage Dashboard                        |
|  Agent Approval Screen                         |
|  Audit & History View                          |
|  Notifications / Toasts                        |
|  Admin / Ops Dashboard                         |
+-------------------------+----------------------+
                          |
                          | REST API (JSON)
                          v
+------------------------------------------------+
|                  BACKEND API                   |
|                                                |
|  Authentication & Sessions                     |
|  Ticket Management                             |
|  AI Triage Workflow                            |
|  Agent Approval Handler                        |
|  Notification Orchestrator                     |
|  Audit Logging                                 |
+-------------------------+----------------------+
                          |
             +------------+------------+
             |                         |
             v                         v
    +----------------+        +----------------+
    |   AI AGENTS    |        |   DATABASE     |
    |                |        |                |
    | Triage Agent   |        | Users          |
    | Classifier     |        | Tickets        |
    | Draft Writer   |        | AI Suggestions |
    | Summarizer     |        | Decisions      |
    +----------------+        | Audit Events   |
                              +----------------+

                          |
                          v
                +--------------------+
                | Notification /     |
                | Operational        |
                | Services           |
                | (Email / Webhooks) |
                +--------------------+

** Frontend design and responsibilities: **
1. Ticket Submission Form 
   Responsibilities:
   1. Capture ticket fields: subject, description, category hint (optional), customer name/email (optional).
   2. Client-side validation (required fields, length limits).
   3. Call POST /tickets on backend and show success/error to the user.
   4. Optionally show a “ticket created” reference ID.

2. AI Triage View (per ticket)
   Responsibilities:
   1. After ticket creation, poll or fetch ticket by ID to show:
      raw ticket text, AI category, priority, suggested owner, draft reply.
   2. Indicate AI status: “Triage in progress / Completed”.
   3. Clearly label AI content so agents know what is machine-generated.

3. Agent Triage Dashboard
   Responsibilities:
   1. List tickets by status (New, Pending Approval, Triaged, Closed).
   2. Show key columns: ticket ID, subject, category, priority, owner, status, created time.
   3. Filter/search by category, priority, status.
   4. Link each row to the Agent Approval Screen.

4. Agent Approval Screen
   Responsibilities:
   1. Show side‑by‑side:
      Original ticket (read‑only).
      AI suggestions (editable fields: category, priority, owner, draft reply).
      Provide actions:
      “Approve as is”.
      “Save edits & approve”.
      “Send back / mark needs manual handling”.
       Call POST /tickets/:id/approve with final values; handle success/error.
       Display “human in loop” flag – e.g., “Approved by <agent name> at <time>”.

5. Audit & History View
   Responsibilities:
   For a selected ticket, display:
   Timeline of events: ticket created, AI triaged, agent approved, status changes.
   AI suggestion vs. human final decision (diff view if possible).
   Fetch from backend GET /tickets/:id/audit.
   This directly supports “every automated step is traceable and auditable.”

6. Notifications / Toasts
   Responsibilities:
   Show transient warnings/success messages:
   “AI triage completed.”
   “Approval saved.”
   “Backend unavailable.”
   Keep UX responsive without reloading pages.

7. Admin / Ops Dashboard (stretch)
   Responsibilities:
   Show simple charts or counts:
   tickets per category, tickets per priority, average time from creation to approval.
   This can be very minimal for a 4‑hour build (even just counts).

** Backend design and responsibilities: **
1. Authentication & Sessions
   Responsibilities:
   Provide a simple login for agents (even hard‑coded users or JWT based).
   Protect agent-only endpoints:
   list tickets, approve tickets, view audit.
   Attach user_id to requests for audit logging (who approved what and when).

2. Ticket Management
   Responsibilities:
   Endpoints:
   POST /tickets
   Validate input; create ticket with status NEW.
   Trigger AI triage workflow (sync or async).
   GET /tickets
   List tickets with filters (status, category, priority).
   GET /tickets/:id
   Return ticket details plus latest AI suggestion and decision.

Maintain state transitions:

NEW → TRIAGED_PENDING_APPROVAL → TRIAGED_CONFIRMED (or MANUAL_REQUIRED).

3. AI Triage Workflow
   Responsibilities:
   Encapsulate AI calls so the rest of the backend doesn’t depend directly on LLM details.

Steps:
1. Build prompt from ticket data and agent rules/constitution.
2. Call Triage Agent to get category, priority, owner.
3. Call Draft Writer to generate draft reply (or combine into one call).
4. Persist results in AI Suggestions table with timestamps.
5. Update ticket status to TRIAGED_PENDING_APPROVAL.
6. Handle failures gracefully:
7. If AI fails, mark ticket as MANUAL_REQUIRED, log error, and notify front‑end.

4. Agent Approval Handler
   Responsibilities:
   Endpoint POST /tickets/:id/approve:
   Accept final category, priority, owner, reply from frontend.
   Validate that ticket is in TRIAGED_PENDING_APPROVAL.
   Save Decision record with approved_by, approved_at.
   Update ticket status to TRIAGED_CONFIRMED.
   Append audit event (“Approved”, plus diffs vs AI suggestion).
   Optionally support a “return to manual queue” action.

5. Notification Orchestrator
   Responsibilities:
After major events:

Ticket created → optionally notify default queue.
Ticket approved → notify customer (simulated) or log.
Implement as a small service:
publish messages to email / webhook (or mock), or
just log notifications in Notifications table for demo.

6. Audit Logging
Responsibilities:

For every key action (ticket create, AI triage, agent approval, status change):
write an AuditEvent with:
ticket_id, actor_type (system/AI/user), actor_id,
event_type (CREATED, AI_TRIAGED, APPROVED, etc.),
payload (JSON with old/new values),
timestamp.
Provide GET /tickets/:id/audit to expose these events to the frontend.
This aligns directly with Track A’s requirement that judges can follow how decisions were made and where a human approved them.

AI agents and database responsibilities
AI Agents
Triage Agent

Classifies ticket into category (Billing, Login, Bug, etc.).
Assigns priority and suggested owner/team.
Outputs a structured JSON object the backend can trust.
Classifier (could be merged into Triage Agent)
Optional separate model or chain specifically for labels, if you want more control.

Draft Writer
Generates a polite, concise draft reply based on ticket content and triage result.

Summarizer (stretch)
Produces short summaries of tickets for dashboards or audit logs.

All agents should obey your AGENTS.md / .clinerules / constitution.md file, as required in the hackathon’s non‑negotiables.

Database
Users
id, name, email, role (agent/admin), password hash (or external auth).

Tickets
id, subject, description, status, created_at, updated_at, customer_info.

AI Suggestions
id, ticket_id, category, priority, owner, draft_reply, created_at.

Decisions
id, ticket_id, approved_by, final_category, final_priority, final_owner, final_reply, approved_at.

Audit Events
id, ticket_id, actor_type, actor_id, event_type, payload, timestamp.

Notifications (optional)
id, ticket_id, type, channel, status, created_at.
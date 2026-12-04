# DOCUMENT 27: OFFICE-SCENE-SPEC.md — NEXOVAS PIXEL OFFICE EXPERIENCE

## Reception, Organisation Onboarding, CEO Intake, Six-Agent Delegation, Workstations, and Approval Conversations

### Classification: PRODUCT / UX / IMPLEMENTATION SPECIFICATION | ANTIGRAVITY-READY
### Version: FINAL v1.1
### Status: Proposed implementation specification
### Owner: Product + Design + Frontend + Backend + Security
### Related documents: `brain/PRD.md`, `brain/TRD.md`, `brain/APP-FLOW.md`, `brain/UI-UX-BRIEF.md`, `brain/BACKEND-SCHEMA.md`, `api/endpoints.md`, `rules/business.md`, `rules/permissions.md`, `security/threat-model.md`, `workflows/user-journeys.md`

---

## 0. IMPLEMENTATION PROMPT

Build a walkable pixel-art office experience for an ERP. A user arrives in a virtual office, gets guidance from a receptionist, creates or selects an organisation, submits work to a CEO-style AI assistant, reviews a proposed plan, and follows approved tasks as six specialist agents work at visible desks.

Use the actual repository’s framework, map assets, sprite generation, camera, routing, and state architecture after verifying them. The referenced project assets include Tiled maps such as `office.tmj` and `lobby.tmj`, office tilesets, character/avatar code, and camera helpers. Verify actual paths, map layers, object names, coordinates, and license before implementation. Do not invent map coordinates or claim rooms exist until the map has been inspected.

The pixel office is a visual navigation and status layer. All important actions must also work in accessible HTML views. Characters, animations, dialogue bubbles, phone props, and computer screens are not business authority. The server and domain services remain the source of truth.

### Exact receptionist greeting and brand placement

The **only visible use of the product name “NEXOVAS ERP” in the office scene** is the receptionist’s speech bubble, attached immediately above or beside the receptionist’s head. Display this exact text, preserving punctuation and capitalization:

> **FROM NEXOVAS ERP, HOW MAY I HELP YOU TODAY?**

Do not put “NEXOVAS ERP” on the building facade, entrance sign, lobby wall, computer screens, agent desks, report room, or other in-scene decoration. The organisation’s own configured display name may appear separately on its organisation plaque or workspace identity card; do not combine it with or replace the receptionist’s exact greeting. This branding rule applies to the office scene; normal product identity in account, legal, browser, or help UI is governed by the wider product requirements.

---

## 1. PRODUCT GOAL

The virtual office makes a user’s business work understandable and visible:

1. A user enters the workspace and sees a receptionist.
2. The receptionist asks what they need using the exact greeting above.
3. The user chooses self-service, a task intake, or a real appointment request if scheduling is configured.
4. A new customer creates or configures an organisation. The organisation’s chosen name becomes its workspace identity.
5. The user can submit later work by text, supported document, or explicitly consented voice interaction.
6. The CEO assistant interprets the request, asks clarifying questions, and proposes a plan.
7. The user reviews and approves or rejects the proposed plan.
8. Approved tasks go to the relevant specialist agents: CA, CMA, HR, CRM, PM, and CS.
9. Agents visibly work at their own mapped workstations and computers; their boards reflect server-confirmed status.
10. If an agent needs information or approval, a conversation/approval prompt appears above its workstation and in the user’s accessible conversation panel.
11. Verified output links to the appropriate ERP record or report.

**Experience promise:** “Bring your business task to the office. Review the plan. Follow the work. Stay in control.”

---

## 2. NON-NEGOTIABLE RULES

- **Exact greeting:** The receptionist’s visible speech bubble reads exactly “FROM NEXOVAS ERP, HOW MAY I HELP YOU TODAY?”
- **Brand placement:** In the office scene, “NEXOVAS ERP” appears only in that receptionist speech bubble. No in-scene facade/logo/wall/computer/agent branding.
- **Organisation identity:** The organisation name can appear separately on its own plaque or workspace card after setup; never alter the exact greeting to insert it.
- **No fake completion:** Animation never claims a task completed before the backend confirms it.
- **No fake calls:** Phone animation plays only for a real, user-started, consented voice session.
- **No fake appointment:** Appointment confirmation only appears after a real scheduling service accepts the booking.
- **No silent financial mutations:** Agents can prepare drafts and proposals. Posting, payment, filing, payroll release, and other consequential actions require configured permissions and approval.
- **No canvas-only workflow:** Every action remains available through accessible HTML routes or panels.
- **No direct database writes from the office scene:** The scene emits navigation or intent events to the application; the API enforces access and business rules.
- **No sentience claim:** The CEO/agent metaphor is a UI concept, not a claim that software is conscious or infallible.
- **No unsupported claims:** Do not advertise fixed OCR/count accuracy, model size, “quantum” capabilities, zero storage cost, or guaranteed compliance without approved evidence.
- **Organisation isolation:** A scene displays only records and agents belonging to the current organisation and allowed to the current user.
- **Consent and privacy:** Microphone, document, storage provider, and sensitive-data processing require clear controls.

---

## 3. USERS AND OFFICE REPRESENTATION

### 3.1 Organisation owner or business operator

Arrives at the workspace, uses receptionist guidance, creates or joins an organisation, submits tasks, reviews plans and approvals, and opens reports.

### 3.2 Organisation staff

Staff avatars are optional. Appearance does not confer access, permission, seniority, or trust. Users can use the ERP without an avatar.

### 3.3 Specialist agents

- **CA-Agent:** accounting, ledger proposals, GST/TDS preparation, bank-reconciliation assistance, exceptions.
- **CMA-Agent:** costing, budgets, variance, depreciation, inventory valuation analysis.
- **HR-Agent:** attendance, leave, payroll preparation and HR compliance workflow.
- **CRM-Agent:** leads, opportunities, quotations, customer workflows.
- **PM-Agent:** project planning, milestones, resources, timesheets, forecast workflow.
- **CS-Agent:** tickets, SLA, returns, warranty, escalation.

Agent capability is determined by the actual service implementation, configured rules, permissions, and source data—not by avatar or room.

### 3.4 Customer/business avatar

A business may be represented by an optional storefront or business card. It is a visual identity element, not a separate database or proof of a physical location. Avoid exposing private customer data in shared scene labels.

---

## 4. ORGANISATION IDENTITY AND OFFICE ARRIVAL

### 4.1 Receptionist presentation

At first arrival, the receptionist displays a speech bubble at head height with the exact line:

> **FROM NEXOVAS ERP, HOW MAY I HELP YOU TODAY?**

The bubble is the only in-scene location where the product name “NEXOVAS ERP” appears. Keep it legible at the target pixel scale and provide the same greeting in the accessible DOM and screen-reader text.

### 4.2 Organisation name

After onboarding, show the user’s configured organisation display name on a distinct organisation plaque or workspace card. This is the customer’s workspace identity, not product branding. Do not add “NEXOVAS ERP” to that plaque.

### 4.3 Business types

Offer configurable visual motifs for:

| Business type | Optional visual motif | ERP destinations |
|---|---|---|
| Retail/shop | Store counter or storefront | Sales, invoices, stock, reports |
| Distribution | Dispatch door or shelves | Procurement, warehouses, deliveries |
| Manufacturing | Workbench or production area | BOM, production, quality, stock |
| Services | Client desk or project board | CRM, projects, timesheets, invoices |
| Other | Neutral office | User-configured modules |

Visual choice changes presentation only. It must not enable permissions or fabricate business data.

### 4.4 Authentication

- Unauthenticated users see standard sign-in/signup controls.
- The office entrance is not an authentication mechanism.
- After server authentication and organisation selection, an optional entry animation may play.
- Keyboard, screen-reader, and direct-route access must work without walking an avatar.

---

## 5. RECEPTIONIST AND ARRIVAL JOURNEY

### 5.1 Greeting and choices

The receptionist says exactly:

> **FROM NEXOVAS ERP, HOW MAY I HELP YOU TODAY?**

Then present accessible, explicit choices:

- Set up or switch organisation.
- Create an invoice or business record.
- Upload a document for review.
- Ask the CEO assistant to plan a task.
- Review approvals or agent work.
- Open reports.
- Request a consultation, if real scheduling is configured.
- Open standard navigation.

The receptionist is an in-app guide, not a human employee. It must not imply a booking has been made unless confirmed by a scheduling service.

### 5.2 Appointment workflow

1. User chooses “Request a consultation.”
2. If a calendar integration exists, show available slots and purpose.
3. User selects a slot and confirms.
4. Backend reserves or books the slot.
5. Only after service confirmation show “Appointment booked.”
6. Avatar movement to the waiting area/CEO office is an optional transition.
7. If no scheduler exists, show “Request submitted” or “Scheduling is not available,” never “Booked.”

---

## 6. ORGANISATION SETUP AND ACCOUNT OPENING

“Account opening” in this experience means creating a NEXOVAS organisation workspace, not opening a bank account.

### 6.1 Onboarding steps

1. Choose Create organisation or Join organisation.
2. Enter organisation display name and required business details.
3. Select business type: shop/retail, distribution, manufacturing, services, or other.
4. Select initial modules or accept clearly explained defaults.
5. Configure fiscal year, currency, and jurisdiction.
6. Invite team members now or later.
7. Optionally connect Google Drive with scope explanation.
8. Review data-handling and integration state.
9. Confirm workspace creation.
10. Display organisation name on its own plaque/card.
11. Enter workspace.

### 6.2 Safeguards

- Do not create fake accounting history during animation.
- Demo data must be explicitly labelled and isolated.
- Tax identifier format validation is not government verification.
- Users may skip optional integrations.
- Organisation name is editable through authorised settings.

---

## 7. CEO ASSISTANT AND TASK INTAKE

### 7.1 CEO cabin

A distinctive character and command desk represent the CEO assistant. The UI identifies it as an AI assistant and provides an accessible chat panel.

### 7.2 Input channels

- Text.
- Supported document upload.
- Voice only when a real voice service exists and the user deliberately grants microphone permission.

### 7.3 Intake sequence

1. User submits text, document, or starts voice.
2. App validates input and permission.
3. Server accepts an intake event.
4. UI shows “Received” only after acceptance.
5. Assistant presents interpretation and extracted facts.
6. Assistant asks for missing or ambiguous information.
7. Assistant presents an editable plan.
8. User approves, rejects, edits, or asks a question.
9. Approved tasks are created through the API.
10. Boardroom and agent boards update only after backend confirmation.

### 7.4 Plan card

Show:

- goal and summary;
- organisation and affected module;
- source request/document;
- subtasks and agent assignment;
- expected output;
- records potentially affected;
- approval requirements;
- uncertainty and missing information;
- supported estimate, if available;
- approve, edit, reject, and clarify actions.

---

## 8. DIGITAL PROJECT ROOM AND DELEGATION

The boardroom shows the actual proposed task graph and approval state.

### Columns

`Proposed → Needs clarification → Awaiting approval → Queued → In progress → Blocked → Completed / Failed / Cancelled`

Each task card shows title, source, agent/human owner, status, dependency, approval, last update, and result link.

Delegation rules:

- CEO coordinator proposes; backend validates assignment and permissions.
- Approval occurs before configured consequential work.
- CA-Agent prepares ledger/tax work but does not bypass reviewer authority.
- HR-Agent prepares payroll; authorised user approves release.
- CMA-Agent provides cost analysis; approved policy controls accounting treatment.
- CRM-Agent prepares sales work; communications follow consent settings.
- PM-Agent proposes resource changes; manager approves.
- CS-Agent prepares routing/responses; refunds require authority.
- Conflicting recommendations create a review task with both evidence chains.

---

## 9. AGENT CABINS AND COMPUTER WORKSTATIONS

Each agent is anchored to a verified map workstation or explicitly documented map extension.

### Workstation elements

- Agent name and role.
- Computer/monitor with sanitised task summary.
- Live task board.
- Incoming task tray.
- Approval/request panel.
- Output shelf linking to real ERP records.
- Status represented by text/icon/shape, not colour alone.

### Visual state mapping

| Backend state | Pixel behaviour | Visible label |
|---|---|---|
| `queued` | Card in inbox | Queued |
| `in_progress` | Seated/working pose | In progress |
| `needs_clarification` | Question bubble | Needs your information |
| `awaiting_approval` | Approval card above desk | Approval required |
| `blocked` | Stalled card and reason | Blocked |
| `completed` | Output card on shelf | Completed |
| `failed` | Error card and safe retry | Failed |
| `cancelled` | Neutral archived card | Cancelled |

Typing is ambient only. It must not imply active execution if the task is queued, stopped, or failed.

### Completion condition

A task becomes complete only after the domain service confirms output, validations, approval, and task state. Then the scene may show a short completion animation linked to the output.

---

## 10. AGENT CONVERSATION AND APPROVAL ABOVE THE WORKSTATION

Agent questions and approvals appear as readable speech/notification bubbles above the assigned workstation and as full conversation items in an accessible HTML panel.

### Clarification request

1. Task changes to `needs_clarification`.
2. Agent bubble shows a short prompt, e.g. “Which warehouse should I use?”
3. Full question appears in the CEO conversation thread with task link.
4. User replies using text or controls.
5. API records response and updates task state.
6. Agent resumes only after server confirms required input.

### Approval request

1. Agent reaches a consequential action boundary.
2. Task changes to `awaiting_approval`.
3. Approval card appears above workstation and in the accessible panel.
4. Card identifies action, target, impact, source, agent, and required role.
5. User opens details and reviews the actual record.
6. User approves, rejects, or requests changes.
7. Server validates permission, organisation, state, and policy.
8. Decision is recorded with actor and timestamp.
9. Work resumes only after approved server response.

Example copy:

```text
Approval required
Action: Post journal entries for invoice INV-2026-441
Organisation: Sharma Traders
Source: uploaded invoice.pdf
Impact: Debit ₹45,000.00; Credit ₹45,000.00
Agent: CA-Agent (proposal; not a professional sign-off)

[Review entries] [Approve] [Reject] [Ask a question]
```

Values are rendered from actual record data. Do not claim balanced totals until server validation confirms them.

### Conversation item fields

- author type: user, AI assistant, agent, or system;
- timestamp;
- linked intake/task/record;
- message body;
- attachment reference;
- delivery/processing state;
- approval decision if applicable.

---

## 11. RECURRING TEXT AND VOICE WORK

### Persistent text intake

The user may submit recurring bookkeeping instructions in a persistent chat dock or `/intake` route. Submission creates an intake event only after the user presses Send. The assistant summarises and proposes a plan; the user confirms extracted financial values before record creation.

### Voice/call experience

A “Call CEO” button may start an actual voice session only if the service is implemented.

- explain microphone use;
- require deliberate user action and permission;
- show active, muted, recording, and ended states;
- provide text alternative;
- explain transcription and retention;
- confirm spoken financial details before creating records.

A ringing phone, CEO pickup, or conference waveform is shown only during a real active session. Do not simulate a customer call.

### Repeat entry example

User: “Paid supplier ₹4,500 by bank.”

Assistant workflow:

1. identify possible supplier and date;
2. ask for missing details;
3. propose accounts and amount;
4. show source and uncertainty;
5. wait for confirmation/approval;
6. create draft or approved record through backend;
7. show actual posting result if posted.

---

## 12. CUSTOMER EXIT AND BACK-OFFICE MEETING

After consultation or setup, user may leave the scene. The CEO assistant may create follow-up work only when the user confirms or the approved workflow creates it. A meeting animation can play only when a real approved task plan exists. Agents receive tasks only after backend task records exist. Leaving the office must not silently schedule or perform work.

---

## 13. REPORT ROOM

The Report Room links to real organisation reports:

- P&L;
- Balance Sheet;
- Cash Flow;
- Trial Balance;
- GST preparation/reconciliation;
- TDS summaries;
- payroll registers;
- stock balances/variances;
- CRM/project/support summaries.

Each report displays period, status, last-updated time, source freshness, and permissions. Reports open in accessible 2D views. Availability depends on data and permission—not animation.

---

## 14. EVENT AND SCENE DATA CONTRACT

```ts
export interface OfficeSceneEvent {
  eventId: string;
  organisationId: string;
  eventType:
    | "intake.received"
    | "plan.proposed"
    | "plan.approved"
    | "task.assigned"
    | "task.status_changed"
    | "approval.requested"
    | "approval.decided"
    | "task.completed"
    | "report.ready";
  entityType: string;
  entityId: string;
  state: string;
  occurredAt: string;
}
```

Rules: server-issued event ID; authenticated organisation channel; deduplicate; fetch authoritative state after event; ignore older versions; avoid sensitive values in broad broadcasts; refresh after reconnect.

---

## 15. PIXEL SCENE IMPLEMENTATION

- Use existing Tiled loader and verified TMJ layer names.
- Use verified spawn points for CEO and agents.
- If six role desks are not present, create a reviewed map extension or keep extra agents in the task panel; do not overlap sprites arbitrarily.
- Computer screens show sanitised summaries, not full payroll/bank/tax data.
- Pathfinding controls movement only; it cannot select or execute tasks.
- Clicks open React/ERP routes or drawers.
- Missing map/assets fall back to standard dashboard.
- Motion respects reduced-motion preference.
- Scene state is not persisted as financial business state.

---

## 16. SECURITY, PRIVACY, AND ACCESSIBILITY

- User sees current organisation clearly.
- Every scene data request checks membership and role.
- Sensitive information does not appear in public signage or generic notifications.
- Approval cards only expose data the user may view.
- Keyboard users can select rooms/tasks without avatar movement.
- Screen readers receive an ordered room/task/status list.
- Canvas interactions have HTML equivalents.
- Reduced-motion support is complete.
- Status uses text/icon/shape as well as colour.
- Voice controls show permission and session state.

---

## 17. EMPTY, ERROR, AND OFFLINE STATES

- **No tasks:** Offer CEO intake and standard create actions; do not show fake work.
- **Needs input:** Show “Needs your information” and the full question.
- **Approval required:** Show pending state; agent does not appear complete.
- **Blocked:** Show reason, owner, and safe next step.
- **Realtime disconnected:** Show “Live updates paused”; refresh authoritative state.
- **Voice unavailable:** Offer text/document input.
- **Map missing:** Render accessible 2D dashboard.

---

## 18. ACCEPTANCE CRITERIA

- [ ] Exact receptionist bubble text is `FROM NEXOVAS ERP, HOW MAY I HELP YOU TODAY?`
- [ ] “NEXOVAS ERP” appears only in the receptionist’s in-scene speech bubble.
- [ ] Organisation name appears separately on its own plaque/card after setup.
- [ ] Receptionist choices route to real available workflows.
- [ ] Appointment is not marked booked until confirmed.
- [ ] Organisation setup creates real workspace state without fabricated transactions.
- [ ] Business type controls visuals only, not permissions.
- [ ] CEO intake presents source, interpretation, questions, and proposed plan.
- [ ] User can approve, reject, edit, or clarify before delegation.
- [ ] Six agents have separate roles, workstations/boards, and task states.
- [ ] Agent status is driven by backend/API state.
- [ ] Approval is visible above workstation and in accessible conversation panel.
- [ ] Approval is server-validated and audited.
- [ ] Phone/call animation only appears for a real consented session.
- [ ] Completion links to a real output record.
- [ ] Reports open in accessible views.
- [ ] Scene cannot post, pay, file, or approve by itself.
- [ ] Missing assets, offline, reduced motion, and mobile have fallbacks.

---

## 19. BUILD PHASES

1. Verify repository, maps, layers, license, character code, camera.
2. Build accessible lobby/reception and exact greeting.
3. Build organisation onboarding and separate organisation plaque.
4. Build CEO text/document intake and plan review.
5. Build boardroom plan and approval flow.
6. Map six agent workstations and task boards.
7. Add agent questions and approval conversation bubbles.
8. Add persistent text intake and optional consented voice integration.
9. Link real reports and standard routes.
10. Test mobile, accessibility, security, and offline fallback.

---

## END — OFFICE-SCENE-SPEC.md v1.1

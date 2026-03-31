# Design Patterns — Agent Contracting Onboarding

## Overview
This document captures the UI/UX patterns, component usage, copy conventions, and interaction decisions used across the agent contracting onboarding flow. Written to be product-agnostic — patterns here apply to any multi-step onboarding form for professional/compliance contexts.

---

## Layout Patterns

### Modal-over-dashboard
The form renders as a full-height modal overlay on top of the authenticated dashboard. The left nav remains visible but non-interactive during form completion.

- White card with rounded top corners
- Persistent header with form title + subtitle
- No page-level scroll — the modal itself scrolls

### Wizard with step indicator
- Horizontal progress bar at top of form (inside modal)
- Segments correspond to major form sections
- Active segment fills; completed segments remain filled
- "Back" link above the indicator — always visible

---

## Component Patterns

### Accordion sections
Each major data group (e.g. "Personal details", "Business details") lives in a collapsible accordion.

- Default state: collapsed with chevron
- Expands on click
- Only one section expanded at a time (within a step)
- Section label acts as the toggle

**When to use:** Any step with 2+ distinct data groups. Reduces cognitive load by chunking related fields.

### Yes/No radio groups
Used for all binary compliance and disclosure questions.

- Always presented as inline radio buttons: `Yes` / `No`
- Label is the full question as a sentence
- Never use a toggle or checkbox for binary compliance questions — radio makes the "no answer" state explicit

**Conditional reveal pattern:**
- If "Yes" → reveal sub-fields or free text below (inline, not a new screen)
- If "No" → sub-fields hidden/collapsed
- Never navigate to a new step based on a Yes/No — always reveal inline

### Free text follow-up
Appears below a Yes/No question when "Yes" is selected.

- Placeholder: "Please provide the necessary details here, and attach documents if applicable"
- Always paired with a document upload option
- Label not repeated — the question above provides the context

### Document upload
Used wherever supporting evidence is required.

**Upload states:**

| State | Icon colour | Behaviour |
|---|---|---|
| Pending / in progress | Grey | Spinner or grey icon |
| Uploaded successfully | Green | Green icon + filename |
| Upload failed | Red | Red icon + filename |

- Multiple files supported per question
- Files listed inline below the upload trigger
- Each file has an × dismiss control

**Copy pattern:** "Attach document(s)" — never "Upload file" or "Attach proof"

### Text inputs
- Label above field
- Placeholder text in grey (shown when empty)
- Fields that are not yet available are visually disabled (grey background, not interactive)

**SSN field specific rule:** Disabled until prerequisite fields (name, etc.) are completed. Never show SSN as just "locked" without a reason — the disabled state itself communicates sequencing.

### Date inputs
- Use date picker (not free text) for all date fields
- Format shown: MM/DD/YYYY

### Name fields
Always split into: First name · MI (middle initial) · Last name — never a single full-name field.

---

## Navigation Patterns

### Dual CTA (Save / Save and next)
Every step has two actions:
- **Save** — persists data, stays on current step. For users who need to gather info before completing.
- **Save and next** — persists and advances. Primary action, filled button style.

**Never use "Next" alone** — always allow saving without advancing. Form data is valuable and users may need to pause.

### Back navigation
- "Back" text link, top-left of form
- Not a browser back — it navigates to the previous step within the wizard
- Always visible, including on Step 1 (returns to entry point)

---

## Copy Patterns

### Form title
"General Contracting Requirements Form" — always the same across all steps. The step/section heading changes, not the form title.

### Section headings
Use noun phrases, not verbs:
- ✅ "Regulatory actions, compliance, and training"
- ✅ "Legal and criminal history"
- ❌ "Complete your regulatory information"

### Question copy
- Full sentences, not truncated labels
- End with "?" for all Yes/No questions
- Avoid legal jargon where plain language works — "other names or aliases" not "AKAs"
- Time qualifiers are explicit: "in the past 10 years", "in the past 24 months" — never "recently"

### Conditional follow-up label
When a Yes/No reveals a text area, do not repeat the question. Use a placeholder instead:
> "Please provide the necessary details here, and attach documents if applicable"

### Error / validation (inferred)
- Inline, below the field
- Plain language: "Please answer this question before continuing"
- Never block submission silently — surface all unanswered required fields on Save and next

### Submission success copy pattern
- Heading: "[Action] submitted successfully!" — past tense, exclamation mark
- Body: What happens next (who receives it, what triggers next steps)
- CTA: Returns user to the parent context ("Go to [parent page]")

---

## Conditional Logic Documentation Pattern (Developer notes)

In Figma, orange annotation boxes ("Developer note") are used to document logic that is not visually representable in static screens. These include:

- Field enable/disable conditions
- Branching based on Yes/No answers
- Sub-question reveal rules

**Convention:** These are for engineering handoff only. They do not appear in the shipped UI.

---

## Preview / Review Pattern

Before final submission, a full read-only summary is shown.

- All answers displayed in plain text (not form inputs)
- Grouped by the same section structure as the form
- Each section has an Edit (pencil) icon → jumps back to that step
- At the bottom: certification statement + checkbox + Submit CTA

**Copy for certification:**
> "I certify that the information I'm providing is accurate, including any multi-affiliate assignments, and will be held to all information is correct."

**Design principle:** The preview is the user's last chance to catch errors. Edit affordance must be visible on every section — not just at the bottom.

---

## Alert Banner Pattern

Used across AAA Direct and Quoter flows to communicate contracting, licensing, or eligibility issues inline — without navigating away.

**Variants:**

| Colour | Severity | Behaviour |
|---|---|---|
| Orange | Warning — action required | Non-blocking; CTA may still be accessible |
| Red | Error — blocking | Blocks primary CTA until resolved |
| Green | Confirmed / success | Informational; no action needed |

**Anatomy:**
- Full-width banner inside the content card, directly below the page/form header
- Icon (left) + message text + "More details" link (right or inline)
- Never auto-dismiss — requires user action or state change

**Copy pattern:**
- Orange: "Please [action] before [consequence]. [More details]"
- Red: "[Blocking reason]. Please [resolution step]. [More details]"
- Green: "[Status confirmed]."

**Rule:** Never use a modal or toast for contracting/compliance alerts — always use the inline banner so context is preserved.

---

## Two-Panel Quoter Layout

Used in the Quoter flow (PA, SITL, Non-SITL).

**Left panel — Primary recommendation**
- Label: "Most Likely To Be Approved"
- Product name + description
- Coverage slider (amount + term)
- Estimated rates: Coverage amount, Monthly premium, Mo/Yr breakdown
- Primary CTA: "Make quote to client"

**Right panel — Backup products**
- Label: "Backup Products"
- Product name + brief rationale copy
- No CTA — informational only

**When quoter is blocked:**
- Alert banner appears at top
- Left panel content remains visible (not hidden)
- Primary CTA is disabled or removed
- Right panel unchanged

**Design principle:** Always show the recommendation even in blocked states — the agent should understand what they'd be quoting, even if they can't act yet.

---

## Eligibility Result Screen Pattern

Used in AAA Direct PA flow after eligibility check. Uses a robot/bot illustration (not a form or table).

**Structure:**
- Full-page or full-modal result
- Robot/bot illustration — centred, top half
- Heading: Result summary sentence (e.g. "Hi, I have a dream result for you…")
- Detail box (conditionally shown):
  - Orange box = partial eligibility or condition attached
  - Blue box = informational detail
  - No box = clean pass
- CTA below detail box

**Rule:** Robot illustration is exclusive to eligibility result screens. Do not use on form steps, quoter, or dashboard.

---

## Checkout / Payment Page Pattern (Non-PA AAA Direct)

Consumer-facing checkout embedded in the agent-assisted flow.

**Left column — Policy summary**
- Policy details: coverage, dates, application (download link)
- Coverage for: list of insured names with avatar icons
- Your details: address
- Automatic premium text block
- Producer statement (download link)

**Right column — Secure checkout panel**
- Header: "Secure checkout"
- Payment method: "Pay with bank account"
- Fields: First name, Last name, Routing number, Account number
- Payment summary: total amount
- Disabled CTA until fields complete
- Trust badges: money-back guarantee + secure checkout icons

**Copy pattern for page heading:**
> "You're a step away from protecting your client."
> Subtext: "Call with payment and client details to complete."

---

## Blocking State Pattern

Appears across multiple flows when agent cannot proceed due to licensing, contracting, or eligibility issues.

**Trigger conditions (from Figma annotations):**
- License not valid in state
- Contracting incomplete
- Appointment not confirmed
- SITL product restriction
- Eligibility check failure

**Behaviour:**
- Alert banner (red or orange) shown at top of screen
- Primary CTA disabled or removed
- Content below banner remains visible — agent can still review but not act
- "More details" always accessible

**Navigation after block:**
- PA AAA Direct: redirects agent from application page to client detail page
- Non-PA Thank You: agent blocked on confirmation screen
- Quoter: agent can still see quote but cannot send to client

---

## Settings / Profile Setup Pattern

Used in the Trigger flow after agent lands from AOR link.

**Fields:**
- First name, Last name
- Company name
- Contact phone
- Email
- Language preference
- State
- Agent agency or NPN (linked field)

**Actions:** Save / Cancel

**Design principle:** This screen appears before the agent reaches the dashboard. Keep it minimal — only collect what's needed to activate the account. Do not combine with contracting form fields.

---

## Policy Submission Cap Nudge Pattern

Surfaces at multiple touchpoints to inform agents approaching or hitting the 3-policy submission cap.

**Touchpoints (in priority order):** Thank You page → Homepage → Quoter → Final Look → Settings → AAA → Client Details

**States:**

| Agent state | Message tone | CTA |
|---|---|---|
| 1 or 2 active policies | Informational warning | "Complete contracting to avoid being blocked" |
| 3 active policies (cap reached) | Blocking | "Complete contracting to continue" |
| Cap lifted (contracting confirmed) | Silent — no message | — |

**Rules:**
- Never block the quote view — agent can always see the recommendation
- Block only the "Start Application" / submit action, not the quoter itself
- If already inside an application when cap is reached → block at Final Look, not mid-form
- Ameritas Choice is exempt from cap rules — never show cap nudge for that product

---

## NIPR / License Verification Failure Pattern

Used when AgentSync cannot confirm the agent's license at the time of submission.

**Two variants on Final Look:**

**1. License check failed (agent not licensed)**
- Copy: "License Check Failed: We are unable to submit this application because we could not confirm your license in this application's state. Please contact [support email] for assistance."
- Submit button: disabled
- Link to FAQs

**2. NIPR down / API failure (license unconfirmed)**
- Copy: "License Check Unconfirmed: We are unable to confirm your license in this application's state. You can submit the application, but if you are not licensed, it will not be processed. Please contact [support email] for assistance."
- Submit button: enabled
- Link to FAQs

**Thank You page (NIPR down scenario):**
- Copy: "Thank you for submitting your application. The policy will be issued as soon as we confirm your license status. Currently, the NIPR license database is unavailable, but this issue is typically resolved within a few hours."
- Background job checks every 4–6 hours for up to 48 hours
- If confirmed valid → policy transmitted, lifecycle triggered
- If confirmed invalid after 48h → application closed, lifecycle triggered

**Copy rule:** Never say "we blocked your application." Always say "we are unable to confirm" for NIPR failures — the distinction matters for compliance and agent trust.

---

## AML Training Capture Pattern

Part of the GCR Compliance Training section.

**Question flow:**
1. "Have you completed Anti-Money Laundering (AML) training within the previous 24 months?" → Yes / No
2. If Yes: "Did you complete this training on Limra?" → Yes / No
   - If Yes: flow complete
   - If No: document upload required (certificate)
3. "When did you last complete AML training?" → Date selector

**Error state:**
- If date entered is >24 months ago: "You need to complete your AML training within the last 24 months. Please complete your training and resume your contracting process."

**Copy rule:** Always reference "24 months" explicitly — never "recently" or "up to date."

---

## Contracting Status Display Pattern

Used in Settings → Carrier Contracting and wherever agent contracting status is surfaced.

**Per-carrier row layout:**
- Carrier name
- Contracting status (colour-coded label)
- Appointment states (list of state codes)
- Action (if applicable)

**Status colour system:**

| Status | Colour | Agent-facing label |
|---|---|---|
| Not initiated | Black / neutral | "Not initiated" |
| Started | Blue | "Started" |
| Submitted | Dark blue | "Submitted" |
| Active | Green | "Active" |
| Inactive | Red | "Inactive" |
| Carrier Ineligible | Grey | "Not available" |
| Terminated | Grey | "Not available" |

**Rule:** "Carrier Ineligible" and "Terminated" both show as "Not available" to agents — the internal distinction is system-only. Never expose the reason code directly in the UI without a support path.

**NPN field:** Uneditable once verified. Never show an editable NPN field to a verified agent.

---

## States Reference

| State | Description |
|---|---|
| Default | Empty form or page, ready for input |
| In progress | Fields partially filled, Save available |
| Conditional reveal | Sub-fields shown after Yes selection |
| Field disabled | Grey, non-interactive (e.g. SSN before prereqs met) |
| Upload pending | File uploading |
| Upload success | File confirmed, green icon |
| Upload failed | File rejected, red icon |
| Preview | Read-only, all sections summarised |
| Submitted | Success screen, form no longer visible |
| Alert — warning (orange) | Non-blocking issue, action required |
| Alert — error (red) | Blocking issue, CTA disabled |
| Alert — confirmed (green) | Status confirmed, no action needed |
| Eligibility pass | Robot screen, no detail box |
| Eligibility conditional | Robot screen, orange detail box |
| Eligibility info | Robot screen, blue detail box |
| Quoter active | Quoter visible and CTA accessible |
| Quoter blocked | Quoter visible, CTA disabled, alert banner shown |
| Agent profile — incomplete | Settings screen, fields empty on first load |
| Agent profile — saved | Settings screen, fields populated |

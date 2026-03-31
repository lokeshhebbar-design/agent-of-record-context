# Information Architecture — Agent of Record (AOR)

## Overview
AOR covers the full set of flows that onboard, verify, and activate an agent to assist clients. It includes: agent contracting (onboarding form), the AAA agent-assisted application flow (PA and Non-PA paths), the quoter (PA and Non-PA paths), and the trigger mechanism that initiates the AOR link.

---

## Top-Level Flow Map

```
AOR
├── 1. Trigger
│   └── SMS / Email with AOR link → Agent opens link
│       ├── Settings page (contracting table view)
│       ├── Agent dashboard (Hello, [Name])
│       └── Settings — Agent profile setup
│
├── 2. Agent Contracting Onboarding Form
│   └── General Contracting Requirements Form (multi-step wizard)
│
├── 3. AAA Direct — PA (Pre-Authorized)
│   ├── Client details form (agent-assisted)
│   ├── Eligibility check (bot/robot illustration screens)
│   └── Blocked states
│
├── 4. AAA Direct — Non-PA
│   ├── Client details form
│   ├── "You're a step away from protecting your client" checkout
│   └── Thank you / confirmation
│
├── 5. Quoter — PA
│   ├── Most Likely To Be Approved + Backup Products
│   ├── Inline alert states (license/contracting issues)
│   └── "Make quote to client" CTA
│
├── 6. Quoter — PA: SITL
│   └── Blocked quoter state (SITL case)
│
└── 7. Quoter — PA: Non-SITL
    ├── Appointment online confirmed state
    └── Blocked / action-required state
```

---

## Flow 1 — Trigger

**Entry:** AOR link sent to agent via SMS and Email.

**Screens:**
1. **SMS/Email** — AOR link delivered to agent's registered contact
2. **Settings page** — Agent lands here; shows contracting table with carrier names, status, producer numbers, and effective dates
3. **Agent dashboard** — "Hello, [Name]" — shows summary metrics (total transactions, premiums, chart), pipeline items, and recent activity
4. **Settings — Agent profile setup** — First name, last name, company name, contact phone, email, language, state

---

## Flow 2 — Agent Contracting Onboarding Form

Entry point: Carrier Contracting page → General Contracting Requirements Form (wizard, modal-over-dashboard)

```
Step 1 — Personal and Business Information
Step 2 — Regulatory Actions, Compliance, and Training
Step 3 — Legal and Criminal History
Step 4 — Financial, Insurance and Bonding Disclosures
Step 5 — Additional Information
Step 6 — Preview (read-only review of all answers)
Step 7 — Success / Confirmation
```

---

## Flow 2 — Step-by-Step Breakdown

### Step 1 — Personal and Business Information
Accordion sections, progressively revealed.

**Personal and business information**
- Legal name (first, MI, last)
- Other names or aliases? → Yes/No → If Yes: additional legal name fields shown
- SSN field — disabled until other fields are completed

**Personal details**
- Social Security Number
- Date of birth
- Sex
- Email address

**Business details**
- Business name
- Business address + state
- Business phone (primary + secondary)
- Mailing address
- State
- Personal National Producer Number (NPN)
- Resident state of license
- Residential history (past 5 years?) → Yes/No
- State changes in past 10 years? → Yes/No → If Yes: free text
- Resident Guardian Details in past 3 years? → Yes/No

**Conditional logic**
- "Other names or aliases" = No → alias fields hidden
- SSN field disabled when not yet available

---

### Step 2 — Regulatory Actions, Compliance, and Training

**Regulatory history**
- Insurance company ever terminated/refused contract? → Yes/No → If Yes: free text + document upload
- Charges or complaints by state insurance dept? → Yes/No
- Insurance dept, govt agency, or self-regulatory body action? → Yes/No
- Currently under investigation? → Yes/No

**Document upload**
- Attach document(s) — supports multiple files
- Upload states: pending (grey icon), uploaded (green icon), failed (red icon)

**Compliance training**
- Completed Anti-Money Laundering training in past 24 months? → Yes/No

---

### Step 3 — Legal and Criminal History

**Complaints**
- Subject of consumer-initiated complaint/proceeding by securities, commodities, or insurance regulatory body? → Yes/No
- In past 10 years: complaint resulting in fine, penalty, censure, or cease order? → Yes/No → If Yes: free text + document upload

**Criminal background**
- Convicted/pled guilty to felony or misdemeanor (fraud, theft, forgery, counterfeiting, bribery, etc.)? → Yes/No → sub-questions by crime type:
  - Felony
  - Misdemeanor
  - Violation of federal/state securities or investment-related requirements
  - Forgery
  - Counterfeiting
- Organisation management/policy control conviction? → Yes/No
- Discharged/permitted to resign due to accusations? → Yes/No
- Discharged/permitted to resign (investment/insurance-related)? → Yes/No → sub-questions:
  - Failure to supervise
  - Wrongful taking of property
  - Violation in connection with investment or insurance-related statutes
- Currently under FINRA/CIRO investigation? → Yes/No

---

### Step 4 — Financial, Insurance and Bonding Disclosures

**Financial history**
- Currently carry money to any insurance company or owe outstanding balance? → Yes/No → If Yes: document upload
- Subject of personal or business liens, suits, judgments, collections, or garnishment of pay? → Yes/No
- Filed to obtain partner, officer, or director business standard bond or been a party to bankruptcy, receivership, or proceeding? → Yes/No
- Defaulted on personal loans, credit cards, or similar? → Yes/No

**Errors and Omissions (E&O) coverage**
- Do you have E&O coverage? → Yes/No → If Yes:
  - E&O carrier name
  - Policy number
  - Effective date
  - Expiration date
  - Parent agent? → Yes/No → If Yes: E&O policy covers agent licence activity?
  - E&O carrier renewal, policy identical (or will renew coverage in past 12 years)?

**Bonding**
- Bonded by surety company/individual/partner as condition of trust for company? → Yes/No

---

### Step 5 — Additional Information

**Miscellaneous disclosures**
- Any other information or supporting documents to disclose that haven't been captured? → Free text + document upload

---

### Step 6 — Preview

Full read-only summary of all answers across every section. Each section has an **Edit** (pencil) icon to jump back and amend.

Sections shown:
- Personal and business information
- Regulatory actions, compliance, and training
- Legal and criminal history
- Financial, insurance and bonding disclosures
- Additional information

**Bottom of preview**
- Certification checkbox: "I certify that the information I'm providing is accurate, including any multi-affiliate assignments, and will be held to all information is correct."
- Note copy about accuracy and consequences
- **Submit** CTA

---

### Step 7 — Success / Confirmation

- Check icon (circle)
- Heading: "Contracting request form submitted successfully!"
- Body: Form has been sent to the carrier and will notify once request is approved. Status shown on the carrier.
- CTA: "Go to carrier contracting page"

---

## Navigation & Global UI

- **Left sidebar nav** — persistent across all steps (broker dashboard navigation)
- **Back link** — top left of form, above step indicator
- **Step progress indicator** — horizontal bar, fills as steps complete (5 segments visible)
- **Save** — saves current step without advancing
- **Save and next** — saves and advances to next step
- **Accordion sections** — each section within a step is collapsible
- **Developer notes** — orange annotation blocks in Figma (not part of shipped UI), used for conditional logic documentation

---

## External References (Contracting Form)

- Carrier document: "Ethos Carrier Contracting" PDF
- Appointment data sheet (TruStage)
- Brand Ambassador Contract (Exacta Enterprises)
- External URL references for carrier PDFs embedded in Figma annotations

---

## Flow 3 — AAA Direct: PA (Pre-Authorized)

**Context:** Agent is pre-authorized (PA). Agent assists the client through the application directly within the dashboard.

**Screens:**

1. **Client details form** — Agent-assisted data entry for client. Includes inline warning/error banner at top (orange) indicating a contracting or eligibility issue. Fields: client personal info, coverage details, beneficiary.
2. **Client details — error state** — Red banner variant indicating a blocking issue (e.g. license not valid in state).
3. **Client details — warning state** — Orange banner (non-blocking, requires acknowledgment).
4. **Eligibility check screens** (robot/bot illustration)
   - "Hi, I have a dream result for you. Your client through [message]" — positive result
   - Variant with orange detail box — partial eligibility or condition
   - Variant with blue detail box — informational result
5. **Blocked state** — Agent blocked from proceeding due to eligibility failure.

**Blocking rules (annotated in Figma):**
- Block agent from AAA Direct after eligibility check
- Block shown on the agent's client details page, then redirect to AAA client detail page

---

## Flow 4 — AAA Direct: Non-PA

**Context:** Agent is not pre-authorized. Flow hands off to a consumer-facing checkout experience.

**Screens:**

1. **Client details form** — Same form as PA but without pre-auth. Agent fills in client info.
2. **"You're a step away from protecting your client"** — Checkout page (Ethos-branded, consumer-facing style):
   - Policy summary (coverage, dates, application download)
   - Coverage for (insured names)
   - Your details (address)
   - Automatic premium text
   - Producer statement (download)
   - Secure checkout panel (pay with bank account — first name, last name, routing, account number)
   - Payment summary
   - Trust badges (money-back guarantee, secure checkout)
3. **Thank you / confirmation** — Full-page confirmation. Two variants visible:
   - Standard thank you
   - Thank you with orange notice (condition or next-step required)
   - Thank you with blue notice (informational)

**Blocking rule:** Block agent in the Thank you page (annotated).

---

## Flow 5 — Quoter: PA

**Context:** Agent is PA. Quoter is accessible and shows product recommendations.

**Screens:**

1. **Quoter — default** — Two-panel layout:
   - Left: "Most Likely To Be Approved" — primary recommended product with coverage slider, term, estimated rates (coverage, monthly premium, mo/yr)
   - Right: "Backup Products" — fallback recommendation with brief description
   - CTA: "Make quote to client"
2. **Quoter — inline alert (orange banner)** — License or contracting issue flagged. Banner at top with "More details" link. Quoter content still visible but CTA may be disabled.
3. **Quoter — inline alert variant 2** — Different alert condition (e.g. appointment not confirmed).
4. **Quoter — inline alert variant 3** — Red banner (blocking alert).
5. **Manage Client Info** — Side panel or adjacent screen for editing client profile details linked to the quote.

**Blocking rule:** Block agent from application/quote page and allow only to make quotes.

---

## Flow 6 — Quoter: PA — SITL

**Context:** Agent is PA but product is SITL (Simplified Issue Term Life). Quoter is blocked.

**Screens:**

1. **Quoter — SITL blocked state** — Orange banner at top. Quoter visible but CTA blocked.
   - Note (Figma annotation): "All the other messages same as Whole Life PA such as: 1. License check, 2. Complete Contracting, 3. Get Quotes, 4. APS follow, 5. Get Appointed (Already contracted but not for PA)"

---

## Flow 7 — Quoter: PA — Non-SITL (Prime/Choice)

**Context:** Agent is PA, product is non-SITL (Prime or Choice tier).

**Screens:**

1. **Quoter — appointment online confirmed** — Standard quoter with confirmation state. No blocking banner.
2. **Quoter — blocked / action required** — Dark banner across quoter. Agent must complete an action (e.g. get appointed) before proceeding.

---

## Business Logic & Rules

### What triggers the GCR flow
- First activation of any carrier product by an agent triggers GCR
- Agent can also proactively initiate via Settings → Carrier Contracting before first activation
- GCR is carrier-agnostic — collected once, sent per-carrier as needed
- Pennsylvania (PA) is a pre-appointment state for Spirit/TruStage — GCR is triggered at Quoter or AAA start for PA, not just on first activation

### Policy submission cap (per agent, per carrier/product)
| Carrier / Product | Cap |
|---|---|
| LGA (all products: Beacon + Prime) | 3 policies / agent |
| Protective (Spirit) | 3 policies / agent |
| TruStage — TAWL, SITL, GAWL | 3 policies / agent / TS product (each product counted separately) |
| Ameritas IUL | 3 policies / agent |
| Ameritas Choice | No limit |

- Count starts from when AOR process launched for that product (not Ethos inception)
- 4th submission blocked at: Routing page, Quoter, AAA → Client Details, Homepage, Final Look, Thank You page, Settings
- Bundled policies (e.g. IUL + Choice): Ameritas Choice excluded from rule

### Commission hold rules
- Commission blocked until agent signs carrier DocuSign (post-GCR)
- Once DocuSign signed → commission unblocked
- If carrier declines agent → agent blocked from future sales for that carrier
- Ops can override commission block manually

### License verification (AgentSync / NIPR)
- License check runs on Final Look page for all products
- If NIPR is down: agent may submit, policy enters "Ready for Carrier Transmission" status, background job re-checks every 4–6 hours for up to 48 hours
- If license confirmed valid within 48h → policy transmitted
- If no license confirmed after 48h → policy auto-closes, agent and client notified
- PA-specific: license check → then appointment check (only TruStage requires appointment confirmation for PA)

### Agent eligibility categories
| Agent type | AOR eligible? | GCR required? |
|---|---|---|
| `consumer` | Yes | Yes |
| `agent` | Yes | Yes |
| `agency` | Yes | Yes |
| `affiliate` | No | No |
| Referral/Goosehead type | No (Ethos always AOR) | No |

### Contracting statuses (internal → external)

| Internal status | Colour | What agent sees |
|---|---|---|
| Not initiated | Black | "You have not initiated contracting for the carrier" |
| Started | Blue | "You have started your contracting form. Please complete as soon as possible." |
| Submitted | Dark blue | "Your contracting/appointment request has been shared with the carrier." |
| Active | Green | "You are contracted and appointed with the carrier for at least one state." |
| Inactive | Red | "The carrier marked your status inactive. Please complete the process to regain access." |
| Carrier Ineligible | Gray | "The carrier products are not available to you at the moment." |
| Terminated | Gray | "The carrier products are not available to you at the moment." |

### Carrier launch status (as of context date)

| Carrier | Status |
|---|---|
| TruStage | Live (partial rollout) |
| Spirit (Protective) | Live / going live end of May |
| Sahara | Target June 2025 |
| LGA | Q2 2025 (awaiting confirmation) |
| Ameritas (IUL + Choice) | Q2/Q3 2025 |
| John Hancock | Not prioritised |
| MoO | Not prioritised |

### AML Training (updated rule)
- Question: "Have you completed AML training within the previous 24 months?" → Yes/No
- If Yes: "Did you complete on Limra?" → Yes/No
  - If Yes: done
  - If No: upload certificate
- AML training date stored as `<AMLInitialExamDate>` in contracting feed
- Applicable to: Sahara, LGA/Beacon

---

## GCR Question Index (canonical field list)

Used for engineering/design reference. Maps GCR form sections to database fields.

**Section 1 — Personal and Business Information**
Q1: Full name | Q2: SSN | Q3: DOB | Q4: Gender | Q5: Email | Q6: Business name | Q7: Business address | Q8: Business phone | Q9: Fax | Q10: Home address | Q11: Home phone | Q12: Website | Q13: Officer of corporation? | Q14–17: Firm info (name, tax ID, type, address)

**Section 2 — Professional Background**
Q18: Residence state change in past 10 years? | Q19: Details | Q20: Broker/dealer changes >3x in past 5 years? | Q21: Details | Q22: Aliases? | Q23: Details

**Section 3 — Regulatory Actions, Compliance, and Training**
Q24: Insurance company termination/refusal? | Q25: Details | Q26: Charges/complaints by state dept? | Q27: Details | Q28: Regulatory restrictions? | Q29: Details | Q30: Disciplinary fines/penalties? | Q31: Details | Q32: Currently under investigation? | Q33: Details | Q34: AML training in past 24 months? | Q34A: On Limra? | Q34B: AML training date

**Section 4 — Legal and Criminal History**
Q35: Criminal convictions or pleas (parent) | Q36: Felony | Q37: Misdemeanor | Q38: Securities violations | Q39: Forgery | Q40: Counterfeiting | Q41: Details | Q42: Org conviction during tenure? | Q43: Details | Q44: Resigned/discharged due to misconduct? | Q45: Details | Q46: Pending litigation/E&O claims? | Q47: Details

**Section 5 — Financial, Insurance and Bonding**
Q48: Owe money to insurance company? | Q49: Details | Q50: Tax liens/judgments? | Q51: Details | Q52: Bankruptcy/receivership? | Q53: Details | Q54: Debt defaults? | Q55: Details | Q56: E&O coverage? | Q57: E&O details | Q58: E&O covers agent/broker activity? | Q59: E&O carrier denied/paid claims? | Q60: Claim amount | Q61: Bonded? | Q62: Bonding company | Q63: Bonding company actions in past 10 years? | Q64: Details

**Section 7 — Additional Information**
Q65: Any additional information? | Q66: Details | Q67–70: Professional references + certifications

**Section 9 — Acknowledgments**
Q72: Certification | Q73: Signature | Q74: Date

---

## Navigation & Global UI (All Flows)

- **Left sidebar nav** — persistent across all screens (broker/agent dashboard navigation)
- **Banner alerts** — appear at top of content area, inside the modal/card:
  - Orange = warning / non-blocking with action required
  - Red = blocking error
  - Green = success / confirmed
- **"More details" link** — always present in alert banners for expanded context
- **Robot/bot illustration** — used exclusively on eligibility result screens (not on form or quoter screens)
- **Developer notes** — orange annotation boxes in Figma (not shipped UI), document conditional/blocking logic

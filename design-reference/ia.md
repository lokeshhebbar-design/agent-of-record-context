# Information Architecture — Agent of Record (AOR)

## Overview
AOR covers the full set of flows that onboard, verify, and activate an agent to assist clients. It includes: agent contracting (onboarding form), the AAA agent-assisted application flow (PA and Non-PA paths), the quoter (PA and Non-PA paths), and the trigger mechanism that initiates the AOR link.

---

## Background & Context

### What AOR means
Agent of Record (AOR) refers to which agent's identity — NPN, name, signature — appears on policy documents and carrier API submissions.

**Before AOR:** All Ethos policies were submitted under a single internal agent (Michael Mould). The writing agent's NPN was passed alongside but not used as AOR.

**After AOR:** The writing agent's NPN appears in the carrier API header and on all policy documents. Michael Mould no longer appears.

**Transition state:** Until an agent completes contracting, Ethos remains the AOR. Two agents may appear on documents during this period. Exception: Spirit (Protective) uses one signature (Ethos/Michael Mould) until the agent is fully contracted — they do not want two signatures.

### Pre-Appointment State (PA)
PA stands for **Pennsylvania** — a pre-appointment state, not "Pre-Authorized." Pennsylvania is the only state at TruStage launch that requires formal carrier appointment before an agent can submit their first policy with themselves as AOR. All other states assume the agent is appointed once they are contracted.

---

## Agent Account Types

### SMB vs Enterprise
Two onboarding paths exist. Both agents ultimately go through the same AOR flows, but their account creation differs.

- **SMB (self-serve):** Agent visits agents.getethos.com, completes onboarding funnel, submits NPN, verified via AgentSync/NIPR → account created.
- **Enterprise:** Agency home office provides CSV/Excel to Sales Enablement → ingested via Salesforce → bulk accounts created via partnerships system API. No self-serve screen.

### Writing agent vs referral agent
At first login, NIPR verification determines the agent's capability tier:

| Tier | Requirement | Can do |
|---|---|---|
| Writing agent | NPN verified via NIPR/AgentSync | Sell policies directly, go through AOR flows |
| Referral agent | No valid NPN or unverified license | Refer only — AOR flows not accessible |

Only writing agents proceed through AOR. If NIPR cannot verify an NPN at onboarding, the agent becomes referral-only until verified.

### First-login onboarding (all agents)
All agents complete this on first login:
1. Guided walkthrough
2. Identity input: first name, last name, last 4 digits of SSN, DOB
3. Auto-populate remaining info
4. NPN verification via AgentSync/NIPR → determines writing vs referral tier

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
├── 3. AAA Direct — PA (Pennsylvania — Pre-Appointment State)
│   ├── Client details form (agent-assisted)
│   ├── Eligibility check (bot/robot illustration screens)
│   └── Blocked states
│
├── 4. AAA Direct — Non-PA (Non-Pennsylvania)
│   ├── Client details form
│   ├── "You're a step away from protecting your client" checkout
│   └── Thank you / confirmation
│
├── 5. Quoter — PA (Pennsylvania)
│   ├── Quote form + completion score
│   ├── Quote Result (Most Likely To Be Approved + Backup Products)
│   ├── Share Quote page
│   ├── Agent Assisted Application / Pledge
│   └── Inline alert states (license/contracting issues)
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

## Flow 3 — AAA Direct: PA (Pennsylvania — Pre-Appointment State)

**Context:** Agent is in Pennsylvania (a pre-appointment state). Agent assists the client through the application directly within the dashboard. The agent must be licensed AND appointed in Pennsylvania before this flow is accessible without a block.

**PA trigger rules:**
- If agent is unlicensed → block, send application link directly to client
- If licensed but not contracted/appointed → agent prompted to complete AOR via email; link sent to client
- If GCR completed but DocuSign pending → same as above
- If appointed → no block, full flow accessible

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

## Flow 4 — AAA Direct: Non-PA (Non-Pennsylvania)

**Context:** Agent is not in Pennsylvania. In non-PA states, agents are assumed appointed once contracted. Flow hands off to a consumer-facing checkout experience.

**Screens:**

1. **Client details form** — Same form as PA but without appointment check. Agent fills in client info.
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

## Flow 5 — Quoter: PA (Pennsylvania)

**Context:** Agent is in Pennsylvania. Quoter checks appointment before the agent can start an application. Full page flow documented below.

### Quoter Page Flow

```
Sidebar nav → Quoter
└── Product Selection
    └── Quote Form (Whole Life & Final Expense)
        └── Quote Result
            ├── Share Quote → [client receives email]
            └── Start Application → Agent Assisted Application (Pledge)
                └── [application flow]
```

### Quote Form

Two-column layout: form (left) + completion score widget (right).

**Product selector:** TruStage® Advantage Whole Life / TruStage® Guaranteed Acceptance Whole Life / Ethos Final Expense

**Basic information fields:**
| Field | Notes |
|---|---|
| Gender | Dropdown |
| Birthdate | MM/DD/YYYY |
| Smoking | Smoker / Non-smoker |
| State | e.g. California |
| Health class | Locked until Smoking is selected — placeholder explains dependency |
| Credit estimate | e.g. High |

**BMI:**
- Height (e.g. 5 ft 11 in)
- Weight (e.g. 130 lbs)
- Used on results page to refine quote; not calculated inline

**Health** — master checkbox: "Do any of the following apply?"
- Disability
- Severe mental condition (incl. hospitalization, attempted suicide, suicidal thoughts, psychosis)
- Diagnosed with or tested positive for HIV/AIDS

**Criminal history** — master checkbox: "Do any of the following apply?"
- Major moving violation (DUI, DWI, hit-and-run, reckless driving) or suspended/revoked license (last 5 years)
- Major criminal history (charged with or convicted of felony, currently in jail in past 10 years)
- Illegal drug use, drug or alcohol abuse in the last ___ years

**CTA:** "Get quote now" — disabled until sufficient fields completed

**Right panel — Completion score:**
- Donut chart (teal fill), fills as fields are completed
- 20% shown with minimal fields (Gender + Birthdate only)
- Tip: "Answer as many questions as possible to get higher accuracy in the quote."
- Does not block "Get quote now" — framed as accuracy, not eligibility

### Quote Result

Persistent customer info bar at top: Gender · DOB · Residence · Health class · Credit estimate · Smoking | Edit quote info link | Ethos underwriting & Product Guidelines (external link)

**Two-column layout:**
- Left (~55%): "Most Likely To Be Approved" primary product card
- Right (~40%): Backup Products panel

**Primary product card:**
- Product name + "Read description" drawer toggle
- Coverage / Premium tab toggle (inverts slider input/output — see pattern.md)
- Coverage slider (Min $100 — Max $2M) or Premium slider (Min $100 — Max $800)
- Policy Term selector: 10 / 15 / 20 / 30 yrs
- Estimated Quote: coverage, term, monthly premium, daily/weekly rates
- Agent 1st Year Earning — always surfaced alongside customer quote data
- Included benefits
- CTAs: "Share quote to client" | "Start application"

**Backup Products panel (right):**
- Explanatory copy about automatic routing
- Accordion list of backup products (each expandable with same fields as primary)
- "How does Ethos product routing work?" expandable section with routing flow diagram (4 steps: start application → complete disclosures → Ethos finds eligible product → Ethos delivers approved product)

**Inline alert states (AOR-specific):**
- Orange banner: license or contracting issue, "More details" link, CTA may still be accessible
- Orange banner variant 2: appointment not confirmed
- Red banner: blocking alert, CTA disabled

**Blocking rule:** Block agent from starting application; agent can still view and share quotes.

### Share Quote page

Two-column: form (left) + live email preview mockup on phone (right).

**Form fields:**
- Email address (required)
- First name, Last name

**CTAs (in order):**
1. "Send Quote to Client" — primary, black
2. "Start Application" — secondary, outlined
3. "Download Quote as PDF" — tertiary text link

**Compliance warning banner (amber):** "Please make sure that you use the client's email address when filling out the application. Use of an email address other than the client's email may result in coverage being declined or canceled."

### Agent Assisted Application / Pledge page

**Entry:** "Start Application" from Quote Result or Share Quote
**No back nav** — intentional compliance gate. Agent cannot return from this screen.

**Content:**
- Heading: "Agent Assisted Application"
- Description of the AAA process
- "Pledge for Truthful & Accurate Answers" — 4 bullets:
  1. I pledge to help my clients answer questions with completeness, accuracy, and truthfulness
  2. I will ensure clients do not willfully omit or misrepresent health/behavior information
  3. I understand carriers review all issued policies and compare to medical records
  4. If there is a discrepancy, my client's policy may be invalidated and **my agent commission will be fully charged back**
- CTA: "I Agree" — full width, black

---

## Flow 6 — Quoter: PA — SITL

**Context:** Agent is in Pennsylvania but product is SITL (Simplified Issue Term Life). Quoter is blocked.

**Screens:**

1. **Quoter — SITL blocked state** — Orange banner at top. Quoter visible but CTA blocked.
   - Note (Figma annotation): "All the other messages same as Whole Life PA such as: 1. License check, 2. Complete Contracting, 3. Get Quotes, 4. APS follow, 5. Get Appointed (Already contracted but not for PA)"

---

## Flow 7 — Quoter: PA — Non-SITL (Prime/Choice)

**Context:** Agent is in Pennsylvania, product is non-SITL (Prime or Choice tier).

**Screens:**

1. **Quoter — appointment online confirmed** — Standard quoter with confirmation state. No blocking banner.
2. **Quoter — blocked / action required** — Dark banner across quoter. Agent must complete an action (e.g. get appointed) before proceeding.

---

## Flow 8 — Customer 360 (Post-Submission)

After an application is submitted, agents track and manage it via Customer 360. Several AOR-related states surface here.

### Application status flags
- **"Compensation Under Review"** — flagged for potential Ethos policy replacement; compensation held up to 28 business days

### Compensation blocked reasons (visible to agent)
| Reason | Meaning | Resolution |
|---|---|---|
| AOR | Agent of Record contracting not completed | Submit the GCR form |
| License | Agent was not licensed in the policy state at activation | Contact support |
| Tax info missing | Agent hasn't submitted tax details in Routable | Complete tax info |
| Routable accept pending | Agent hasn't accepted Routable payment invite | Accept invite |
| Terms missing | Compensation terms for agent are missing | Contact Ops |
| Policy/agent under investigation | Risk/Legal hold | Await resolution |

### Compensation timeline view
Chronological timeline of status changes impacting compensation. Writing agent sees own timeline; uplines can toggle between self and downline.

### Underwriting requirements (RUW)
Tracks outstanding requirements with status, timestamps, next action owner (agent or client), and SLA:
- **ETI** — Electronic Third-party Insurance check
- **EHR** — Electronic Health Records
- **APS** — Attending Physician Statement

Agent can resend ETI from this screen.

### Data refresh
Customer 360 data refreshes every ~6 hours (not real-time). TruStage has an additional 2-business-day delay on policy data. Screens show a "last refreshed" timestamp.

---

## Business Logic & Rules

### What triggers the GCR flow
- First activation of any carrier product by an agent triggers GCR
- Agent can also proactively initiate via Settings → Carrier Contracting before first activation
- GCR is carrier-agnostic — collected once, sent per-carrier as needed
- Pennsylvania (PA) is a pre-appointment state for TruStage — GCR is triggered at Quoter or AAA start for PA, not just on first activation
- Client-initiated applications (MicroSite / Share Quote): if agent is already contracted → agent as AOR; if not contracted → Ethos as AOR, no commission block, no follow-up reminders

### Three separate status ladders

**GCR status** (agent's form completion):
| Status | Meaning |
|---|---|
| Not applied | Agent hasn't started the GCR form |
| Initiated | Agent started but hasn't completed |
| Completed | GCR submitted; versioned by update date |

**Contracting status** (carrier-level relationship):
| Status | Meaning |
|---|---|
| Not initiated | DocuSign not yet signed |
| Submitted | DocuSign signed; pending carrier confirmation |
| Contracted | DocuSign signed for ≥1 non-PA state, OR signed for PA and carrier confirmed |
| Declined | Carrier rejected contracting |
| Needs attention | Carrier needs additional information; GCR unlocks for resubmission |
| Expired | Contracting expired by carrier |

**Appointment status** (state-level authorization):
Not applied → Submitted → Confirmed → Declined → Needs attention → Expired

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
- Quoting is still allowed; only "Start Application" is disabled
- Bundled policies (e.g. IUL + Choice): Ameritas Choice excluded from rule

### 14-day contracting deadline (future — not in first release)
Agent has 14 days from policy submission to complete DocuSign. After day 14, compensation is forfeited. Days 15–17 are a grace period for Ops intervention.

### Commission hold rules
- Commission blocked until agent signs carrier DocuSign (post-GCR)
- Once DocuSign signed → commission unblocked
- If carrier declines agent → agent blocked from future sales for that carrier
- Ops can override commission block manually via Retool
- Unlicensed agent (client-initiated): full commission paid to licensed uplines
- Unlicensed agent (AAA): overrides paid to licensed uplines; writing agent commission withheld

### License verification (AgentSync / NIPR)
- License check (Life LOA) runs on Final Look page for all products via AgentSync
- AgentSync queries NIPR (refreshed daily; ~24-hour lag for new licenses)

**AgentSync failure modes:**
| Scenario | Behavior |
|---|---|
| Agent NPN incorrect | AgentSync returns "NPN doesn't exist"; inform agent |
| Agent name/SSN mismatch | Same as above |
| License found but wrong Line of Authority (not Life LOA) | Submission blocked |
| API failure (NIPR timeout, Apex error) | Final Look: allow submission (policy → "Ready for Carrier Transmission"). Quoter/login: ask agent to retry. |
| NIPR lag (new license, 1–2 day delay) | Background job re-checks every 4–6 hours for up to 48 hours |
| NIPR down/unreachable | Submit allowed; policy → "Ready for Carrier Transmission"; background job retries |
| No license confirmed after 48h | Application auto-closes; agent and client notified |

- PA-specific: license check → then appointment check (only TruStage requires appointment confirmation for PA)

### Agent eligibility categories
| Agent type | AOR eligible? | GCR required? |
|---|---|---|
| `consumer` | Yes | Yes |
| `agent` | Yes | Yes |
| `agency` | Yes | Yes |
| `affiliate` | No | No — Ethos always AOR; commission via existing system |
| Referral/Goosehead type | No | No — Ethos always AOR |

### Contracting statuses (agent-facing display)

| Internal status | Colour | What agent sees |
|---|---|---|
| Not initiated | Black | "You have not initiated contracting for the carrier" |
| Started | Blue | "You have started your contracting form. Please complete as soon as possible." |
| Submitted | Dark blue | "Your contracting/appointment request has been shared with the carrier." |
| Active / Contracted | Green | "You are contracted and appointed with the carrier for at least one state." |
| Inactive / Declined | Red | "The carrier marked your status inactive. Please complete the process to regain access." |
| Carrier Ineligible | Gray | "The carrier products are not available to you at the moment." |
| Terminated | Gray | "The carrier products are not available to you at the moment." |

Note: "Carrier Ineligible" and "Terminated" both display as "Not available" — the internal distinction is system-only.

### Carrier outbound feed (how Ethos sends contracting requests to carriers)
| Carrier | Method |
|---|---|
| TruStage | Email |
| LGA | Email to EthosLicensing@lgamerica.com |
| Spirit (Protective) | TBD |
| Sahara | TBD (XML discussions ongoing) |

TruStage does **not** send a data feed back to Ethos. Ethos assumes contracting is complete once DocuSign is signed, except for PA (Pennsylvania) states where carrier confirmation is required.

### Carrier launch status
| Carrier | Status |
|---|---|
| TruStage | Live (partial rollout; GFI rollout delayed) |
| Spirit (Protective) | Going live ~end of May 2025 |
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

## Key Systems

| System | Role |
|---|---|
| **AgentSync** | NPN verification, NIPR license check, Life LOA confirmation, appointment status check |
| **NIPR** | National Insurance Producer Registry — source of license data (24h refresh lag) |
| **DocuSign** | Carrier contracting form signing — triggers commission unblock on agent signature |
| **Retool** | Partner Ops tool — update contracting status, disable commission blocks, manage PA appointments manually |
| **SFDC (Salesforce)** | Stores contracting status; feeds to Par system |
| **Par system** | Core backend; source of truth for AOR and controlled policy status |
| **Ironclad** | Metadata storage for signed contracting forms (timestamp, PDF copy) |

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

---

## Terminology

| Term | Definition |
|---|---|
| **AOR** | Agent of Record — the agent whose NPN and signature appear on policy documents and carrier submissions |
| **GCR** | General Contracting Requirements — Ethos's carrier-agnostic onboarding form that feeds into carrier-specific contracting PDFs |
| **Contracting** | Carrier-level relationship establishment between agent and carrier |
| **Appointment** | State-level authorization from a carrier for an agent to sell in that state |
| **PA** | Pennsylvania — the only pre-appointment state at TruStage launch. Requires formal carrier approval before agent can sell there. Not "Pre-Authorized." |
| **Pre-Appointment State** | A state requiring formal carrier approval before an agent can sell there |
| **DocuSign** | E-signature platform used to sign carrier contracting PDFs — signing triggers commission unblock |
| **NIPR** | National Insurance Producer Registry — authoritative database of licensed insurance producers (24h refresh) |
| **AgentSync** | Third-party tool that queries NIPR and carrier appointment data |
| **LOA** | Line of Authority — specific license type (e.g., Life) within a state license. AOR checks for Life LOA specifically. |
| **NPN** | National Producer Number — unique identifier for each licensed insurance producer |
| **Michael Mould** | Ethos's internal AOR used on all policies before AOR migration began |
| **Ready for Carrier Transmission** | Policy status indicating submission is pending license/contracting validation; retried via background job |
| **Writing agent** | Agent with verified NPN via NIPR/AgentSync; can sell policies directly |
| **Referral agent** | Agent without verified NPN; can only refer clients, cannot sell |
| **Ethos AOR** | Ethos's placeholder agent (Michael Mould) used when writing agent is not yet contracted |
| **SITL** | Simplified Issue Term Life — a TruStage product; has specific blocked quoter state in PA |

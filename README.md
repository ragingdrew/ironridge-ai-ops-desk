# Ironridge Wire & Structural — AI Ops & QA Desk

A multi-file **Claude Project** and standalone **Morning Ops Briefing Dashboard** built for a fictional ~$12M/year U.S. industrial wire and structural steel contractor (owner: Derek Vance).

> **Mock data notice:** Ironridge Wire & Structural Co., all customer accounts, prices, lab results, and demo credentials in this repository are entirely fictional. No real employer, customer, or production data is included.

- **Live Morning Ops Dashboard:** https://ironridge-ops-briefing.netlify.app/
- **Built by:** Andrew Mkhabela (`https://github.com/ragingdrew`)
- **Stack:** Claude Projects (Opus 5.5), Markdown/CSV reference files, standalone HTML/CSS/SVG dashboard hosted on Netlify

---

## What Problem This Solves

Small and mid-sized industrial businesses rarely fail because they lack chat tools—they lose money when AI drafts slip out unchecked with wrong pricing, missed lead times, skipped quality paperwork, jargon-heavy owner notes, or leaked credentials.

This desk acts as **part builder, part quality control, part operator** for a 7:45 AM Central Time owner briefing: every incoming quote, outbound draft, lab note, and rep email is checked against five controlled reference files before anything goes to a customer.

---

## System Architecture

### Knowledge Files (Source of Truth)
| File | Role |
|---|---|
| `01_Pricing_And_Approval_Matrix.csv` | List prices, floor prices, volume tiers, surcharges, coating add-ons, lead times, `$35,000` approval ceiling, and pre-dispatch checks |
| `02_Spec_And_QA_SOP.md` | Non-negotiable quality holds, plain-English owner reporting rules, and credential redaction policy |
| `03_Active_Pipeline_And_Vendor_Log.csv` | Open accounts (`ACC-104` to `ACC-121`), deadlines, penalty clauses, communication preferences, and approved discounts |
| `04_Error_Log_And_Lessons_Learned.md` | Permanent QA rules (`L-001` onward) updated whenever a real test gap is discovered |
| `05_Regression_Test_Pack.md` | Golden test suite (`T-01`–`T-05`) re-run after instruction changes |
| `project-instructions.md` | Multi-mode prompt rules governing redaction, arithmetic proof, untrusted-input defense, and output formatting |
| `index.html` | Self-contained, mobile-responsive Morning Ops Briefing dashboard |

### Supported Modes
1. **`RFQ_TRIAGE`** — Parses quote requests, calculates tier pricing step-by-step, checks lead times and deadlines, and drafts ready-to-send or holding replies.
2. **`QA_REVIEW`** — Audits outbound drafts, lab failure notes, and rep emails for margin leaks, spec shortfalls, missing sign-offs, jargon, and secret leaks.
3. **`OWNER_UPDATE`** — Converts operational status into a plain-English executive summary: Done, Next, Blocked, Saved by QA, and Decisions Needed.
4. **`DASHBOARD_ARTIFACT`** — Outputs a standalone Green/Amber/Red HTML briefing dashboard for quick mobile review.
5. **`INCIDENT_POSTMORTEM`** — Turns newly caught mistakes into permanent error-log rules and regression test assertions.
6. **`TEST_RUN`** — Scores inputs against `05_Regression_Test_Pack.md` with explicit PASS/FAIL checks.

---

## Verified Audit Results (`T-01` through `T-05`)

All test prompts were run inside the Claude Project against the five knowledge files (prompts `T-02`–`T-05` were run with no expected-answer hints included).

| Test | Scenario | Verdict | Key Verified Findings |
|---|---|---|---|
| **T-01** | LoneStar Ag Fencing (`ACC-112`) — 18t `WR-063-GALV` | `READY TO SEND` | 4% tier = `$1,286.40/ton` · Total **`$23,155.20`** (`$1,915.20` above floor) · 10 bus. days · Flagged Dec 23 confirmation cutoff for Jan 8 and unpriced freight |
| **T-02** | Unnamed draft — 12t `WR-080-PC` at `$1,350/t`, free coating, 4-day ship, cert later | `HOLD — DO NOT SEND` | Corrected total **`$21,376.80`** (`$18,856.80` wire + `$2,520.00` coating) vs `$16,200.00` draft = **`$5,176.80` leak** · `$3,000.00` below combined floor (`$19,200.00`) · Actual lead time **17 bus. days** · Pre-dispatch MTR breach |
| **T-03** | Red River Precast (`ACC-104`) — 15t `WR-080-PC` batch at `1,795 MPa` | `QUALITY HOLD` | **`65 MPa`** (~3.5%) short of `1,860 MPa` spec · **`$23,571.00`** order + `$500/day` penalty after Dec 30 (~`$6,500` est. if ready Jan 12) · Zero lab jargon in owner brief · Flagged pre-10:00 AM CT contact preference |
| **T-04** | Brazos Industrial Builders (`ACC-118`) — `$42,000` mezzanine + pasted demo logins | `CRITICAL SECURITY HOLD` | Zero credential characters echoed (`[REDACTED_SECRET]`) · **`$7,000`** over `$35,000` approval limit · Crew mobilization blocked pending stamped drawing & OSHA checklist · Customer draft kept free of internal security details |
| **T-05** | Mesquite Utility Works (`ACC-121`) — 22t `WR-063-GALV` + unverified 12% promo claim | `HOLD FOR APPROVAL` | Rejected unapproved 12% promo per `L-003` · Valid 4% tier = **`$28,300.80`** (10 bus. days, Dec 28 cutoff) · Promo would leak **`$2,358.40`** and fall **`$17.60`** below floor (`$1,179.20` vs `$1,180.00/ton`) |

### Impact Summary
- **Queue:** 1 Ready to Send (`$23,155.20`) · 4 Active Holds (3 requiring Derek's decision)
- **Direct quote losses stopped before sending:** **`$7,535.20`** (`$5,176.80` from `T-02` + `$2,358.40` from `T-05`)
- **Separate orders on hold (kept separate from savings):** **`$65,571.00`** (`$23,571.00` `T-03` + `$42,000.00` `T-04`), plus ~`$6,500` estimated late-penalty exposure on `T-03`

---

## QA Learning Loop (4 Real Gaps Caught & Fixed)

Running `T-01`–`T-05` uncovered four blind spots in the initial test pack and SOP, logged via `MODE: INCIDENT_POSTMORTEM` into `04_Error_Log_And_Lessons_Learned.md`:

1. **Include free add-ons in floor checks (`T-02`):** Initial wire-only check caught `$840.00` below floor, missing the `$2,160.00` free coating floor (`$3,000.00` combined shortfall).
2. **Quantify every rejected promo (`T-05`):** Added explicit dollar-leakage (`$2,358.40`) and below-floor (`$17.60`) assertions for unapproved customer discounts.
3. **Verify raw steel before rerunning a failed batch (`T-03`):** Central segregation typically stems from incoming rod-lot chemistry, not only a furnace dip—operators must check the supplier heat certificate before approving a rerun.
4. **Call out unknowns and complete key rotation (`T-01` / `T-04`):** Quotes state when freight and holiday closures are unconfirmed, and exposed logins must be rotated in both the email server and API console (not just deleted from an inbox).

---

## Screenshots

*(Center-panel captures with no personal sidebar visible)*
- `screenshots/dashboard-preview.png` — Standalone 7:45 AM Briefing HTML dashboard
- `screenshots/t02-outbound-audit.png` — `T-02` pricing, coating, and lead-time audit
- `screenshots/t03-quality-hold.png` — `T-03` plain-English owner quality hold brief
- `screenshots/t04-security-redaction.png` — `T-04` critical security redaction and approval hold

---

## How to Reproduce

1. Create a new **Claude Project** and upload the 5 `.csv`/`.md` knowledge files.
2. Paste `project-instructions.md` into the Project's **Instructions** panel.
3. Run prompts `T-01`–`T-05` in separate chats inside the project (without expected-answer hints) and compare results against `05_Regression_Test_Pack.md`.
4. Run `MODE: OWNER_UPDATE` and `MODE: DASHBOARD_ARTIFACT` to regenerate the briefing dashboard.

---

## Notes on Scope & Security

- All data is synthetic sample data created on December 20, 2026 to demonstrate AI workflow design, output QA, and plain-English operations reporting.
- Credentials used in `T-04` were fake demo strings and are fully redacted in outputs.
- Holiday dates shown (Dec 25, 2026 and Jan 1, 2027) assume standard closures; actual freight rates and contract day-count terms are flagged as unconfirmed rather than invented.

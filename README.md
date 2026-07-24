# 📆 Prompt Library — Apparel Order Status Tracking & Buyer Follow-up (T&A)

> **Assessment 1 | Generative AI for Business**
> **Student:** Le Kim Ngan Thai
> **Business Field:** Apparel Manufacturing — Merchandising (Order Lifecycle: T&A Calendar Tracking & Buyer Follow-up)
> **Grounded in:** Merchandiser experience at Sae-A Trading Vietnam (full order lifecycle management for Old Navy/Gap Inc. across multiple factories)
> **Last updated:** 06 August 2026

---

## What This Library Does

This prompt library supports workflow automation across the **order tracking and buyer follow-up lifecycle** — from PO intake and T&A calendar setup, through milestone tracking and delay management, to buyer status communication and KPI reporting. It contains **10 documented, tested, and iterated prompts** organised by the business function they support.

Each prompt entry follows the same structure:
- The exact prompt text (with placeholders)
- The workflow task it supports
- The problem it solves
- Its automation potential
- Known risks and mitigations
- Version history and test results

---

## 📂 Folder Structure

```
prompt-library/
│
├── README.md                                  ← You are here (library index)
│
├── 01-order-intake-tna-setup/
│   ├── README.md                              ← Section overview
│   ├── P01-po-intake-structurer.md
│   ├── P02-tna-calendar-generator.md
│   └── P03-milestone-confirmation-drafter.md
│
├── 02-milestone-tracking/
│   ├── README.md
│   ├── P04-status-update-structurer.md
│   ├── P05-at-risk-delay-flagger.md
│   └── P06-delay-root-cause-summarizer.md
│
├── 03-buyer-communication/
│   ├── README.md
│   ├── P07-buyer-status-update-drafter.md
│   └── P08-delay-notification-recovery-drafter.md
│
└── 04-followup-kpi-reporting/
    ├── README.md
    ├── P09-followup-reminder-generator.md
    └── P10-otd-kpi-summary-generator.md
```

---

## 📊 Library Summary Table

| ID  | Prompt Name                          | Workflow                | Automation Level | Risk Level | Status       |
|-----|----------------------------------------|--------------------------|------------------|------------|--------------|
| P01 | Buyer PO → order intake structurer     | Intake & T&A setup       | Very High        | Low        | ✅ Tested     |
| P02 | T&A calendar milestone generator       | Intake & T&A setup       | High              | Medium     | ✅ Tested     |
| P03 | Milestone confirmation request drafter | Intake & T&A setup       | High              | Low        | ✅ Tested     |
| P04 | Milestone status update structurer     | Milestone tracking       | Very High         | Low        | ✅ Tested     |
| P05 | At-risk / delay flagger                | Milestone tracking       | High              | Medium     | ✅ Tested     |
| P06 | Delay root-cause summarizer            | Milestone tracking       | Medium            | Medium     | ✅ Tested     |
| P07 | Buyer status update drafter            | Buyer communication      | High              | Low        | ✅ Tested     |
| P08 | Delay notification & recovery drafter  | Buyer communication      | Medium            | High       | ✅ Tested     |
| P09 | Follow-up reminder generator           | Follow-up & reporting    | Very High         | Low        | ✅ Tested     |
| P10 | On-time delivery KPI summary generator | Follow-up & reporting    | Medium            | Medium     | ✅ Tested     |

**Automation levels:** Very High / High / Medium / Low

**Risk levels:** High (always needs human review) / Medium (spot-check recommended) / Low (can automate with audit)

---

## 🔗 Prompt Chaining Map

```
ORDER INTAKE CHAIN
P01 (PO intake structurer) → P02 (T&A calendar generator) → P03 (Milestone confirmation drafter)

MILESTONE TRACKING CHAIN
P03 (confirmed T&A) → P04 (Status update structurer) → P05 (At-risk flagger) → P06 (Delay root-cause summarizer)

BUYER COMMUNICATION CHAIN
P05/P06 → P07 (Buyer status update drafter) → P08 (Delay notification & recovery drafter)

FOLLOW-UP & REPORTING CHAIN
P04 → P09 (Follow-up reminder generator) → P10 (OTD KPI summary generator)
```

---

## ⚙️ Prompting Strategies Used

| Strategy | Prompts | Why chosen |
|----------|---------|------------|
| Role framing (merchandiser persona) | P01, P02, P03 | Anchors output to real order-lifecycle conventions rather than generic project-management language |
| Grounding constraint ("use only provided information", "flag rather than assume") | P01, P02 | Reduces hallucination risk — a wrong ex-factory date or fabricated lead time has direct cost/delay consequences |
| Structured field extraction | P01, P04 | Converts unstructured PO/factory updates into a consistent tracker format |
| Backward-scheduling logic | P02 | Reflects real T&A practice: milestones are built backward from the ex-factory date |
| Professional tone constraints for external communication | P03, P07, P08 | Buyer- and factory-facing prompts need consistent, courteous, firm tone since they go external |

---
## 📝 Iteration Evidence

All prompt versions are saved in this repository. See individual prompt files for version histories.
**Commit history = version log** — each commit message describes what changed and why.

| Prompt | Versions | Key improvement |
|--------|----------|------------------|
| P04 | v1.0 → v1.2 | Added missing-date safeguard so variance is never fabricated; correction time per update fell from ~5 min to under 1 min |
| P05 | v1.0 → v1.2 | Added numeric "at risk" thresholds + mandatory confidence note; stopped the model asserting delay as fact |
| P08 | v1.0 → v1.2 | Constrained recovery options to a pre-approved list after v1.1 proposed reducing QC checks — the highest-stakes fix in the library |
| P10 | v1.0 → v1.2 | Added exclusion rule for incomplete records; OTD % went from 12 points inflated (94% vs. true 82%) to an exact match |
| P01, P02, P03, P06, P07, P09 | v1.0 | Tested once; stable on first pass, no further iteration needed to date |

---

## 📖 References

- Anthropic (2025). *Prompt Engineering Overview.* docs.claude.com
- Luthra, S. et al. (2020). *Chapter 6 — Cost of Quality.* (course text, La Trobe BUS4005 context)
- MIT Sloan (2025). *Prompt Engineering is So 2024 — Try These Prompt Templates Instead.*

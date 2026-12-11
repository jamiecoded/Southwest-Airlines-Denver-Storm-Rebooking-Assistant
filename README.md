# Denver Storm Rebooking Assistant — Specification

This repository contains the product and technical specification (`REBOOKING_SPEC.md`) for the Southwest Airlines Denver Storm Rebooking Assistant.

## Key Prompt Excerpt
> **Confirmed Product & UX Decisions:**
> - **Human-in-the-Loop Split:** Assistant automatically filters valid flights (Clauses 2.1–2.4), evaluates `waiver_eligible` directly (Clauses 1.3–1.4), flags out-of-window/alternate-airport escalations (Clauses 2.5, 4.3), and pre-fills closing notes (`STORM WAIVER DEN NOV26`, Clause 3.6). The agent must explicitly confirm final flight selection, split-party sign-off, fare-difference quotes/collection on non-covered bookings (Clause 4.1), and final booking commit.
> - **Split-Party Rules:** Always check for a later eligible flight that accommodates the full party before recommending a split. On a split, keep all minors together with a supervising adult on the larger block of seats and leave the choice of which adult flies solo to the agent and family.

## Verification Against Waiver Bulletin & Changes Made
- **Checked & Verified:** Audited all flight filters, fare-difference calculations, and documentation strings against the *Storm Travel Waiver Fare Rules Bulletin (November 2026)* (Clauses 1.1–4.4), confirming that `waiver_eligible` is read directly without re-assessing station/date rules (Clause 1.4) and loyalty tier does not alter fare treatment (Clause 4.2).
- **Changed / Rejected:** Rejected fully automated booking commits and automatic minor-separation splits; enforced a mandatory check for full-party seating on later flights first and added a strict 900–1,100 word cap with exact file naming (`REBOOKING_SPEC.md`).

# Product & Technical Specification: Southwest Airlines Denver Storm Rebooking Assistant

## 1. Problem Statement & Target Metrics
During the November 2026 Denver snowstorm, contact center agents spend a clean mean of **14.4 minutes** per call across 58 valid call logs (`Denver storm rebooking: where the time goes`; `CL-001`–`CL-060`). Three bottlenecks consume **74% of handle time**:
- **Find Open Flights (5.41 min / 38%):** Agents page through seat availability one flight at a time and track flight numbers on sticky notes (`INT-ROSALIND-01, 00:01:09`, `00:02:35`).
- **Check Waiver Rules (3.03 min / 21%):** Agents repeatedly switch screens to verify `waiver_eligible` and re-read bulletin clauses for `Anytime` and `Business Select` fares (`INT-ROSALIND-01, 00:05:44`, `00:07:05`).
- **Reseat Party (2.18 min / 15%; spikes to 6.8–8.4 min):** Split-party calls stall floor leads and inflate queue wait times (`INT-ROSALIND-01, 00:15:53`).
- **Target Impact:** Eliminate the **11–15 screen switches** per call (`INT-ROSALIND-01, 00:02:35`–`00:03:27`) and cut manual flight lookup, waiver reading, and closing note typing (**1.80 min / 13%**) via a unified single-screen workspace.

---

## 2. Data Inputs & Schema Mapping
The assistant ingests records from `cancelled_bookings_denver_storm.csv` and `flight_seat_availability.csv` (Bulletin p. 1) alongside active PNR passenger metadata:

| Source File | Field Name | Assistant Logic & Policy Mapping |
| :--- | :--- | :--- |
| `cancelled_bookings_denver_storm.csv` | `waiver_eligible` | Authoritative boolean flag; agent never re-assesses station/date eligibility (Clauses 1.3–1.4). |
| `cancelled_bookings_denver_storm.csv` | `fare_class` | Determines standard fare-difference/refund rules when `waiver_eligible = false` (Clause 4.1). |
| `cancelled_bookings_denver_storm.csv` | `fare_paid_usd` | Carries over unchanged in USD on waiver-eligible bookings (Clause 3.2); baseline for non-waiver diffs. |
| `cancelled_bookings_denver_storm.csv` | `earliest_acceptable_departure` | Hard lower bound for eligible `departure_datetime` filtering (Clause 2.4). |
| `flight_seat_availability.csv` | `flight_status` | Filters out `cancelled`; permits `scheduled` and `delayed` with risk badge (Clause 2.3). |
| `flight_seat_availability.csv` | `departure_datetime` | Must fall within 18–23 Nov 2026 inclusive and $\ge$ `earliest_acceptable_departure` (Clauses 2.1, 2.4). |
| `flight_seat_availability.csv` | `fare_class_open` | Ignored for waiver price/benefits (Clause 3.3); used to price non-waiver fare differences (Clause 4.1). |

---

## 3. Functional Requirements & Rules Engine

### A. Multi-Flight Inventory Search & Filtering
- Query all open seats simultaneously rather than single-flight paging (`INT-ROSALIND-01, 00:01:09`).
- **Hard Filters:** Retain only flights matching the original origin/destination airport pair (Clause 2.2), `flight_status != cancelled` (Clause 2.3), `departure_datetime` within **18–23 November 2026 inclusive** (Clause 2.1), and `departure_datetime >= earliest_acceptable_departure` (Clause 2.4).
- **Connections:** For multi-leg bookings (e.g., DEN–MDW–BWI), enforce minimum connection buffer times into the connecting hub (`INT-ROSALIND-01, 00:00:20`).

### B. Waiver & Fare Calculation Engine
- **Eligible (`waiver_eligible = true`):** Display **$0 fare difference** and **$0 change/same-day fees** regardless of `fare_class_open` or party split (Clauses 3.1, 3.3–3.5). Carry over `fare_paid_usd` and original fare-class benefits (Clauses 3.2–3.3).
- **Non-Covered (`waiver_eligible = false`):** Ignore loyalty tier (`None`, `A-List`, `A-List Preferred`) per Clause 4.2. Calculate the exact fare difference to collect if the open fare on the new flight is higher across `Wanna Get Away`, `Wanna Get Away Plus`, `Anytime`, and `Business Select`, displaying standard refundability rules (Clause 4.1).

### C. Split-Party & Family Seating Engine
- **Order of Operations:** Always search for and display the earliest eligible flight accommodating the **entire party together** before recommending a split (Clause 3.5). Present the keep-together flight and split-flight pair side-by-side (`INT-ROSALIND-01, 00:16:36`).
- **Safe Minor Grouping:** Never assign a minor to a solo flight or separate children from a supervising adult. On a split (e.g., party of 4 with 3 seats on the next flight), default all minors plus one supervising adult to the larger seat block—highlighting seat adjacency (`INT-ROSALIND-01, 00:12:15`)—and assign the remaining adult to the solo seat on the later flight.

### D. Out-of-Scope Detection & Note Pre-Fill
- **Escalation Triggers:** Automatically flag alternate-airport requests, rebooking requests after **23 November 2026**, or travel outside **18–23 November 2026** for manual Revenue Management review (Clauses 2.5, 4.3).
- **Auto-Drafted Closing Notes:** Populate old/new flight numbers, rebooking timestamp, promised vouchers (`INT-ROSALIND-01, 00:03:45`), cross-linked confirmation numbers for split bookings (`INT-ROSALIND-01, 00:14:34`), and the exact line `STORM WAIVER DEN NOV26 <original confirmation number>` on each rebooked flight when `waiver_eligible = true` (Clause 3.6; omitted when `false` per Clause 4.4).

---

## 4. Agent Workspace UI & Interaction Flow
A single-screen console replaces switching across booking, seat, fare, and waiver screens (`INT-ROSALIND-01, 00:02:35`):
1. **Left Pane (Booking & Waiver Banner):** Displays party size, minor flags, connection constraints, `earliest_acceptable_departure`, `waiver_eligible` badge, and pre-calculated fare treatment.
2. **Center Pane (Ranked Options & Split Comparison):** Lists valid keep-together flights and side-by-side split-party pairings with `delayed` weather badges and seat-adjacency indicators.
3. **Right Pane (Confirm & Commit Drawer):** Houses the editable closing note and explicit human-in-the-loop confirmation checkboxes.

**Suggest vs. Confirm Checkpoints:**
- **Assistant Suggests Automatically:** Valid flight options, side-by-side split itineraries with default adult/minor grouping, waiver/fare-difference math, Revenue Management flags, and draft notes.
- **Agent Confirms Explicitly:** Final itinerary selection with passenger (especially `delayed` flights), customer sign-off on splits and which adult flies solo, floor-lead escalation for gate seat shuffling (`INT-ROSALIND-01, 00:13:43`), fare-difference quoting/collection on `waiver_eligible = false` bookings, discretionary hotel vouchers, cross-linked PNR verification, and final commit.

---

## 5. Edge Cases & Escalation Matrix

| Scenario | Trigger Condition | Assistant Action | Agent / Escalation Action |
| :--- | :--- | :--- | :--- |
| **Delayed Flight Option** | `flight_status = delayed` (Clause 2.3) | Include in ranked results with prominent weather-risk badge (`INT-ROSALIND-01, 00:12:52`). | Review risk with passenger; confirm acceptance before commit. |
| **Non-Adjacent Family Seats** | Open seats on flight are rows apart (`INT-ROSALIND-01, 00:12:15`) | Flag non-adjacent layout; surface keep-together later flight and safe split option side-by-side. | Confirm split/solo adult with family, or message floor lead for gate seat shuffle (`INT-ROSALIND-01, 00:13:43`). |
| **Non-Waiver Pushback** | `waiver_eligible = false` & higher open fare (Clause 4.1) | Display exact fare difference to collect; omit `STORM WAIVER` note (Clause 4.4). | Quote price, collect payment, or message floor lead if customer disputes (`INT-ROSALIND-01, 00:07:05`). |
| **Alternate Airport** | Arrival/departure airport differs from original (Clause 2.2) | Block self-service commit; raise Revenue Management escalation banner (Clause 2.5). | Transfer case to Revenue Management for manual review. |
| **Out-of-Window Request** | Request > 23 Nov or travel outside 18–23 Nov 2026 (Clauses 2.1, 2.5) | Block self-service commit; flag date violation (Clauses 2.5, 4.3). | Transfer case to Revenue Management for manual review. |
| **Split-Party Linking** | Party booked across 2+ flights (Clause 3.5) | Pre-fill cross-linked confirmation numbers and `STORM WAIVER DEN NOV26` on each PNR (Clause 3.6). | Verify both booking numbers before commit to prevent gate separation (`INT-ROSALIND-01, 00:14:34`). |

---

## 6. Acceptance Criteria & Verification Plan
Verify system compliance against `Storm Travel Waiver Fare Rules Bulletin` and call scenarios in `CL-001`–`CL-060`:
- **AC-1 (Date & Time Bounds):** 100% of suggested flights depart between 18–23 Nov 2026 inclusive, have `flight_status != cancelled`, and satisfy `departure_datetime >= earliest_acceptable_departure` (Clauses 2.1, 2.3–2.4).
- **AC-2 (Waiver Fidelity):** Bookings with `waiver_eligible = true` always display $0 fare difference/change fees and append `STORM WAIVER DEN NOV26 <original confirmation number>` to every rebooked flight note (Clauses 3.1, 3.4, 3.6); `waiver_eligible = false` bookings calculate Section 4 fare differences ignoring loyalty tier and omit the waiver string (Clauses 4.1–4.2, 4.4).
- **AC-3 (Family Split Safety):** For parties with minors where inventory forces a split (e.g., 4 passengers, 3 seats), the assistant displays a keep-together later option first and never places a minor on a solo booking without a supervising adult (Clause 3.5; `INT-ROSALIND-01, 00:12:52`).
- **AC-4 (Escalation Blocking):** Alternate-airport and out-of-window requests cannot be committed in-tool and trigger Revenue Management handoff prompts (Clauses 2.2, 2.5, 4.3).
- **AC-5 (Human-in-the-Loop Commit):** No PNR modification, payment charge, or floor-lead message executes without explicit agent confirmation.
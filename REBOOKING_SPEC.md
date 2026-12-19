# REBOOKING_SPEC.md: Denver Storm Rebooking Assistant

Sources: Bulletin = Storm Travel Waiver Fare Rules Bulletin (15 Nov 2026); CL-nnn = call logs CL-001 to CL-060; INT = INT-ROSALIND-01 (agent recollection; logs win on conflict).

## 1. Purpose, scope, non-goals

An assistant for Southwest Airlines contact center agents rebooking customers whose flights the Denver snowstorm cancelled (waiver in force 15 to 23 November 2026, Bulletin 1.5). It searches across the booking, seat and fare screens, applies the Bulletin, and drafts notes.

Non-goals: confirming bookings, holding seats, moving other passengers, speaking to customers, re-assessing eligibility (Bulletin 1.4), alternate airports, vouchers.

## 2. Evidence baseline

Computed from the 60 logged calls. Minutes per call, averaged.

| Measure | All (60) | Rebooked (49) | Split party (6) |
|---|---|---|---|
| Find open flights | 5.44 | 5.07 | 7.50 |
| Check waiver rules | 2.99 | 2.94 | 2.88 |
| Reseat party | 2.22 | 1.41 | 7.58 |
| Confirm and notify | 1.97 | 1.87 | 2.58 |
| Document booking | 1.81 | 1.77 | 1.85 |
| Total handle time | 14.34 | 13.11 | 22.40 |
| Hold time | 3.48 | 2.62 | 8.83 |
| Screens switched | 11.2 | 9.6 | 20.7 |

- Split calls are 10% of calls, 15.6% of handle time and 25.4% of hold time.
- Waiver step: 2.59 minutes when eligible, 4.58 when not (12 calls).
- Interview estimated 35 to 40 minutes for a split (INT 00:15:16); logs show 22.4 on average, 25.1 maximum.
- Gaps: timers missing on CL-022, 029, 041, 055; the CSV has no fare class column.

## 3. Assistant behaviors

**Design decisions** (product choices, not Bulletin rules)
- D1 Agent control. The assistant searches, filters and drafts. It never confirms, holds seats, moves passengers or contacts the customer.
- D2 Together first. Whole-party options come before any split.
- D3 Safe splits only. No child travels alone on any leg of any option, and the assistant never shows an option that breaks this. The Bulletin sets no age (Q1). Interim rule: any traveler not confirmed as an adult needs an adult on the same flight; the agent confirms ages.
- D4 Family decides. Options are shown neutrally; none is pushed against a refusal (CL-052).

**3.1 Flight filtering.** Offer only flights with the same origin and destination (2.2), status not cancelled (2.3), departing at or after earliest_acceptable_departure (2.4) and between 18 and 23 November inclusive (2.1). Label delayed flights with their status (INT 00:12:52). This replaces paging through flights (INT 00:02:06; CL-016, CL-054).

**3.2 Split-party options.** Show up to three options side by side, ordered: whole party on one flight, then one split, then further splits. Every leg meets 3.1 (Bulletin 3.5) and D3. Show departure times, the last traveler's wait, and whether seats are adjacent (INT 00:16:36; CL-004, 018, 039).

**3.3 Fare treatment, waiver_eligible = true.** State no fare difference in either direction (3.1), original fare_paid_usd carried over (3.2), fare class need not match (3.3), no change fees (3.4), and no penalty to any member of a split (3.5). Do not re-read or re-assess eligibility (1.4; INT 00:06:42).

**3.4 Fare treatment, waiver_eligible = false.** Say "Section 4, not the waiver" (1.3). Compute the difference from fare_paid_usd and the open fare; it is collected only if higher (4.1). Loyalty tier changes nothing (4.2). Section 3 never applies (CL-003, 019, 023, 058, 059).

**3.5 Documentation.** For eligible bookings draft "STORM WAIVER DEN NOV26" plus the original confirmation number (3.6), on every rebooked flight of a split. Never for non-covered bookings (4.4). There is one line only, with no connecting-itinerary variant (CL-015, 006, 008, 027, 030, 048). Also draft old and new flight numbers, and cross-reference each split booking number in the other's note (INT 00:14:34).

**3.6 Out-of-scope routing.** Do not process alternate-airport requests (2.2), travel outside 18 to 23 November (2.1) or requests after 23 November. Route them to Revenue Management for manual review and tell the agent (2.5, 4.3). Example: CL-012, HOU requested instead of DAL.

## 4. Agent confirmation points

The assistant drafts; the agent decides each of these.

- **Customer's choice of option.** D4; the customer may refuse a split (CL-052; INT 00:12:52).
- **Ages and who flies on which flight.** The Bulletin has no ages; D3.
- **Seat moves.** Needs a lead and the gate; seats cannot be held or moved by the assistant (INT 00:13:43).
- **Live availability before confirming.** Seat screens refreshed mid-call (CL-009, 028, 032).
- **Read-back of cross-linked booking numbers.** A wrong link separates a family (INT 00:14:34).
- **Disputes and refunds.** Lead or supervisor decides (CL-013, 042); refund rules undefined (Q4).
- **Promises such as vouchers.** Outside the Bulletin (INT 00:03:45).
- **Screen conflicts.** The assistant flags, never picks (CL-051).
- **Connection fit.** The Bulletin is silent; the assistant ranks, the agent verifies (INT 00:00:20).
- **Named approver in notes.** A human fact (INT 00:14:34).

## 5. Data fields and assumptions

All unverified: the two files the Bulletin names were not provided.

- cancelled_bookings_denver_storm.csv (named): waiver_eligible, fare_class, fare_paid_usd, earliest_acceptable_departure.
- flight_seat_availability.csv (named): flight_status, departure_datetime, fare_class_open.
- Assumed, not named: party size, origin, destination, original confirmation number, onward connection, traveler ages, seats open and adjacency per flight.

## 6. Open questions

- Q1 Child definition and age. Owner: contact center operations, policy.
- Q2 Is lead approval required for a split? Bulletin silent; notes record an approver (INT 00:14:34).
- Q3 Fare treatment for splits of non-covered bookings; Section 4 is silent. Until answered, flag to the agent.
- Q4 Refund of unused value: "standard rules" are undefined (4.1).
- Q5 Source and rule for connection fit.
- Q6 Which screen is authoritative when fare class differs (CL-051)?
- Q7 Exact note format and template: interview says none exists (INT 00:03:45), CL-037 says one would not load, CL-008 rejected a format.

## 7. Success metrics

Baselines from the logs; targets to be set by owners.

| Metric | Baseline |
|---|---|
| Average handle time | 14.34 min |
| Find open flights | 5.44 min |
| Screens switched | 11.2 |
| Hold time | 3.48 min |
| Split-party handle time | 22.40 min |
| Waiver step, non-eligible | 4.58 min |
| Options with an unaccompanied child | 0 allowed |

## 8. Traceability

| Rule | Source | Evidence | Owner (proposed) |
|---|---|---|---|
| Flight filtering | Bulletin 2.1 to 2.4 | INT 00:02:06; CL-016, 054 | Pricing and Waiver Policy |
| Split legs meet Section 2 | Bulletin 3.5 | CL-004, 018, 039 | Pricing and Waiver Policy |
| Together-first ordering | D2 | INT 00:16:36 | Product |
| No child alone | D3 | None; Bulletin silent | Contact center operations |
| Family has final say | D4 | CL-052; INT 00:12:52 | Product |
| Eligible fare treatment | Bulletin 3.1 to 3.4 | INT 00:06:42; waiver step 2.59 min | Pricing and Waiver Policy |
| No eligibility re-assessment | Bulletin 1.4 | CL-051 | Pricing and Waiver Policy |
| Non-eligible: Section 4 | Bulletin 1.3, 4.1, 4.2 | CL-003, 019, 058 | Pricing and Waiver Policy |
| Documentation line | Bulletin 3.6, 4.4 | CL-006, 008, 015, 048 | Pricing and Waiver Policy |
| Cross-linked split notes | D1 | INT 00:14:34 | Contact center operations |
| Route out-of-scope requests | Bulletin 2.5, 4.3 | CL-012 | Revenue Management |
| Agent confirms options | D1, D4 | INT 00:12:52 | Product |
| Seat moves need a lead | D1 | INT 00:13:43 | Contact center operations |
| Re-check live availability | D1 | CL-009, 028, 032 | Contact center operations |
| Disputes and refunds | Bulletin 4.1 | CL-013, 042 | Contact center operations |
| Screen conflicts flagged | D1 | CL-051 | Product |

# Prompt notes

## How the spec was produced
Claude was given three sources (the waiver bulletin, 60 call logs, one agent interview) and a prompt asking for REBOOKING_SPEC.md.

## Decisions fixed in the prompt
1. Agent stays in control of every booking; the assistant searches, filters, drafts and flags.
2. Keep the party together first.
3. Any split must be safe: no child alone on any leg. The bulletin sets no age, so this is an open question with a conservative interim rule.
4. The family has the final say.

## Length limit
Body 1,900 words max, with per-section budgets (Purpose 120, Evidence 250, Behaviors 700, Confirmation points 300, Data fields 150, Open questions 200, Metrics 120). Traceability table capped at 20 rows and 15 words per cell. Open questions and design decisions are never cut.

## Result
Body is about 1,050 words; traceability table has 16 rows.

## Method notes
- Statistics were computed from the CSV, not taken from the interview.
- Interview minutes are one agent's recollection; where they conflict with the logs, the logs win (e.g. split calls: about 22 minutes logged vs 35 to 40 recalled).
- Not verified: the two data files the bulletin names were not available.

# PERSONAL-PLAN

A universal, repeatable workflow for researching one person's career and producing a strategic, trend-grounded development plan. This is not a one-off report generator — it's a methodology you can run cold, on anyone, from a junior engineer weighing a lateral move to an executive considering a career change.

**PERSONAL-PLAN is the sibling repo to [STARTUP_PLAN](https://github.com/airwaves18244/STARTUP_PLAN)**, which does the analogous thing for business ideas. Both share the same discipline: numbered files, one methodology file that's executable cold, cost-routed model selection, and a single grounding web search instead of subagent sprawl. Where STARTUP_PLAN evaluates a business, PERSONAL-PLAN evaluates a person.

## The Unit of Work

**One person → one run → one dated plan.**

Every run produces a self-contained, timestamped directory under `people/<slug>/` (e.g. `people/jane-doe-2026-07/`) containing that person's filled intake, all intermediate analysis artifacts, and a final 90-day-sprint action plan. Runs are independent — nothing is shared across people except the methodology itself. Re-running for the same person later (a checkpoint, a life change, a new attempt) creates a fresh dated directory or appends to the living review log, never overwrites history.

## Prerequisites

- **Access to `../STARTUP_PLAN/01-TRENDS.md`.** This workflow does not re-derive macro labor-market trends from scratch — it reuses the 1-year and 3-year forecasts already researched and paid for in STARTUP_PLAN. Clone or check out STARTUP_PLAN as a sibling directory before starting Phase 2.
- **The person completes `02-INTAKE-TEMPLATE.md`.** This workflow runs on self-reported evidence, not scraped profiles or third-party inference. The person must be willing to answer structured questions about their history, achievements, constraints, and aspirations — including furnishing a concrete instance for every claimed strength.

## Quickstart (5 Steps)

1. **Copy the intake template.** Duplicate `02-INTAKE-TEMPLATE.md` into a new `people/<slug>/10-PROFILE.md` (slug = `firstname-lastname-YYYY-MM`).
2. **The person fills it out.** Every required section (Identity, Career History, Education, Achievements & Evidence, Strengths & Interests, Constraints, Aspirations) must be complete before the run starts; vague answers get kicked back for a concrete instance.
3. **Run the 7-phase workflow** described in `01-WORKFLOW.md`, phase by phase, using the model + effort routing table so cost is spent only where reasoning quality changes the outcome.
4. **The human picks options at the decision gate (Phase 4).** The workflow generates a 3-tier spectrum of options (safe / stretch / moonshot) — it does not pick one for you. Risk appetite belongs to the person, not the process.
5. **Receive the dated action plan.** The final deliverable, `15-ACTION-PLAN.md`, lays out 90-day sprints across a 12-month horizon with SMART goals, proof projects, positioning moves, and review checkpoints — plus a living `16-REVIEW-LOG.md` to track progress against it.

## File Map

```
PERSONAL-PLAN/
├── README.md                     # What this repo is, prerequisites, 5-step quickstart, link to STARTUP_PLAN
├── 01-WORKFLOW.md                # Master methodology: phases, model routing table, checklist, quality bars
├── 02-INTAKE-TEMPLATE.md         # Blank person-profile form; copied per person, filled by them
├── 03-TRENDS-BRIDGE.md           # How to consume ../STARTUP_PLAN/01-TRENDS.md + the one career-delta search recipe; baked-in 2026 labor-market facts
├── 04-SCORING-RUBRIC.md          # Option-scoring criteria, weights, tier probability bands, veto rules
├── templates/
│   ├── T1-CAREER-READ.md         # Skeleton: trajectory narrative, revealed strengths, achievement evidence table
│   ├── T2-TREND-EXPOSURE.md      # Skeleton: person's field mapped to 1yr/3yr trends, professionalised-vs-democratised call
│   ├── T3-OPTIONS.md             # Skeleton: 3-tier option spectrum with scores, probabilities, trade-offs
│   ├── T4-GAP-PLAN.md            # Skeleton: per-option gap analysis, 3–5 critical gaps, ROI-sequenced
│   └── T5-ACTION-PLAN.md         # Skeleton: 90-day sprints, SMART goals, positioning moves, review checkpoints
└── people/
    └── <slug>/                   # e.g. people/jane-doe-2026-07/
        ├── 10-PROFILE.md         # Filled intake (validated)                — Phase 0 output
        ├── 11-CAREER-READ.md     # Trajectory + revealed strengths          — Phase 1 output
        ├── 12-TREND-EXPOSURE.md  # Role mapped onto trends + delta search   — Phase 2 output
        ├── 13-OPTIONS.md         # Scored 3-tier options + decision record  — Phase 3 output (+ gate record)
        ├── 14-GAP-PLAN.md        # Sequenced critical gaps per option       — Phase 5 output
        ├── 15-ACTION-PLAN.md     # 90-day sprints, SMART goals              — Phase 6 output — the deliverable
        └── 16-REVIEW-LOG.md      # Checkpoint reviews appended over time    — living file, initialized in Phase 7
```

## Design Philosophy

- **Cost-routed models.** Expensive, high-effort reasoning is reserved for the two phases where it actually changes the outcome — synthesizing a person's revealed strengths (Phase 1) and inventing/scoring real options (Phase 3). Everything mechanical (field validation, transcription, traceability checks) runs on cheap models. See `01-WORKFLOW.md` §"How model routing works" for the full breakdown.
- **Evidence over claims.** Self-reported strengths are inputs to verify, not facts to accept. The intake forces a claim+instance pair for every strength and achievement; the workflow privileges *revealed* behavior (what someone actually did, and what they chose when free to choose anything) over what they say about themselves.
- **Honest probabilities.** Every option carries a probability range, not false precision — safe options land ≥70%, stretch options 30–60%, moonshot options 5–25% — and each estimate comes with a named load-bearing assumption and the earliest signal that would prove it wrong.
- **Trend-grounded.** No option is scored in a vacuum. Every candidate is checked against real 1-year and 3-year labor-market forecasts (reused from STARTUP_PLAN, refreshed with a single targeted search), and every plan carries a mandatory AI-fluency check given how fast that skill premium is moving.
- **The human owns the risk decision.** The workflow's job is to surface a well-scored, honestly-probabilized spectrum of options — not to pick a winner. The person chooses which tier(s) to pursue at the Phase 4 decision gate; the workflow only computes gap analysis and action plans for what they actually chose.

## Status

This repo currently contains the methodology and templates only. The next session will run this workflow end-to-end on a real person, producing the first `people/<slug>/` directory as a worked example.

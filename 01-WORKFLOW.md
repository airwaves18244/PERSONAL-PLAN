# 01-WORKFLOW — Master Methodology

This is the one file that must be executable cold: given a filled intake and access to `../STARTUP_PLAN/01-TRENDS.md`, an operator (human or agent) should be able to run this workflow start to finish without needing any other context. It defines seven phases, a model-routing table that puts expensive reasoning only where it earns its keep, and a step-by-step checklist with quality bars and decision gates for every phase.

## Overview

The workflow takes one person's self-reported career profile and turns it into a dated, actionable 12-month plan. It moves through intake validation, a synthesis of the person's actual trajectory and revealed strengths, grounding against real labor-market trends, generation and honest scoring of a 3-tier option spectrum, a human decision gate, gap analysis sequenced by learning ROI, and finally a 90-day-sprint action plan — closing with a QA pass and the initialization of a living review log. Every phase writes exactly one artifact (except Phase 4, which appends to Phase 3's artifact, and Phase 7, which both verifies everything and creates the review log). Nothing proceeds past a failed gate.

## The 7 Phases

| # | Phase | Input | Activity | Output artifact |
|---|-------|-------|----------|-----------------|
| 0 | Intake & Validation | Raw answers to `02-INTAKE-TEMPLATE.md` | Normalize into schema; check required fields; flag vague answers (demand an evidence instance); STOP if gate fails | `10-PROFILE.md` |
| 1 | Career Read | `10-PROFILE.md` | Synthesize trajectory: arc, inflection points, *revealed* strengths (inferred from achievements), revealed interests (what they chose when free), transferable-asset inventory | `11-CAREER-READ.md` |
| 2 | Trend Grounding | `11-CAREER-READ.md` + `../STARTUP_PLAN/01-TRENDS.md` + `03-TRENDS-BRIDGE.md` | Map role family onto 1-yr (mid-2027) & 3-yr (mid-2029) forecasts; classify role professionalised vs democratised; run ONE delta web search for field-specific labor signals | `12-TREND-EXPOSURE.md` |
| 3 | Option Generation & Scoring | Career read + trend exposure + constraints | Generate 6–9 candidates; score via `04-SCORING-RUBRIC.md`; assign tiers (2–3 safe/adjacent, 2–3 stretch, 1–2 moonshot); honest probability ranges, trade-offs, load-bearing assumption each | `13-OPTIONS.md` |
| 4 | Decision Gate (human) | `13-OPTIONS.md` | Person selects ≤1 option per tier (min 1) or kills a tier; record choice + reasons in appendix | Decision record appended |
| 5 | Gap Analysis & Sequencing | Selected options + profile | plan→identify→measure→act; separate critical gaps from nice-to-haves; cap 3–5 critical per option per milestone; sequence by learning ROI; always evaluate AI-fluency gap | `14-GAP-PLAN.md` |
| 6 | Action Plan | `14-GAP-PLAN.md` + constraints | SMART goals inside 90-day sprints over 12-month horizon; three workstreams/sprint: learning, proof projects, positioning; review checkpoints + kill/pivot criteria | `15-ACTION-PLAN.md` |
| 7 | QA & Review Setup | All artifacts | Coherence pass (plan closes critical gaps? each SMART goal traces to gap + trend?); init `16-REVIEW-LOG.md` with checkpoint dates (30/90/180/365) and re-ask questions | Verified plan + `16-REVIEW-LOG.md` |

## Per-Phase Model + Effort Routing

| Phase | Model | Effort | Rationale |
|-------|-------|--------|-----------|
| 0 Intake & Validation | Haiku | low | Field checking/normalization is mechanical; the gate is a checklist, not a judgment call. |
| 1 Career Read | Fable 5 | high | Inferring revealed strengths & arc from noisy self-report is the first high-stakes synthesis; errors here poison every downstream phase. |
| 2 Trend Grounding | Sonnet | medium | Mapping a role onto an existing trends doc plus one search is structured analysis, not open-ended judgment. |
| 3 Option Generation & Scoring | Fable 5 | high | Option invention, trade-off reasoning, and honest probability calibration are the core value of the whole workflow. |
| 4 Decision Gate | human | — | The person decides. Haiku may transcribe the record; no model makes the choice. |
| 5 Gap Analysis & Sequencing | Fable 5 | medium | Critical-vs-nice-to-have triage and ROI sequencing need judgment, but scope is now narrow (selected options only). |
| 6 Action Plan Drafting | Sonnet | medium | Translating already-sequenced gaps into SMART goals and sprint tables is disciplined drafting, not the invention work of Phase 3. |
| 7 QA & Review Setup | Sonnet | low | Traceability checking is systematic; escalate to Fable 5/high only if an incoherence is found that needs re-judgment. |

### How model routing works

Fable 5 at high effort is used exactly twice: **Phase 1** (career read) and **Phase 3** (option generation & scoring) — the two places where reasoning quality directly changes the outcome, because errors here are either invisible (a misread strength) or expensive (a miscalibrated probability). Fable 5 appears once more at **medium** effort in **Phase 5** (gap analysis), where the scope has already been narrowed by the human decision gate, so the judgment required is real but bounded. Every other phase runs on Sonnet or Haiku: Phase 0 and Phase 4's transcription are mechanical (Haiku), and Phases 2, 6, and 7 are structured analysis or disciplined drafting against a document that's already been decided (Sonnet). The shape of the cost curve is deliberate: two expensive high-effort calls, one moderate call, and everything else cheap — expensive reasoning is rare and reserved for genuine judgment, not spent by default.

## Checklist — Run This Step By Step

### Phase 0 — Intake & Validation
*Model: Haiku, low effort*

- [ ] Copy `02-INTAKE-TEMPLATE.md` to `people/<slug>/10-PROFILE.md`.
- [ ] Confirm all required sections are present: Identity & Context, Career History, Education & Credentials, Achievements & Evidence (3–7 items), Strengths & Interests, Constraints (quantified), Aspirations.
- [ ] For every claimed strength, confirm a concrete instance is attached — not just an assertion.
- [ ] For every achievement, confirm all four sub-fields are filled: what happened, specific contribution, measurable outcome, what it proves.
- [ ] Confirm constraints are quantified: financial runway in months, minimum acceptable income, hours/week available, risk appetite (1–5 + one sentence), non-negotiables listed.
- [ ] Flag any vague answer and send it back for a concrete instance before proceeding — do not infer or fill gaps yourself.
- [ ] Note whether Optional section H (AI-tool usage today) was left empty; if so, flag that Phase 5 must treat AI-fluency as a critical gap by default.

**Gate Q0 — Intake Validation**
> Are all required fields present, are all strengths and achievements backed by a concrete instance, and are all constraints quantified?
- **Pass** → normalize and save as `10-PROFILE.md`, proceed to Phase 1.
- **Fail** → STOP. Return specific, itemized requests for missing evidence to the person. Do not proceed on partial or inferred data.

---

### Phase 1 — Career Read
*Model: Fable 5, high effort*

- [ ] Read `10-PROFILE.md` in full.
- [ ] Synthesize the trajectory arc: where they started, the inflection points, and the through-line (if any).
- [ ] Infer *revealed* strengths from achievements — not from the person's claimed-strengths list directly, but from what the evidence actually demonstrates.
- [ ] Infer revealed interests from what the person chose to do in unstructured/free time (Section E) — treat this as signal independent of stated preferences.
- [ ] Build a transferable-asset inventory: skills, relationships, credentials, and reputation that carry across role changes.
- [ ] Cross-check: does every claimed strength in the intake either have corroborating evidence or get explicitly downgraded to "claimed but unverified" in the write-up?
- [ ] Write `11-CAREER-READ.md` using `templates/T1-CAREER-READ.md` as the skeleton.

**Quality bar** — the career read must distinguish claimed from revealed strengths explicitly, and every revealed strength must cite the achievement it was inferred from. No downstream phase may treat a claimed-but-unverified strength as if it were revealed.

---

### Phase 2 — Trend Grounding
*Model: Sonnet, medium effort*

- [ ] Read `11-CAREER-READ.md` to identify the person's role family.
- [ ] Open `../STARTUP_PLAN/01-TRENDS.md` and extract the 1-year (mid-2027) and 3-year (mid-2029) forecasts relevant to that role family, per `03-TRENDS-BRIDGE.md`.
- [ ] Classify the role as professionalised (AI automates routine work, human judgment emphasized, ~2x faster growth, ~42% faster salary growth) or democratised (commoditizing, slower growth), per `03-TRENDS-BRIDGE.md`.
- [ ] Run exactly ONE delta web search using the recipe in `03-TRENDS-BRIDGE.md` — no subagent fan-out, no repeated searches.
- [ ] Extract ≤6 dated signals from that single search result.
- [ ] Write `12-TREND-EXPOSURE.md` using `templates/T2-TREND-EXPOSURE.md` as the skeleton.

**Gate Q2 — Trend Grounding**
> Has the role family been mapped onto both the 1-yr and 3-yr forecast horizons, has the professionalised-vs-democratised call been made explicitly with reasoning, and was exactly one delta search run (not zero, not many)?
- **Pass** → proceed to Phase 3.
- **Fail** → redo the mapping or the search discipline before proceeding. Do not compensate for a weak mapping with extra searches.

---

### Phase 3 — Option Generation & Scoring
*Model: Fable 5, high effort*

- [ ] Using the career read, trend exposure, and the person's constraints, generate 6–9 candidate paths (not fewer, not a sprawling list).
- [ ] Score every candidate against all 8 criteria in `04-SCORING-RUBRIC.md`.
- [ ] Apply hard vetoes before finalizing tiers (violates a non-negotiable; requires more runway than the person has × 0.8; time-to-viable exceeds runway; sits on a 3-yr headwind with no mitigation).
- [ ] Assign each surviving candidate to a tier by success probability under constraints: safe ≥70%, stretch 30–60%, moonshot 5–25%.
- [ ] Confirm tier counts land in range: 2–3 safe/adjacent, 2–3 stretch, 1–2 moonshot. If not, generate more candidates or re-examine constraints — do not force a candidate into a tier it doesn't honestly belong in.
- [ ] For every option, write the load-bearing assumption behind its probability estimate and the earliest observable signal that would prove it wrong.
- [ ] Rank options within each tier by composite score — never rank or compare across tiers.
- [ ] Write `13-OPTIONS.md` using `templates/T3-OPTIONS.md` as the skeleton.

**Gate Q3 — Option Generation & Scoring**
> Does every option carry a full 8-criterion score, an honest tier-appropriate probability range, a named load-bearing assumption, and its earliest falsifying signal — and have all hard vetoes been checked before tiering?
- **Pass** → proceed to Phase 4.
- **Fail** → do not present the option spectrum to the person until every option meets the bar. An option without a load-bearing assumption is not ready.

---

### Phase 4 — Decision Gate (human)
*No model — human decides; Haiku may transcribe*

- [ ] Present the full `13-OPTIONS.md` option spectrum to the person, tier by tier.
- [ ] The person selects at most one option per tier, with a minimum of one option selected overall — or explicitly kills a tier (e.g., "no moonshot this round").
- [ ] Record the selection and the person's stated reasons in an appendix to `13-OPTIONS.md`.
- [ ] Confirm the person understands this choice determines the scope of everything downstream — Phase 5 only analyzes gaps for what was selected here.

**This phase has no automated gate** — the human's decision is final and is not second-guessed by the workflow. The only check is completeness of the record: selection + reasons, both captured before proceeding.

---

### Phase 5 — Gap Analysis & Sequencing
*Model: Fable 5, medium effort*

- [ ] For each selected option, run the skills-gap cycle: plan → identify → measure → act.
- [ ] Separate critical gaps from nice-to-haves explicitly — do not blend them into one list.
- [ ] Cap critical gaps at 3–5 per option per milestone. If more than 5 surface, force a triage decision; do not pass an uncapped list downstream.
- [ ] Sequence critical gaps by learning ROI — what closes fastest relative to what it unlocks.
- [ ] Evaluate the AI-fluency gap for every person, every option, with no exceptions. If intake Section H was left empty, treat AI-fluency as critical by default per `03-TRENDS-BRIDGE.md`.
- [ ] Write `14-GAP-PLAN.md` using `templates/T4-GAP-PLAN.md` as the skeleton.

**Gate Q5 — Gap Analysis & Sequencing**
> Is the critical-gap list capped at 3–5 per option per milestone, is it sequenced by learning ROI rather than listed arbitrarily, and has the AI-fluency gap been evaluated for every option with no exceptions?
- **Pass** → proceed to Phase 6.
- **Fail** → re-triage before drafting the action plan. An action plan built on an uncapped or unsequenced gap list will produce an incoherent sprint schedule in Phase 6.

---

### Phase 6 — Action Plan
*Model: Sonnet, medium effort*

- [ ] Translate the sequenced critical gaps into SMART goals (Specific, Measurable, Achievable, Relevant, Time-bound).
- [ ] Organize goals into 90-day sprints across a 12-month horizon.
- [ ] Ensure every sprint carries all three workstreams: learning, proof projects, and positioning — not just one or two.
- [ ] Add review checkpoints at logical intervals within the horizon.
- [ ] Define kill/pivot criteria — the explicit conditions under which this plan should be abandoned or redirected, tied to the falsifying signals named in Phase 3.
- [ ] Write `15-ACTION-PLAN.md` using `templates/T5-ACTION-PLAN.md` as the skeleton.

**Gate Q6 — Action Plan**
> Does every SMART goal trace back to a specific gap from `14-GAP-PLAN.md`, does every sprint contain all three workstreams, and are kill/pivot criteria explicit and tied to the option's falsifying signal?
- **Pass** → proceed to Phase 7.
- **Fail** → revise the plan before QA. A sprint missing a workstream or a goal with no traceable gap is not ready for review.

---

### Phase 7 — QA & Review Setup
*Model: Sonnet, low effort (escalate to Fable 5/high only if incoherence is found)*

- [ ] Run a full coherence pass across all six artifacts (`10` through `15`): does the action plan actually close the critical gaps identified in Phase 5? Does every SMART goal trace to both a gap and a trend signal from Phase 2?
- [ ] Confirm the option selected in Phase 4 is the one actually being planned for in Phases 5 and 6 — no silent drift.
- [ ] If an incoherence is found that requires re-judgment (not just a mechanical fix), escalate that specific piece back to Fable 5 at high effort rather than patching it at low effort.
- [ ] Initialize `16-REVIEW-LOG.md` with checkpoint dates at 30 / 90 / 180 / 365 days from the plan's start date.
- [ ] For each checkpoint, pre-populate the re-ask questions: is the plan still on track, has a falsifying signal fired, does the option still hold given trend movement since Phase 2?

**This is the final phase — there is no subsequent gate.** Its own coherence pass is the terminal quality check for the entire run. Once `16-REVIEW-LOG.md` is initialized, the run is complete and the plan is delivered.

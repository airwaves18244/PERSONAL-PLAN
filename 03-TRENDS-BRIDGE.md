# 03-TRENDS-BRIDGE — Consuming STARTUP_PLAN Trends + the One Delta Search

This file bridges Phase 2 (Trend Grounding) to the macro labor-market research that already exists in the sibling `STARTUP_PLAN` repo. The rule is simple: **reuse, don't re-derive.** The 1-year and 3-year forecasts have already been researched and paid for. Your only new work in Phase 2 is (a) mapping a specific person's role family onto those existing forecasts, (b) classifying their role, and (c) running exactly one targeted search to catch anything field-specific that the macro doc wouldn't cover.

## How to Consume `../STARTUP_PLAN/01-TRENDS.md`

1. Open `../STARTUP_PLAN/01-TRENDS.md` relative to this repo.
2. Identify the person's role family from `11-CAREER-READ.md` (e.g., "backend engineering," "brand marketing," "clinical nursing," "corporate finance").
3. Extract the **1-year forecast (mid-2027)** entries relevant to that role family: demand direction, skill shifts already underway, near-term hiring signals.
4. Extract the **3-year forecast (mid-2029)** entries relevant to that role family: structural shifts, which sub-skills are expected to compound in value vs. commoditize, second-order effects of AI adoption in that domain.
5. If the role family isn't explicitly named in `01-TRENDS.md`, map it to the nearest adjacent category the doc does cover, and note the mapping explicitly in `12-TREND-EXPOSURE.md` — do not silently substitute a loose analogy.
6. Carry both horizons forward into the option-scoring criterion "Market tailwind" (see `04-SCORING-RUBRIC.md`): a 5/5 requires the option to sit squarely in a growth vector at **both** the 1-yr and 3-yr horizon, not just one.

## The One Delta-Search Recipe

Phase 2 permits exactly **one** grounding web search. No subagent fan-out, no follow-up searches to "double check," no parallel queries across sources. One well-crafted search beats parallel subagents on both cost and coherence — if the single search comes back thin, tighten the query and search again, but the phase budget is one search, used well.

**Exact query pattern:**

```
"<role family> hiring demand skills outlook 2026 2027 <region>"
```

- `<role family>` — the specific role family identified in step 2 above (e.g., "product design," "supply chain management," "high school teaching").
- `<region>` — the person's location/mobility answer from intake Section A (e.g., "United States," "UK," "remote/global" if the person is mobility-flexible).

**Extraction rule:** pull **at most 6 dated signals** from the results — each signal must carry a date or clear recency marker and a one-line takeaway. Do not pad with undated or generic commentary. If the search returns fewer than 6 usable dated signals, record fewer; do not run a second search to fill the quota.

## Professionalised vs. Democratised Classification

Every role gets classified into exactly one of these two tracks before scoring. This classification directly feeds the "AI-resilience" scoring criterion in `04-SCORING-RUBRIC.md`.

- **Professionalised track:** AI automates the routine, mechanical parts of the work, and what's left increasingly emphasizes human judgment, empathy, or creativity as the core task. These roles are growing roughly **2x faster** than democratised roles and see roughly **42% faster salary growth**.
- **Democratised track:** the core value of the role is increasingly commoditized or automatable end-to-end; AI doesn't just remove the routine parts, it approaches parity on the judgment parts too. These roles face slower growth and slower salary growth, and are more exposed to downward pressure over the 3-year horizon.

**How to classify:** ask, of the tasks that make up the *core* of this role (not the peripheral admin) — are they increasingly AI-augmented-but-human-judged, or increasingly AI-substitutable? Use the delta-search signals plus the `01-TRENDS.md` extraction to make this call explicitly in `12-TREND-EXPOSURE.md`, with a one-paragraph justification. This is not a vibe call — it must cite at least one concrete signal from either the trends doc or the delta search.

## Baked-in 2026 Labor-Market Facts

These five facts are foundational grounding for this entire workflow. They are baked in here so every run is consistent — they do not need to be re-researched per person. They directly feed the **AI-resilience** scoring criterion in `04-SCORING-RUBRIC.md` and they make the **AI-fluency check mandatory in Phase 5** for every person, every option, no exceptions.

1. **AI fluency demand is growing ~20x faster than the overall job market; workers with advanced AI skills earn ~56% more in the same role.**
   *Source: PwC 2026 Global AI Jobs Barometer.*

2. **The labor market is splitting into "professionalised" roles (AI automates routine work, human judgment is emphasized) and "democratised" roles (commoditizing). Professionalised roles grow ~2x faster, with ~42% faster salary growth, than democratised roles.**
   *Source: PwC 2026 Global AI Jobs Barometer.*

3. **By 2030, roughly 22% of jobs will see disruption: ~170 million new jobs created against ~92 million displaced. Fastest growth is concentrated in technology/data/AI, plus healthcare, education, and the green economy.**
   *Source: WEF Future of Jobs.*

4. **New tasks emerging within AI-exposed roles are ~2.5x more likely to demand empathy, judgment, or creativity than the tasks they replace.**
   *Source: IMF (January 2026).*

5. **Skills-gap analysis follows a plan → identify → measure → act cycle; gap-closing plans should separate critical gaps from nice-to-haves, use SMART goals, and sequence by ROI, capped at 3–5 critical gaps per milestone.**
   *Source: Mindtools skills-gap analysis methodology.*

These facts are why Phase 5 evaluates AI-fluency as a mandatory gap for every person: fact 1 makes the pay premium concrete, fact 2 makes it a *track-defining* variable rather than a nice-to-have, and fact 4 explains *why* professionalised roles hold up — the tasks that remain reward exactly the human capabilities that are hardest to automate.

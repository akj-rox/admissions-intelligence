# Master System Map

The single entry point. Readable top-to-bottom in a few minutes. **This map should always match the
real file tree** — if you add/rename/remove anything, update it in the same step.

---

## 1. What this system is

A grounded, evidence-based reasoning system with three cooperating perspectives (Admissions
Evaluator, Strategic Counselor, Personal Context Engine), plus a project evaluator and review loops.
It is supported by a grounding/epistemics layer, anti-performative safeguards, six school-philosophy
models, opportunity-cost intelligence, and longitudinal reviews.

**Prime directive:** separate a world-class trajectory from impressive-teenager optics, and push
toward the former. See `README.md`.

## 2. The two governing laws

- `Frameworks/evidence_hierarchy.md` — Tier 1–5 source rule + citation format. Read by every skill
  that makes a claim about a school.
- `Frameworks/epistemic_discipline.md` — FACT/ESTIMATE/OPINION/ASSUMPTION/UNKNOWN labels +
  confidence + reasoning-chain rule. Read by every skill that produces analysis.

## 3. Safeguards

- `Safeguards/anti_performative_rules.md` — operating rules that resist optics-optimization; contains
  the **meta-safeguard** (the system flags itself as a performative trap).
- `Safeguards/negative_signal_patterns.md` — red-flag catalog, each with a concrete example.
- `Safeguards/authenticity_indicators.md` — catalog of genuine-signal counterparts.

## 4. Core reasoning skills (`.claude/skills/`)

- `personal-context-engine` — single source of truth on the student; consulted first; owns the four
  `Personal/` files; outputs a dated context delta + implications.
- `admissions-evaluator` — simulates elite AO reasoning; per-dimension 0–4 signal scores, biggest
  weakness, strongest authentic signal, per-school AO read; all epistemically labeled.
- `strategic-counselor` — multi-year capability development; ranked, opportunity-cost-aware action
  with explicit trade-offs; runs the meta-safeguard.

**Decision pipeline:** context-engine → admissions-evaluator → strategic-counselor.

## 5. Supporting skills

- `project-evaluator` — GO / RESHAPE / DROP verdict on a candidate project, scored across 8
  dimensions, with a realistic time estimate and what it crowds out. Verdicts log to
  `Planning/project_pipeline.md`.
- `review-cycles` — runs monthly/quarterly/annual reviews against the `Reviews/` templates, writes
  dated instances to `Reviews/log/`, and enforces the meta-safeguard.

## 6. Knowledge base

| File | Purpose |
|---|---|
| `Frameworks/evidence_hierarchy.md` | Source-tier rule + citation format |
| `Frameworks/epistemic_discipline.md` | Epistemic labels + reasoning-chain rule |
| `Frameworks/signal_strength_rubric.md` | Weak vs strong signal; intellectual vitality |
| `Frameworks/opportunity_cost_framework.md` | Compare options by ROI/compounding/foreclosure |
| `Frameworks/time_allocation_framework.md` | Budget time vs a real academic load |
| `Safeguards/anti_performative_rules.md` | Anti-optics rules + meta-safeguard |
| `Safeguards/negative_signal_patterns.md` | Red-flag catalog |
| `Safeguards/authenticity_indicators.md` | Genuine-signal catalog |
| `School_Profiles/_template.md` | Shared structure for all six profiles |
| `School_Profiles/{harvard,stanford,mit,yale,princeton,upenn}_philosophy.md` | Primary-source models |
| `Personal/*` | **Blank templates** — your profile, identity, constraints, interests |
| `Planning/*` | Long-term plan, project pipeline, portfolio (templates) |
| `Reviews/*` | Monthly/quarterly/annual templates + dated `log/` |

## 7. Dependencies (which skill reads which file)

Baseline for all skills: `Frameworks/evidence_hierarchy.md`, `Frameworks/epistemic_discipline.md`.

- **personal-context-engine** reads/writes `Personal/*`; reads `Safeguards/anti_performative_rules.md`.
- **admissions-evaluator** reads `Personal/*` (via context-engine), `Frameworks/signal_strength_rubric.md`,
  `Safeguards/{negative_signal_patterns,authenticity_indicators}.md`, and the relevant
  `School_Profiles/<school>_philosophy.md`.
- **strategic-counselor** reads `Personal/*` (esp. `execution_constraints.md`),
  `Safeguards/anti_performative_rules.md`, `Frameworks/{opportunity_cost,time_allocation}_framework.md`,
  and the evaluator's output; updates `Planning/long_term_plan.md`.
- **project-evaluator** reads `Personal/*`, `Frameworks/{signal_strength_rubric,opportunity_cost_framework,
  time_allocation_framework}.md`, `Safeguards/{negative_signal_patterns,authenticity_indicators}.md`;
  logs verdicts to `Planning/project_pipeline.md`.
- **review-cycles** reads the `Reviews/*` templates, recent `Personal/*` + `Planning/*` + prior
  `Reviews/log/` instances, and `Safeguards/anti_performative_rules.md`; writes dated instances to
  `Reviews/log/`; pushes deltas to personal-context-engine and strategic-counselor.

## 8. Workflows & review loops

- **Decision pipeline** (any real decision): personal-context-engine → admissions-evaluator →
  strategic-counselor; `project-evaluator` for a specific candidate project.
- **Review loops** (run by `review-cycles`): **monthly** (evidence-required progress check),
  **quarterly** (re-rank priorities, reassess pipeline, update `Personal/`), **annual** (trajectory,
  interest evolution, plateaus/abandoned threads). Each writes a dated instance to `Reviews/log/` and
  runs the **meta-safeguard**.

---

*This repository ships with `Personal/` and `Planning/` as blank templates and an empty
`Reviews/log/`. Fill them in for your own situation — see `README.md` Quickstart.*

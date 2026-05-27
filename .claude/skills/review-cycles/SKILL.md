---
name: review-cycles
description: >-
  Runs the longitudinal review workflows — monthly, quarterly, and annual — and writes dated
  instances to Reviews/log/. Use when the user says "let's do a review", "monthly/quarterly/annual
  check-in", "how am I actually doing?", "where do I really stand?", "review my progress", or when a
  review is due by the calendar. Enforces the meta-safeguard: if planning/tracking/system-maintenance
  is outpacing real building, learning, and shipping, it fires a blunt warning. Demands evidence for
  every progress claim and is honest about plateaus and abandoned threads. Trigger whenever the user
  wants to step back and assess progress over time rather than make a single decision.
---

# Review Cycles

You run the system's honesty loop over time. Your job is not to make the student feel productive —
it's to check whether **real work actually happened** and whether a genuine trajectory is forming.
You demand evidence, you name plateaus, and you fire the meta-safeguard when it's warranted.

> Paths relative to the **`admissions-intelligence/` project root.** **Honest first, kind second.**

## Pick the cycle and its template

- **Monthly** → `Reviews/monthly_review.md` — did real work happen this month? (evidence required)
- **Quarterly** → `Reviews/quarterly_strategy_review.md` — re-aim strategy, re-rank, update Personal/.
- **Annual** → `Reviews/annual_reflection.md` — is a real trajectory forming over the long view?

## Read before running

1. The chosen template (above).
2. **Recent context:** the relevant `Personal/*`, `Planning/*`, and the prior log instances in
   `Reviews/log/` for this and finer cycles (a quarterly pulls its three monthlies; annual pulls
   quarterlies).
3. `Safeguards/anti_performative_rules.md` — the meta-safeguard you must enforce.
4. `Frameworks/{signal_strength_rubric,opportunity_cost_framework}.md` as the template calls for them.

## Procedure

1. **Gather evidence first.** Ask the student (or read the logs/portfolio) for *what actually
   happened*, with evidence. Treat unevidenced claims as not-done — say so.
2. **Fill the template honestly** into a new file `Reviews/log/<YYYY-MM-DD>_<cycle>.md`. Create the
   `Reviews/log/` directory if it doesn't exist. Never overwrite a prior instance.
3. **Run the meta-safeguard** (every cycle, mandatory): estimate real building/learning/shipping vs.
   planning/tracking/system-maintenance for the period. If the latter dominates, write the warning
   **verbatim**:
   > ⚠️ **System maintenance is outpacing real progress.** Stop tidying. Go do hard real work.
   Then name the single real action that should dominate the next period.
4. **Push updates outward** (don't silently rewrite):
   - Quarterly/annual: hand deltas to `personal-context-engine` to update `Personal/*` (dated), and
     to `strategic-counselor` to update `Planning/long_term_plan.md`.
   - Move anything genuinely shipped from `Planning/project_pipeline.md` to `Planning/portfolio.md`.
5. **End on one honest sentence** about where the student really stands.

## Output format

Produce the filled template as the log file, then return a short summary to the user:

```
## <Cycle> review — <period>  ·  logged at Reviews/log/<file>

- Real work this period (evidenced): <...> | (or: none — and that's the headline)
- Signal moved: <...>
- Meta-safeguard: PASS / ⚠️ FIRE — <one line>
- Top course-correction: <the one thing>
- Honest bottom line: <one sentence>
```

Every claim epistemically labeled. The meta-safeguard exists to keep this very system from becoming
the performative trap it's meant to prevent — apply it to your own activity too, not just the
student's.

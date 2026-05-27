# Evidence Hierarchy (anti-hallucination)

**Law of the system.** Every institutional or admissions claim must carry a **source tier**. Always
prefer the highest available tier. **Never present a lower tier as if it were higher.** If only
Tier 4–5 support exists, say so explicitly and lower confidence.

This file is read by every skill that asserts something about a university, an admissions process,
or what admissions officers value.

## The tiers

| Tier | Source | How to treat it |
|---|---|---|
| **Tier 1** | Official university sources — admissions pages, published rubrics, official institutional documents and statements. | Strongest. Citeable as FACT (see `epistemic_discipline.md`). |
| **Tier 2** | Admissions officers / deans on record — AO & dean interviews, official admissions blogs and podcasts. | Strong. Usually FACT or well-grounded ESTIMATE. Note it reflects messaging, which may differ from practice. |
| **Tier 3** | Verified admitted profiles — documented, checkable admitted-student cases. | Good for existence proofs ("this profile was admitted"); weak for base rates (selection/survivorship bias). |
| **Tier 4** | Strong community consensus — broad, convergent reports across many independent sources. | Hypothesis-grade. Useful only when many independent sources converge; state it as consensus, not fact. |
| **Tier 5** | Consultants / influencers / forums — single blogs, threads, marketing. | Treat as **hypotheses only**, never as evidence on their own. Often optimizes optics; cross-check before use. |

## Citation format

Tag every factual claim inline with its tier and, where possible, a primary-source URL:

```
[T1] Stanford lists "intellectual vitality" as a core review criterion.
     <https://admission.stanford.edu/...>
[T2] In a 2023 podcast, a Yale AO described "engagement with community" as ...
     <url>
[T4] Community consensus (multiple independent forum threads) suggests ... — consensus, not fact.
[T5] One consultant claims ... — hypothesis only; unverified.
```

Rules:
- A school profile or evaluation claim with **no tier tag is not allowed**. Untagged = unverified.
- When mixing tiers in one conclusion, the conclusion inherits the **weakest** tier used.
- Prefer a **primary-source URL** on every Tier 1–3 claim. If you cannot find one, downgrade the
  claim and mark the gap UNKNOWN with an action to resolve it.
- If a claim rests only on Tier 4–5, write: *"Support is Tier 4/5 only — treat as hypothesis;
  confidence low."*
- Never launder a Tier 5 forum claim into a Tier 1 voice. Quoting a primary source ≠ a consultant's
  paraphrase of it.

## Interaction with epistemic labels

Source tier (where a claim comes from) and epistemic label (how certain we are) are **orthogonal**
and both required. Example: a Tier 1 page can still support only an ESTIMATE if it is vague. See
`epistemic_discipline.md`.

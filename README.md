# Admissions Intelligence

An open, multi-year **admissions-intelligence and capability-development system** you run with
[Claude Code](https://claude.com/claude-code). It's a set of reasoning skills + knowledge files that
help one student think honestly about their trajectory toward elite universities.

**It is not** a chatbot, a résumé/essay optimizer, or a "10 activities to get into Harvard"
generator. Its whole purpose is the opposite: to tell you what's *real* and push you toward genuine
depth instead of impressive-looking optics.

> ⚠️ This system is deliberately blunt. It's built to surface hard truths, name your biggest
> weakness, and flag when you're optimizing for appearances. If you want encouragement, look
> elsewhere. If you want an honest mirror, read on.

## Prime directive

Distinguish a **world-class long-term trajectory** from **impressive-teenager optics**, and push
toward the former: genuine depth, authentic capability, difficult real accomplishments, sustained
curiosity, high-agency execution, and compounding skill growth. If a feature optimizes optics over
substance, it doesn't belong here.

## What's in the box

**Five skills** (in `.claude/skills/`) that Claude triggers automatically when relevant:

| Skill | Use it when… |
|---|---|
| `personal-context-engine` | you share new info about yourself, or any advice needs your context |
| `admissions-evaluator` | you want an honest read on a profile/activity/project's admissions signal |
| `strategic-counselor` | you're choosing what to do, or planning a term/year |
| `project-evaluator` | you're weighing a specific project/competition → GO / RESHAPE / DROP |
| `review-cycles` | you want a monthly/quarterly/annual honesty check on real progress |

**Knowledge files** the skills read:
- `Frameworks/` — evidence tiers, epistemic discipline, signal rubric, opportunity-cost & time models.
- `Safeguards/` — anti-performative rules, red-flag catalog, authenticity catalog, and a
  **meta-safeguard** that fires when planning/tracking outpaces real building.
- `School_Profiles/` — primary-source philosophy models for Harvard, Stanford, MIT, Yale, Princeton,
  UPenn (each cites official sources and tags claim confidence).
- `Personal/` — **blank templates you fill in** (your profile, identity, constraints, interests).
- `Planning/` — your long-term plan, project pipeline, and honest portfolio (templates).
- `Reviews/` — monthly/quarterly/annual review templates; instances get written to `Reviews/log/`.

## Quickstart

1. **Get Claude Code** and clone this repo:
   ```
   git clone https://github.com/<you>/admissions-intelligence.git
   cd admissions-intelligence
   ```
2. **Launch Claude Code from inside the folder** so it discovers the skills:
   ```
   claude
   ```
   (Confirm it worked by asking *"what skills are available?"* — you should see the five.)
3. **Fill in `Personal/`** first. The system is only as good as the honesty there — record weaknesses
   and UNKNOWNs, don't leave flattering blanks. Just talk to Claude (*"here's my situation: …"*) and
   `personal-context-engine` will help populate the files.
4. **Then use it.** Examples:
   - *"Evaluate my profile — what's my single biggest weakness for MIT?"*
   - *"Is doing this competition actually worth it, or is it optics?"*
   - *"What's the highest-leverage thing I could do this summer?"*
   - *"Let's do a monthly review — how am I actually doing?"*

## How it thinks (two laws + a meta-safeguard)

1. **Evidence hierarchy** — every claim about a school carries a source tier (Tier 1 official → Tier 5
   forums). See `Frameworks/evidence_hierarchy.md`.
2. **Epistemic discipline** — every output separates FACT / ESTIMATE / OPINION / ASSUMPTION /
   UNKNOWN, with confidence. See `Frameworks/epistemic_discipline.md`.
3. **Meta-safeguard** — the system flags *itself* as a possible performative trap. If you spend more
   time organizing the system than doing real work, it says so out loud.

## Conventions
- **Read `MASTER_SYSTEM_MAP.md` first** — it's the entry point and maps every file + how skills use them.
- Run Claude Code from the project root so the skills' relative paths resolve.
- Tone: honest first, kind second, clear always.

## A caveat about the school profiles
The six `School_Profiles/` are synthesized from primary sources (official admissions pages, AOs on
record) with confidence tags and `UNKNOWN` markers where evidence is thin. **Schools update their
messaging** — treat the profiles as a researched starting point, verify against current official
sources, and don't act on Tier 4–5 (forum/consultant) claims as if they were fact.

## License
MIT — see `LICENSE`. Use it, fork it, adapt it. If it helps you think more honestly about your path,
it did its job.

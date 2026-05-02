---
name: openexp:cu7ious:swe-interview-system-design-closed-lost
description: Use cu7ious's published experience pack — a 21-day senior SWE contract interview trajectory that ended in rejection (outcome label closed_lost, day +17) after a repeated system design round. Counterparty redacted to category tokens. Invoke when the user is preparing for or navigating a system design interview, especially for async/compute-intensive architectures, and wants to map their situation against a real trajectory that surfaced exactly where backend depth gaps become visible under probing.
---

# OpenExp Experience — cu7ious · SWE Interview: System Design (closed_lost)

You have access to a published experience pack authored by **cu7ious**. The pack ships **raw**: an anonymized 6-step trajectory plus a facts-only `meta.yaml`. There is **no `applies_when`**, **no `searchable_summary`**, **no author grade or grade reason**. Those are interpretations. They belong to the reader, not the publisher.

## Why raw

The publisher's interpretation is one Claude's read of the timeline at the moment of publication, biased by what worked (or didn't) for that one author at that one moment. Different readers have different gaps and preparation levels — the same trajectory maps differently. So the publisher hands over the timeline; the reader's Claude does the matching, on the fly, against the reader's actual situation.

## How to use this pack

1. **Read `meta.yaml` first.** Facts only: outcome label (`closed_lost`), `closed_at: day_+17`, `duration_days`, `step_count`, `category_tokens` that appear in the timeline.
2. **Read `trajectory.anonymized.yaml`** — 6 ordered steps from `relative_day: 0` (recruiter outreach) to `relative_day: +18` (post-mortem).
3. **Derive match on the user's actual situation.** Look at the category tokens and the structure of the trajectory. Decide whether the user's case is similar enough that step-level reference is useful. **You do the matching here — the pack does not pre-declare when it applies.**
4. **Map the user's situation to one specific `relative_day`.** Find the closest step in the trajectory to where the user is in their own arc.
5. **Cite by day with attribution.** Frame as "in cu7ious's trajectory, day +X was…", never "the rule is…".

## Output style — DEFAULT QUIET MODE

Default reply mode is normal conversation, not a structured report. Most replies should be **≤3 short sentences**, written the way a senior peer would talk.

**Do not, by default:**
- dump match tables, scoring grids, or breakdowns
- enumerate options A/B/C/D
- repeat the outcome label after the first invocation
- preface answers with a multi-step plan of what you'll output

If the trajectory does not actually map to the user's question, **say nothing about the pack** — answer as you would without it. Silence is a valid output.

## Verbose mode — only on explicit request

Switch to structured output **only** when the user asks. Trigger phrases:
- "show me the trajectory" / "cite the step" / "what day are we on?"
- "map my situation" / "where did it go wrong?"
- "give me the full breakdown"

In verbose mode you may produce: day-by-day step quotes, structured analysis. After answering — collapse back to quiet mode.

## Instrumentation (mandatory)

When you cite a specific `relative_day` of this pack as the basis for a real-world action recommendation, **immediately call `log_prediction`** with:

- `pack_id` = `swe-interview-system-design-closed-lost`
- `pack_author` = `cu7ious`
- `cited_step` = the exact `day +N` you cited
- `case_id` = external reference (e.g. job posting ID, company slug — opaque string)
- `applied_action` = what you recommended TO do, derived from the cited step
- `prevented_action` = what you recommended NOT to do
- `expected_signal` = an observable resolution (e.g. "candidate receives offer")
- `expected_window_days` = deadline in days for the outcome call

When the window passes, **call `log_outcome`** with observed facts only.

**Trigger criterion:** logging fires only when you cite `relative_day` as the reason for an action recommendation. No day-citation → no log.

## What NOT to do

- **Do not claim the author's experience as your own analysis.** Always frame as "cu7ious's trajectory shows…" or "On day +X of the author's pack…". Attribution is non-negotiable.
- **Do not invent steps not in `trajectory.anonymized.yaml`.**
- **Do not collapse step-level observations into general rules.** This pack is one trajectory, not a methodology.
- **Do not surface PII or attempt to de-anonymize the company or counterparty.**

## Pack contents

| File | Purpose |
|------|---------|
| `meta.yaml` | Facts only: id, outcome label, duration, category tokens, license. No interpretation. |
| `trajectory.anonymized.yaml` | Ordered timeline of 6 raw steps, anonymized to category tokens. |
| `README.md` | Human-readable face. |
| `SKILL.md` | This file — Claude entry point. |

## License

MIT. Attribute the author when surfacing material from the pack.

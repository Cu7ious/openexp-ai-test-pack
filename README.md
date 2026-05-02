# exp-swe-interview-system-design-closed-lost

> **What is this?** A 21-day real SWE contract interview arc — anonymized, cited day by day — that you can install into your Claude Code so it surfaces the matching step when you face a similar situation.
>
> **Part of [OpenExp](https://openexp.ai/)** — a runtime that turns real human-AI work into installable experience packs.

---

## What you get

You install this pack as a Claude Code skill. Then you describe your situation — for example:

> *"I have a system design interview next week. The task involves processing compute-heavy async jobs and showing delayed results to users. What should I prepare?"*

Your Claude reads this pack's anonymized 21-day trajectory, finds the matching step, and replies with a citation:

> *"From `exp-swe-interview-system-design-closed-lost`, day +10: the candidate proposed Redis + MongoDB (familiar tools) but missed the dedicated task queue layer entirely. The interviewer probed on scalability and bottlenecks — that's where the gap surfaced. Prepare specifically: queue choice rationale (RabbitMQ vs Kafka vs SQS), separate worker service, and real-time status delivery (WebSocket/SSE)."*

The gap is real, the probing is real, the outcome (`closed_lost`, day +17) is real.

## Pack facts

| Field | Value |
|-------|-------|
| Author | cu7ious |
| Outcome | `closed_lost` at `day_+17` |
| Duration | 21 days, 6 ordered steps |
| Category tokens | `<enterprise_tech>`, `<staffing_agency>`, `<interviewer>`, `<candidate>`, `<async_queue>` |
| License | MIT |
| Schema | OpenExp pack format v3 |

## Files

| File | What it is |
|------|------------|
| `meta.yaml` | Facts only — id, outcome label, duration, category tokens, license. |
| `trajectory.anonymized.yaml` | The timeline, 6 ordered steps from `relative_day: 0` to `relative_day: +18`. |
| `SKILL.md` | Claude entry point — read first when the skill is invoked. |
| `README.md` | This file. |

## Install

```bash
ln -s "$PWD/exp-swe-interview-system-design-closed-lost" \
  ~/.claude/skills/openexp:cu7ious:swe-interview-system-design-closed-lost
```

Restart Claude Code. Describe your interview situation in your own words.

## License

MIT

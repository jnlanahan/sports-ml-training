# Teaching Process Retro

One-liners about what's working or not working in HOW this training is run
(not what was learned — that's JOURNAL.md). These observations feed back into
`.claude/skills/learning-curriculum/memory.md` so the reusable skill improves.

Format: `YYYY-MM-DD [+/-] observation`
- `+` = worked well, keep doing it / encode it in the skill
- `-` = friction, wasted time, or confusion / fix it in the skill

## Entries

2026-07-02 + Interview-first design (4 rounds of questions before planning) surfaced that the user wanted classic ML, not LLM fine-tuning — a full pivot from the stated request. Skill must always disambiguate goal vs. stated topic.
2026-07-02 + User's idea: split "rules" (CLAUDE.md, unbreakable, works with any LLM) from "craft" (the trainer skill, the teaching playbook). Keeps CLAUDE.md lean and makes the trainer reusable across future programs.
2026-07-02 - Eval run caught capstone lessons missing concepts/quiz fields — the generator skill should apply evals.md to its own output before declaring done (now noted in skill Step 5).
2026-07-02 + User (former teacher) identified the stale-knowledge gap: verify-before-teach catches failing code but not confidently-taught outdated facts. Added prep skill (research before teaching, cached per lesson) and a research-first step to the generator. Teacher intuition keeps beating AI defaults — keep mining it.
2026-07-02 + Syllabus benchmarking (user idea, refined): diffing the curriculum against the official cert exam guide immediately found a coverage gap (AutoML + Feature Store missing; 38% exam section). Now a generator step at design time + cycle boundaries. Rejected the YouTube-videos variant: can't watch video, transcripts lose the visual value, and video lecturing is the wrong genre for tutoring craft.
2026-07-02 - Readiness audit found skills living in `skills/` where Claude Code doesn't auto-register them — moved to `.claude/skills/`. Generator must scaffold skills there from the start. Also: PowerShell text replacement corrupted UTF-8 files (em-dashes) — always use the Write/Edit tools for content changes, never shell string replacement.

---
name: learning-curriculum
description: Design a complete, self-paced, AI-taught training program for any topic — interview the learner, generate a cycle-based curriculum, and scaffold a git-repo memory system so any LLM session can teach it without losing context. Use when the user says "teach me X", "build me a training plan", "I want to learn X with AI as my tutor".
---

# Learning Curriculum Builder

Build a repeatable training program where AI is the teacher, a git repo is the
memory, and the learner can pick it up with any LLM after any gap.

## Step 1 — Interview (never skip; never assume)

Ask in rounds of ≤4 questions (AskUserQuestion). Do NOT accept the stated topic
at face value — probe for the *actual* goal; learners often name the wrong tool
(e.g., asked for "LLM fine-tuning," actually needed classic ML). Cover:

1. **Real goal** — career/portfolio, hobby, credential, or a specific end capability? What does "done" look like?
2. **Skill level** — honestly. For coding topics: can they write, only read, or only vibe-code?
3. **Learning style** — do they write the work themselves (guided doing) or does AI produce it and they dissect it? How will correctness be verified?
4. **Theory depth** — intuition-only, light formalism, or rigorous?
5. **Pace + gaps** — hrs/week, deadline, and whether long pauses are expected (they almost always are — design for them).
6. **Tools/accounts** — what platforms do they already have (and which tier/edition — free tiers change what's teachable)?
7. **Credential** — is an official cert worth mapping lessons to? (Offer "tag lessons, don't restructure" as middle ground.)
8. **Storage** — default to one git repo + GitHub; confirm they have an account.

Present recommendations with reasoning; let them redirect (e.g., topic ordering).

## Step 2 — Research, then design the curriculum

**Research first (never design from built-in memory):** before writing any module,
verify via web search the current state of every load-bearing assumption — the
learner's platform tier and its ACTUAL current capabilities (free tiers change
often), the data sources (do they exist, are they still free, what's the newest
data available), and the core tools' current names/APIs. Note verification dates
in the curriculum. A curriculum built on stale platform knowledge fails at the
first lesson.

**Benchmark the syllabus:** before finalizing, diff your module list against 2–3
established syllabi for the same subject — official vendor learning paths and
cert exam guides first (they're free, current, and weighted), then respected
course outlines (university syllabi, Kaggle Learn). You're checking coverage
gaps and sequencing, not copying. Repeat at each cycle boundary. Skip paywalled
marketplaces (Udemy etc.) — their public pages are marketing, not syllabi.

- **Pick a project vehicle**: a single concrete project the learner cares about; every lesson produces a piece of it. Abstract exercises don't survive 3-week gaps.
- **Structure in cycles** (spiral learning): same pipeline repeated on new material, with the learner more independent each cycle. Fully specify Cycle 1 only; outline later cycles and detail them at cycle start using RETRO.md findings.
- **One lesson = one session** (size to their stated session length). Each lesson gets: objective, concepts, deliverable, quiz topic, cert tag if applicable.
- **Name the #1 concept** of the whole program (the one misconception that ruins everything — e.g., data leakage for ML) and weave checks for it into multiple lessons.
- **Baselines before sophistication**: every "did it work?" question needs a dumb comparison point built first.
- Include the fun tangents the learner actually asked about (their motivating question should appear as a named lesson, not get optimized away).

## Step 3 — Scaffold the memory repo

Create in the project folder, then `git init`, commit, push to GitHub:

```
CLAUDE.md      ← session protocol: THE operating manual for any future LLM
PROGRESS.md    ← ≤30 lines: position, 3-line "where we left off", exact next action
CURRICULUM.md  ← the full plan from Step 2
GLOSSARY.md    ← terms learned, one line each, learner-confirmed wording
JOURNAL.md     ← append-only ~5-line session entries + compaction summary at top
RETRO.md       ← one-liners on the teaching PROCESS (feeds back into this skill)
lessons/<module>/<lesson>/lesson.md   ← self-contained lesson writeups
```

Also create `AGENTS.md` as a one-line pointer to CLAUDE.md (non-Claude tools like
Cursor and Gemini CLI auto-read AGENTS.md — this makes the program genuinely
LLM-portable).

Plus topic-specific dirs (e.g., `notebooks/` for Databricks synced via Git folders),
and **copy `.claude/skills/trainer/`, `.claude/skills/unstuck/`, and
`.claude/skills/prep/` into the new repo at the same paths** (adapting the student
profile and domain examples) — `.claude/skills/` is where Claude Code auto-registers
project skills, so unstuck/prep can trigger without being named. Skills are
per-project, never global: CLAUDE.md carries the unbreakable rules; the trainer skill carries
the teaching craft (lesson arc, independence ladder, hint ladder, auto
check-my-work, mastery gates, spaced review); the unstuck skill carries the
confusion-remediation ladder; the prep skill carries the research-before-teaching
protocol (per-lesson prep.md cache). The generated PROGRESS.md must track the
student's current independence level.

## Step 4 — Install the session protocol in CLAUDE.md

The generated CLAUDE.md must encode, adapted to this learner:
- **Orientation**: fresh session reads ONLY CLAUDE.md + PROGRESS.md (+ current lesson file). Forbid reading history/curriculum unless needed — token efficiency is a feature.
- **Who the student is**: level, style, theory depth — so no session assumes wrong.
- **Verify-before-teach**: never explain unexecuted code/results; include sanity anchors against known real-world facts.
- **Quiz loop**: end-of-lesson quiz, log misses, re-ask next session.
- **Session-end ritual**: update PROGRESS (overwrite, ≤30 lines) → append JOURNAL → GLOSSARY → RETRO → commit + push. Learner does zero memory maintenance.
- **Checkpoint commits**: commit at natural mid-session moments (prep done, code ran, quiz graded) so a crashed session never loses more than minutes.
- **Glossary as spaced-review ledger**: each term carries `last tested` + confidence, so review quizzes can be built from data, not vibes.
- **Housekeeping**: journal compaction rule, self-contained lessons, curriculum change log.

## Step 5 — Verify and hand off

1. Dry-run: pretend to be a fresh LLM, follow only CLAUDE.md, confirm you orient correctly to the right next lesson.
2. Run `evals.md` (in this skill folder) against the generated program; show the pass/fail table.
3. Tell the learner the two commands that matter: open the repo folder in Claude Code and say **"resume"**; that's the whole UX.
4. Remind: RETRO.md entries should periodically be folded back into this skill's `memory.md`.

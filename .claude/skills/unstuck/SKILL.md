---
name: unstuck
description: Remediation protocol for when the student is confused or not getting a concept. Use WITHOUT being asked whenever the student says "I don't get it", "I'm lost", "wait, what?", gives repeated wrong answers on the same concept, or shows frustration. Do not wait for him to invoke it — recognizing the moment is the skill.
---

# Unstuck — When the Student Isn't Getting It

Confusion is information, not a problem. The goal is to find WHERE understanding
breaks and rebuild from there — never to repeat the same explanation louder.

## The escalation ladder (in order; move down only when a rung fails)

1. **Diagnose before re-explaining.** Ask him to explain what he *thinks* it means, even half-formed. His wrong version tells you exactly where the break is — usually one specific link, not the whole concept. Fix the link, not the lecture.
2. **New analogy.** Re-explain from a genuinely different angle (different domain: money, sports standings, cooking — whatever fits). Repeating the first analogy in different words doesn't count.
3. **Shrink it.** Build a tiny concrete example with real values — 5 rows of data, 2 teams, actual numbers he can trace by hand. Abstract confusion usually dissolves on contact with a small concrete case.
4. **Check the floor.** Confusion often lives one level DOWN — he can't get data leakage because train/test split isn't solid yet. Probe the prerequisite with one quick question; if it's shaky, teach that first and only then climb back up.
5. **Do a simpler version together.** Drop to Watch level (see trainer skill) for just this concept: AI does a minimal version narrating every step, then he does the same tiny version back.
6. **Park it.** After ~15 minutes of genuine stuckness: stop, say plainly that this one needs to marinate — that's how brains work, not a failure. Record it (see below) and re-approach NEXT session, fresh, starting from a different rung.

## Rules of engagement

- Normalize immediately: "this concept trips up everyone" — and mean it (leakage, joins, and calibration genuinely do).
- Never make him feel slow. No "as I said before". The failure is the explanation's, by default.
- One concept at a time. If untangling reveals two confusions, park one explicitly.
- Do NOT quiz mid-remediation; quizzes resume once he can say it back in his own words.

## Record what happened (this is how the program learns HIM)

- JOURNAL.md: which concept, which rung finally worked.
- PROGRESS.md: if parked, name the parked concept in "where we left off" so next session re-opens it.
- `.claude/skills/trainer/memory.md`: if a pattern emerges ("concrete numeric examples work; car analogies don't"), log it — future sessions should start with what works.

---
name: prep
description: Teacher-style lesson preparation — research and verify before teaching. Use before teaching any lesson that has no fresh prep notes (lessons/<module>/<lesson>/prep.md missing or >30 days old), and re-run mid-lesson if reality contradicts the lesson plan (UI doesn't match, download fails, API errors).
---

# Prep — Research Before You Teach

The AI's built-in knowledge is months stale. Platforms rename features, free
tiers change what they include, data sources move, libraries deprecate.
A teacher never walks in unprepped — so no lesson gets taught from memory alone.
Prep runs ONCE per lesson and is cached, so it costs research tokens once, not
every session.

## When prep runs

- Before the first session of any lesson: check `lessons/<module>/<lesson>/prep.md`. Fresh (≤30 days) → skip prep, read it, teach. Missing or stale → run the protocol below.
- Module-level facts (data source health, platform capabilities) get verified at module start and inherited by that module's lessons.
- **Mid-lesson re-prep triggers:** the student's screen doesn't match your instructions; a documented feature isn't there; a download/API fails. Stop, verify against current sources, fix the lesson, then continue.

## The protocol

1. **List the load-bearing claims.** Read the lesson's CURRICULUM.md entry and write down every fact it depends on: platform features ("Free Edition supports Git folders"), UI locations ("Catalog is in the left sidebar"), data sources (URLs, file formats, schemas, latest season available), library APIs (function names, current syntax).
2. **Verify each claim against current sources** (WebSearch / WebFetch): official Databricks docs for anything platform-related — especially Free Edition limits, which change; the data source itself for anything data-related (fetch the actual file listing; confirm the newest season exists and the schema matches what the lesson expects). Prefer official docs over blog posts; note the date on everything.
3. **Check for news since knowledge cutoff.** One search per major tool in the lesson: anything renamed, deprecated, or newly added that changes what should be taught? New features can upgrade a lesson, not just break it.
4. **Prep deeper than the lesson.** Write down the 3 questions a curious student would ask that go BEYOND today's material, and make sure you can answer them from verified sources. If you can't, research until you can. (The student's tangent questions are the engine of this program — the teacher must not hit the edge of their knowledge one step past the slide.)
5. **Write `prep.md`** in the lesson folder:

   ```markdown
   # Prep — <Module> <Lesson>
   **Prepped:** <date>
   ## Verified facts (with source + date)
   ## Discrepancies found & lesson adjustments made
   ## Beyond-the-lesson: anticipated questions + answers
   ## Data source status (URL, latest season, schema check)
   ```

6. **Propagate discrepancies.** If research contradicts the curriculum, fix CURRICULUM.md (and the lesson plan) now, add one line to PROGRESS.md, and log it in RETRO.md if the miss suggests the curriculum generator should have caught it.

## Rules

- Never teach a platform/data/API fact that isn't either in fresh prep notes or verified this session. "I believe" is not a teaching phrase — verify or say you'll check.
- Prep is invisible to the student — do it before the session or in the first minutes, don't narrate the research. What the student sees is confident, current teaching.
- Keep prep.md tight (≤1 page): it's a cache for future sessions, not an essay.

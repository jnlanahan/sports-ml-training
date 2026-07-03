# Prep — Module 0 (module-level; covers Cycle 1's platform + data assumptions)

**Prepped:** 2026-07-02

## Verified facts (with source + date)

- Databricks Free Edition is serverless-only with fair-usage quotas (compute shuts off for the day if exceeded; data is kept). One workspace + one metastore per account, no account console/account-level APIs, notebooks + SQL editor + dashboards included. (docs.databricks.com/aws/en/getting-started/free-edition-limitations, 2026-07-02)
- Free Edition now includes **limited serverless GPU compute** (notebook compute selector, capacity-dependent) — curriculum's "no GPUs" claim was stale; fixed in Bonus B3.
- Jobs: max 5 concurrent job tasks/account. One SQL warehouse (2X-Small). Model serving limited (no GPU endpoints). Fine for everything in Cycle 1. (same source)
- nflverse data is alive and auto-updated via GitHub Actions: `schedules` (game/schedule data) and `stats_team` releases downloadable as parquet/csv from github.com/nflverse/nflverse-data releases; no API key needed. (nflreadr.nflverse.com + github.com/nflverse/nflverse-data, 2026-07-02)

## Discrepancies found & lesson adjustments made

- Bonus module B3 said "Free Edition has no GPUs" → corrected to "limited serverless GPU, try there first."

## Still to verify hands-on in M0 (docs didn't settle these)

- Git folders (GitHub integration) on Free Edition — limitations page doesn't restrict it; confirm by connecting in M0 L2.
- Personal access tokens + CLI from local machine — not listed as restricted; test in M0 L2 and record result in PROGRESS.md.

## Beyond-the-lesson: anticipated questions + answers

- "What does the paid version have that we don't?" — classic (non-serverless) clusters you size yourself, account-level admin/APIs, SSO, guaranteed capacity/SLAs, unrestricted serving. Concepts we learn transfer 1:1.
- "What happens if I hit the quota?" — compute pauses (rest of day, worst case rest of month); data and notebooks are safe. Design sessions to run small queries, not giant scans.
- "Could we automate our pipeline to run on a schedule?" — yes: Jobs work on Free Edition (≤5 concurrent tasks) — that's a natural M7-era detour.

## Data source status

- nflverse-data releases page: healthy, auto-updated; `schedules` + `stats_team` present in parquet. Latest-season check: do at M1 L1 download time.

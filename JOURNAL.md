# PathReview Contribution Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/106

**Issue title:** Shared test fixture for a sample user profile is missing from `tests/fixtures/`

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
Integration and eval workflows expect a shared sample portfolio at `tests/fixtures/sample_profiles/basic_profile.json`, but that fixture (and the `sample_profiles/` directory) was deleted from the repo. Without it, tests that need a realistic profile have to skip or invent one-off data, so coverage and evals stay inconsistent. A successful fix restores one reusable JSON fixture with a GitHub username, resume text, and two project repos so integration tests and the eval runner can load the same sample portfolio again.

**Branch name:** `test/106-restore-sample-profile-fixture`

**Branch URL (submit this):** https://github.com/Anush-Prabhu/pathreview/tree/test/106-restore-sample-profile-fixture

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger *(open the course “cohort issue ledger” link → Section 2B tab → add: Anush / Anush-Prabhu / #106)*

### "Is this right for me?" — selection notes

- **Scope fits Tier 1:** Estimated 1–2 hours; restore one JSON fixture under `tests/fixtures/sample_profiles/` — no API, agent, or RAG logic changes.
- **Clear acceptance criteria:** Issue names the exact path and required fields (GitHub username, resume, two repos). Success is concrete and reviewable.
- **Touches a bounded area:** Only the tests/fixtures tree (and any tests unskipped once the file exists). Low risk of cascading breaks.
- **Skills match:** Comfortable with JSON fixtures and pytest layout; good first issue for learning how PathReview models a portfolio before deeper subsystem work.
- **Why not a hotter bug:** Many Tier 1 bugs already have long claim threads. #106 is still Tier 1 / good-first-issue, has a short effort estimate, and teaches the data shape the rest of the pipeline uses.

### Progress this week

- Forked `ascherj/pathreview` → `Anush-Prabhu/pathreview`, added `upstream` remote.
- Claimed [#106](https://github.com/ascherj/pathreview/issues/106) on GitHub (Section 2B).
- Confirmed frontend loads at http://localhost:5173 (`npm run dev` in `frontend/`).
- Restored `tests/fixtures/sample_profiles/basic_profile.json` with a realistic sample portfolio (username `janedoe`, resume, two repos: `weather-app` + `task-api`).

# PathReview Contribution Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/106

**Issue title:** Shared test fixture for a sample user profile is missing from `tests/fixtures/`

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
Integration and eval workflows expect a shared sample portfolio at `tests/fixtures/sample_profiles/basic_profile.json`, but that fixture (and the `sample_profiles/` directory) is missing from the repo. Without it, tests that depend on a realistic profile have to be skipped or invent one-off data. A successful fix restores a single reusable JSON fixture with a GitHub username, resume content, and two project repos so integration tests and the eval runner can load a consistent sample portfolio again.

**Branch name:** `test/106-restore-sample-profile-fixture`

**Setup confirmation:** [ ] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger

### "Is this right for me?" — selection notes

- **Scope fits Tier 1:** Estimated 1–2 hours; restore one JSON fixture under `tests/fixtures/sample_profiles/` — no API, agent, or RAG logic changes.
- **Clear acceptance criteria:** Issue names the exact path and required fields (GitHub username, resume, two repos). Success is concrete and reviewable.
- **Touches a bounded area:** Only the tests/fixtures tree (and any tests unskipped once the file exists). Low risk of cascading breaks.
- **Skills match:** Comfortable with JSON fixtures and pytest layout; good first issue for learning how PathReview models a portfolio before deeper subsystem work.
- **Why not a hotter bug:** Many Tier 1 bugs already have long claim threads. #106 is still Tier 1 / good-first-issue, has a short effort estimate, and teaches the data shape the rest of the pipeline uses.

**Next steps before submit:** update **Setup confirmation** after `make run` succeeds at http://localhost:5173, and check **Cohort ledger** after adding your name / GitHub username / issue `#106` on the Section 2B tab.

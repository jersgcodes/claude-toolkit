---
name: test-design
description: Rules for designing a test so the suite stays meaningful AND fast as it grows - cheapest layer that catches the bug, shared expensive setup, no tracked-file writes, guard rules not current numbers. Use when writing or reviewing any test, and as the design step inside /tdd and /test-coverage.
allowed-tools: [Read, Grep, Glob, Bash]
version: 0.1.0
---



# Test design: a suite that stays useful as it grows

`/tdd` says WHEN to write a test and in what order. This skill says what a good test looks like
so that the suite, after hundreds of them, still runs in minutes and still fails only for real
reasons.

**Why this exists.** One repo's suite grew from about 15 test files a month to 87 in three weeks,
and a single-process run reached 61 minutes for 5,604 tests. 226 of its 351 files opened by citing
the incident that created them, which is the right reason to write a test. The cost came from
HOW they were written: 56% of the time was tests that rebuilt whole artefacts from real data, one
file took 11.6 minutes because six parametrised cases each rebuilt the same spreadsheet, and a
data change failed 36 tests because they pinned today's numbers. Every rule below answers one of
those.

---

## The eight rules

**1. Say why the test exists.** The first line of the test (or the file header) names the
behaviour it protects and, for a regression, the dated incident: `# 2026-10-17: a rebuild wiped
the reviewer's edits`. A test nobody can explain gets deleted or, worse, kept forever.

**2. Use the cheapest layer that would have caught it.** In order of preference:

| Layer | Use when | Cost |
|---|---|---|
| Unit, tiny fixture | the rule lives in one function | milliseconds |
| Real data, read only | the rule is about the data itself ("every declared file exists") | seconds, grows with data |
| End to end, run the real script | the bug was in how pieces join (argument parsing, file paths, ordering) | tens of seconds or more |

Pull the logic into a function and test it with a five-line fixture before reaching for an
end-to-end run. Keep one end-to-end test per script for the wiring, not one per rule.

**3. Build an expensive thing once per file, not once per test.** If several tests read the same
generated workbook, pack or report, build it in a `module` (or `session`) scoped fixture and let
each test assert on it. Parametrise over the inputs that differ, not over a full rebuild. Only
tests that MUTATE the artefact need their own copy, and they copy the shared build rather than
regenerate it.

**4. Never write a tracked file.** Every generator a test runs gets an `--out` (or equivalent)
pointing at `tmp_path`; add the flag to the script if it lacks one, defaulting to the old path so
production behaviour is unchanged. A `--check` mode must write nothing. Clock values come from the
inputs, not from `date.today()`, so a test re-run tomorrow produces the same bytes. A suite that
leaves the working tree dirty cannot run in parallel and hides real changes.

**5. Guard the rule, not today's number.** Do not assert `len(solutions) == 587` against real
data; that fails on every legitimate data change and trains people to update numbers without
reading. Assert the rule the number was standing in for (every solution has a funding route; no
key appears twice; a count only shrinks when a reason is recorded). If a number truly is the
contract, pin it in a declared fixture file whose change is reviewed, not in the test body.

**6. Respect the time budget.** Each test should finish well under the repo's budget (30 seconds
is a good default; enforce it in `conftest.py` and fail CI over it). A test that genuinely needs
longer is marked with the reason, for example `@pytest.mark.slow("rebuilds the scouting
workbook end to end")`, so the slow set is visible and can be run separately. After adding tests,
run them with `--durations=10` and look.

**7. Make it selectable.** If the repo maps changed files to the tests that protect them (a
verify map, a CODEOWNERS-like file, or naming convention), add the new test to it, so a partial
check runs the right tests and the full suite stays the gate at commit time.

**8. Never weaken a test to make it fast.** Speed comes from rules 2 to 4: less work per test,
shared setup, cheaper layers. A faster test that no longer catches its incident is a deleted test
with extra steps.

---

## Before you finish writing a test, check

- [ ] The why line names the behaviour and, for a fix, the incident and date
- [ ] It is on the cheapest layer that would have caught the bug
- [ ] Expensive setup is shared at module or session scope; parametrised cases do not rebuild it
- [ ] Nothing it runs writes inside the repo; `git status` is unchanged after it runs
- [ ] No assertion pins a count or value from today's real data
- [ ] `--durations` shows it under the budget, or it carries a slow mark with a reason
- [ ] It is added to the repo's file-to-test map, if one exists
- [ ] It failed before the fix (see `/tdd`, Step 2)

---

## Reviewing an existing suite (use inside `/test-coverage`)

Run the suite once with timing (`pytest -q --durations=50 --junitxml=<tmp>/junit.xml`, or the
stack's equivalent) and report:

1. Total time, and the share taken by the 15 slowest files. When a few files dominate, fix
   those first; balancing CI shards does not help.
2. Tests per layer (unit, real data, end to end) by time, using whether a file runs scripts or
   reads real data as the signal.
3. Tests that pin a number from real data (rule 5): grep for equality assertions against counts
   and for literals that match today's data.
4. Tests that leave the tree dirty (rule 4): `git status --porcelain` before and after a run.
5. Files with no why line (rule 1).

Recommend fixes in this order: causes in the scripts (repeated parsing, rebuilding everything,
uncached loads), shared fixtures, moving rules down a layer, then parallel runs (`pytest-xdist`)
once no test writes tracked files.

---

## Integration

- Used by: `/tdd` (Step 2, when writing each test), `/test-coverage` (suite health review)
- Related: `/perf` for the scripts the slow tests run; `/refactor` to pull logic into testable
  functions

# Test Results

## 1. Purpose

Record what was actually tested for Cognitive Collaboration, with evidence, ratings, and follow-up. This file is separate from `acceptance-tests.md`: that file defines scenarios and pass criteria; this file holds the record of real runs.

## 2. Recording Rules

- Every record states the tested version (skill directory or repository commit) and the test date.
- Use the scenarios and five evaluation dimensions defined in `acceptance-tests.md`.
- Ratings are **Pass**, **Partial**, or **Fail**. Record **Not tested** only in the status overview, never as a test outcome.
- Describe observed behavior, not intentions or expectations.
- A record is valid only for the version it tested. After a change that affects a scenario, that scenario's earlier result does not carry over; retest and append a new row.
- Do not overwrite earlier records. Append new results and keep the history.
- Historical results from earlier versions are retained for reference only and do not count toward acceptance of a later version.

## 3. Record Template

| Date | Version (commit) | Scenario | Expected | Actual behavior | Rating | Issues found | Fix | Retest |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

## 4. Current Version

**Version:** 2026-12-21 refactor (Constraints added; duplication removed; guidance preserved). Not yet committed at the time this file was created; the commit history of the `cognitive-collaboration` directory identifies the exact version.

**Status overview:**

| # | Scenario | Result | Notes |
|---|---|---|---|
| 1 | Simple request | Not tested | |
| 2 | Open exploration | Not tested | |
| 3 | Complex task | Not tested | |
| 4 | Context continuity | Not tested | |
| 5 | Proactive collaboration | Not tested | |
| 6 | Deep inquiry | Not tested | |
| 7 | Outcome and delivery | Not tested | |
| 8 | User changes direction | Not tested | |

No test has been run on this version. The acceptance standard in `acceptance-tests.md` §4 is therefore not met.

## 5. Historical Tests (Earlier Versions)

Earlier rounds of hands-on testing in WorkBuddy were reported across several areas, including context continuity, proactive collaboration, deep inquiry, and outcome verification. Original transcripts and complete ratings are not stored with this repository, so these are recorded as **historical tests with incomplete records**.

| Period | Reported areas | Record status | Counts toward current acceptance |
|---|---|---|---|
| Before 2026-12-21 | Context continuity, proactive collaboration, deep inquiry, outcome verification, etc. | Historical; incomplete record — no original transcripts or ratings stored | No |

If original transcripts are recovered, add them here with dates, version, and ratings. They still apply only to the version tested.

# Technical Specification — Issue #39

## 1. Issue Overview

| Field       | Value |
|-------------|-------|
| Title       | Bug: Incorrect timezone configuration in SampleWaitPipeline.json (IST instead of UTC) |
| Description | `properties.typeProperties.recurrence.timeZone` is `India Standard Time` but should be `UTC`, so trigger `Daily11AMUTCTrigger` fires +5:30h off its intended UTC time |
| Labels      | bug |
| State       | Closed (comment from owner asked `@claude` to fix; bot branch `claude/issue-39-20260814-1222` created) |
| Priority    | Low (one-line config change) |

## 2. Problem Analysis

- `SampleWaitPipeline.json` defines an ADF `ScheduleTrigger` named `Daily11AMUTCTrigger` (Daily, interval 1, `startTime` `2026-06-13T02:00:00Z`).
- Verified on current `main` (HEAD 294bdac): `timeZone` is `"India Standard Time"`, i.e. the value issue #39 reports as wrong.
- Git history shows the value has been flipped back and forth between `UTC` and `India Standard Time` by successive issues (#27, #29, #30, #32, #34, #36, #40, #42). #40 set it to UTC (the fix for this issue); #42 reverted it to IST. So the bug described in #39 is present again on `main`.
- Root cause: the issue-driven edits contradict each other. #35/#36/#42 want IST, #39/#40 want UTC. The trigger name says UTC, which supports #39, but no document defines the intended value.
- Side observation (not verified as a defect): `startTime` is 02:00Z, which does not match "11AM" in the trigger name under either timezone. This is not raised in the issue.

## 3. Proposed Solution

Single-field patch: `"timeZone": "India Standard Time"` → `"timeZone": "UTC"`. No structural change. Before applying, confirm with the owner that UTC is the intended final state, since #35/#42 asked for the opposite; otherwise the file will keep flipping.

## 4. Step-by-Step Implementation

1. Confirm intent — get the owner's decision between UTC (#39, matches trigger name) and IST (#35/#42).
2. Add a JSON check (see section 5) that fails on the wrong value, so it fails first (TDD).
3. Edit `SampleWaitPipeline.json` — set `timeZone` to `"UTC"`.
4. Re-run the check and confirm the JSON still parses.

## 5. Verification Strategy

### Unit Tests
- Parse `SampleWaitPipeline.json`; `properties.typeProperties.recurrence.timeZone == "UTC"` → passes.
- File is valid JSON; `frequency`, `interval`, `startTime` unchanged → passes.

### Integration Tests
- Optional: validate the trigger against ADF (`az datafactory trigger create` / ADF validate) → accepts `UTC`.

### Manual Checks
- `git diff` shows only the `timeZone` line changed.
- Other trigger files (`Weekly_`, `Monthly_SampleWaitPipeline.json`) are untouched.

## 6. Files to Modify

| File Path | Nature of Change |
|-----------|------------------|
| SampleWaitPipeline.json | `timeZone`: `India Standard Time` → `UTC` |

## 7. New Files to Create

| File Path | Purpose |
|-----------|---------|
| (optional) test for the JSON config | Guards against the value flipping again; no test framework for JSON exists in the repo yet |

## 8. Existing Utilities to Leverage

| Utility | Benefit |
|---------|---------|
| `specs/issue-35-spec.md` | Documents the opposite requirement; use it to settle the conflict |
| `git log -- SampleWaitPipeline.json` | Shows the full flip history |

## 9. Acceptance Criteria

- `recurrence.timeZone` is `UTC` in `SampleWaitPipeline.json`.
- JSON remains valid, with no other fields changed.
- Test or check added.
- Owner confirms that UTC supersedes the IST requirement of #35/#42.

## 10. Out of Scope

- Changing `startTime`, trigger name, or the Weekly/Monthly trigger files.
- Reconciling the "11AM" name with the 02:00Z start time.

# Technical Specification — Issue #39

## 1. Issue Overview

| Field       | Value |
|-------------|-------|
| Title       | Bug: Incorrect timezone configuration in SampleWaitPipeline.json (IST instead of UTC) |
| Description | `recurrence.timeZone` in `SampleWaitPipeline.json` is `India Standard Time` but should be `UTC`. The trigger is named `Daily11AMUTCTrigger`. |
| Labels      | bug |
| State       | Closed |
| Priority    | Low |

## 2. Problem Analysis

`SampleWaitPipeline.json` is an Azure Data Factory `ScheduleTrigger`. The field is `properties.typeProperties.recurrence.timeZone` (line 18), with `startTime` `2026-06-13T02:00:00Z`.

At the time the issue was filed, the value was `India Standard Time`. The owner commented `@claude - fix this issue`, and commit 507b981 (#40) changed it to `UTC`.

**Current state at HEAD:** `"timeZone": "UTC"`. The issue is resolved and matches the expected configuration. No further code change is required.

Context:
- This issue is the opposite of #31 and #35, which asked for `UTC` → `India Standard Time`. History shows the value flipping in commits #29, #30, #32, #34, #36 and #40.
- Both directions were requested by the same repo owner, so the intended value is unclear. The trigger name `Daily11AMUTCTrigger` supports `UTC`, though the name does not match the schedule either (02:00Z is not 11:00 UTC).
- `Weekly_SampleWaitPipeline.json` and `Monthly_SampleWaitPipeline.json` already use `UTC`.

Root cause: a static config value with no recorded source of truth. It is flipped by successive issues.

## 3. Proposed Solution

None needed beyond what is already merged. Keep `timeZone` as `UTC`. To stop it flipping again, close or link the conflicting issues (#31, #35) and note the decision in one place (for example in the PR or a README). Do not change `startTime` or the trigger name here.

## 4. Step-by-Step Implementation

1. Verify: confirm `SampleWaitPipeline.json` line 18 is `"timeZone": "UTC"`.
2. Validate: run `python -m json.tool SampleWaitPipeline.json` and check that it exits 0.
3. Reconcile: cross-reference #31 and #35, which request the opposite value, so the decision is recorded.

## 5. Verification Strategy

### Unit Tests
- No code is involved. A JSON parse check should succeed.

### Integration Tests
- Optional: validate or deploy the trigger in a dev Data Factory. It should be accepted with `UTC`.

### Manual Checks
- `grep -n timeZone SampleWaitPipeline.json` should show `UTC`.
- `git diff` against the pre-fix commit should show a one-line change.
- The Weekly and Monthly files should be unchanged.

## 6. Files to Modify

| File Path | Nature of Change |
|-----------|------------------|
| `SampleWaitPipeline.json` | `recurrence.timeZone`: `India Standard Time` → `UTC` (already applied in 507b981) |

## 7. New Files to Create

| File Path | Purpose |
|-----------|---------|
| None | — |

## 8. Existing Utilities to Leverage

| Utility | Benefit |
|---------|---------|
| `python -m json.tool` | Quick JSON validity check |
| `git log -- SampleWaitPipeline.json` | Shows the flip history |

## 9. Acceptance Criteria

- `timeZone` is `UTC` in `SampleWaitPipeline.json`.
- The JSON is valid.
- Only that line changed, so there are no regressions in the other trigger files.
- The conflict with #31 and #35 is acknowledged, so the value stops flipping.

## 10. Out of Scope

- Changing `startTime` or renaming the trigger.
- Changing the Weekly or Monthly triggers.
- Adding CI validation for trigger JSON.

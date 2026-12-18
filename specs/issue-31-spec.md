# Technical Specification — Issue #31

## 1. Issue Overview

| Field       | Value |
|-------------|-------|
| Title       | SampleWaitPipeline.json having invalid timeZone |
| Description | Reporter says `timeZone` in `SampleWaitPipeline.json` is `UTC` but should be IST. A screenshot is attached (not readable here). |
| Labels      | None (milestone: none, assignees: none) |
| State       | Closed |
| Priority    | Low |

## 2. Problem Analysis

`SampleWaitPipeline.json` is an Azure Data Factory `ScheduleTrigger` (`Daily11AMUTCTrigger`). The field is `properties.typeProperties.recurrence.timeZone` (line 18), with `startTime` `2026-06-13T02:00:00Z`.

Verified from git history: the value has flip-flopped between `UTC` and `India Standard Time` (commits #29, #30, #32, #34, #36, #40). **At HEAD (507b981) it is `UTC`**, so the issue's complaint is currently true again. The earlier spec in this file said the fix was in place. That is no longer accurate.

Related facts:
- The trigger name `Daily11AMUTCTrigger` says UTC. `startTime` is 02:00Z, which is 07:30 IST, so the name does not match the schedule either way.
- `Weekly_SampleWaitPipeline.json` and `Monthly_SampleWaitPipeline.json` also use `"timeZone": "UTC"`. The issue does not mention them.
- The most recent commit (#40) deliberately changed IST back to UTC. The repository does not say why.
- The "IST" value Azure Data Factory expects is the Windows ID `India Standard Time`.

Root cause: this is a static config value with no generating code. It is being changed back and forth across PRs, and there is no recorded decision on the intended value.

## 3. Proposed Solution

Confirm the intended timezone with the owner first, since #40 reverted it. If IST is confirmed, change the one field to `"India Standard Time"`. Do not touch the Weekly or Monthly triggers unless asked.

Trade-off: with `timeZone` set to IST, `startTime` `...02:00:00Z` is still interpreted as an absolute UTC instant, so the fire time is 07:30 IST. The wall-clock fire time only moves if `startTime` is also changed. The issue does not ask for that.

## 4. Step-by-Step Implementation

1. Confirm intent: ask the owner whether the revert in #40 was deliberate, and record the answer in the PR description.
2. Edit the field: in `SampleWaitPipeline.json` line 18, replace `"UTC"` with `"India Standard Time"`.
3. Optionally align the trigger name and `startTime` with the intended schedule, if the owner asks.
4. Validate the JSON (see section 5), then open a PR that references #31.

## 5. Verification Strategy

### Unit Tests
- No code is involved. A JSON parse check is enough: `python -m json.tool SampleWaitPipeline.json` should exit 0.

### Integration Tests
- Optional: run the Azure Data Factory validation or deploy to a dev factory. The trigger should be accepted with `India Standard Time`.

### Manual Checks
- `grep -n timeZone SampleWaitPipeline.json` should show `India Standard Time`.
- `git diff` should show exactly one changed line.
- The Weekly and Monthly files should be unchanged.

## 6. Files to Modify

| File Path | Nature of Change |
|-----------|------------------|
| `SampleWaitPipeline.json` | `recurrence.timeZone`: `UTC` → `India Standard Time` (line 18) |

## 7. New Files to Create

| File Path | Purpose |
|-----------|---------|
| None | — |

## 8. Existing Utilities to Leverage

| Utility | Benefit |
|---------|---------|
| `python -m json.tool` | Quick JSON validity check |
| `git log -- SampleWaitPipeline.json` | Shows the history of the value flipping |

## 9. Acceptance Criteria

- `SampleWaitPipeline.json` has `timeZone` set to the owner-confirmed value (IST per the issue).
- The JSON is valid.
- Only the intended line changed, so there are no regressions in the Weekly or Monthly triggers.
- The PR notes why #40 is being reversed, to stop further flip-flopping.

## 10. Out of Scope

- Changing the Weekly or Monthly trigger timezones.
- Renaming the trigger or rescheduling `startTime`, unless the owner requests it.
- Adding CI validation for trigger JSON.

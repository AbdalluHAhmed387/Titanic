# Code review

Purpose: identify defects and regressions before changes land.

Use for PRs, scripts, notebooks, and configuration changes.

1. Read repository guidance and the diff first.
2. Trace changed behavior to callers, data contracts, and tests.
3. Check edge cases, error handling, validation, permissions, and secrets.
4. Run the smallest relevant checks and record exact results.
5. Report actionable findings by severity with file/line references.

Never claim checks passed unless executed. Avoid unrelated refactoring.
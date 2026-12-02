# Migration scope

## Baseline and data

- PHP source, framework version, and whether it can run in this environment
- Rust destination, toolchain, framework version, and enabled features
- Data plan: empty database with isolated fixtures, or authorized snapshot rehearsal
- Shared stores and write ownership where both runtimes operate
- Supported startup command and bootstrap behavior on an empty database

## Slices in implementation order

| User-visible outcome and entry points | Included and deferred behavior | Dependencies and shared writes | Implementation status |
| --- | --- | --- | --- |
| | | | |

## Acceptance evidence

Use one row per material criterion. Evidence may include HTTP status, rendered state, data changes, or side effects.

| Slice and criterion | Fixture or reproduction steps | PHP evidence | Rust evidence | Result and approved differences |
| --- | --- | --- | --- | --- |
| | | | | |

Use evidence labels such as verified on both runtimes, verified in Rust against PHP source, or open. Record visual checks separately from backend behavior when the slice has a user interface.

## Decisions and open items

| Decision or blocker | Affected behavior and scope | Evidence or user choice | Remaining work |
| --- | --- | --- | --- |
| | | | |

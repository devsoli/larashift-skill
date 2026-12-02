---
name: larashift
description: Migrate a Laravel PHP application or an individual route, job, or feature to the official Laravel Rust framework. Verify native framework support for the pinned Rust version, preserve observable PHP behavior with test-driven development, and ask the user to decide how to handle missing capabilities. Use for migration planning, implementation, and parity verification.
---

# LaraShift

Preserve the existing application contract and implement it using idiomatic Rust and the official Laravel Rust framework. Work in small, runnable slices that reach the normal HTTP, job, event, or command entry point.

## Scope the migration around user-visible outcomes

For a single endpoint, trace only the dependencies needed to exercise its contract. For a project-wide request, inventory HTTP routes, CLI commands, scheduled tasks, queue consumers, and package-provided entry points. Cross-check runtime registration against source and tests. Group entry points by business capability and shared writes.

For each proposed slice, record its outcome, entry points, included and deferred behavior, state it reads or writes, prerequisites, PHP baseline, and a testable exit condition. Link the source paths behind estimates. Mark unknowns explicitly. Order slices by dependencies, then choose a representative first slice with a reproducible fixture and a reversible switch. Keep a transaction and its invariants together. Split a producer from its consumer only after testing the payload across runtimes.

For example, order lookup can move on its own if both runtimes can read the same records and enforce the same access policy. Moving order submission requires tracing stock reservation, transaction commit, and dispatch. A test that observes only the HTTP response cannot close that slice.

For a directory-to-directory request, resolve the PHP source and Rust destination before editing. Confirm the source is a Laravel application and inspect any existing destination before scaffolding. Keep the PHP project as the parity baseline. Work in the Rust destination and use isolated test fixtures. If a distinct destination was omitted, use an available sibling directory named after the source with a `-rust` suffix and state that assumption. For a project-wide migration plan, use the [scope template](assets/migration-scope.md) when a written handoff is useful.

For a planning request, deliver this ordered scope and open decisions before creating a target project. During implementation, update scope when a newly discovered dependency changes acceptance or sequencing.

## Establish versions and behavior

- Read repository instructions and the target scaffold's Laravel Rust guidance when present. Identify the PHP version and installed packages from Composer, the Laravel Rust version and enabled features from Cargo, and the target toolchain from the repository. When implementation requires a new target, follow the [official installation guide](https://laravel.com/rust/docs/installation) and use the Laravel CLI's `laravel new <app> --rust` in the intended target directory. Record the resolved versions. The documentation can describe newer APIs than the pinned release.
- Trace each slice from its entry point through middleware, authorization, validation, models, transactions, listeners, jobs, and downstream integrations. Read the relevant PHP tests and schema. Capture the observable behavior, including errors, stored data, and side effects. Add a PHP characterization test or capture a reproducible baseline with sanitized fixtures when evidence is missing and the runtime is available. Identify any baseline limitation explicitly.
- Map each relevant PHP behavior to a documented Laravel Rust capability for the selected version and feature flags. Use [framework and compatibility checks](references/framework-and-compatibility.md) when researching a subsystem or planning coexistence.

Before running discovery, scaffolding, or tests, consult the [commands by migration phase](references/commands.md). Use the harness's file and terminal capabilities with the source or destination as the working directory. Report missing tools and continue work that can be verified without them.

## Choose the baseline and data plan

- At the start of implementation, check whether PHP can boot with its installed dependencies, whether the pinned Rust toolchain is usable, and whether the destination is writable. If PHP cannot boot, record the blocker and read controllers, requests, services, templates, schema and existing tests. Continue independent Rust work. Mark those findings as source comparisons and reserve runtime parity claims for cases run on both runtimes.
- Establish whether there is existing data to carry over. When the destination starts empty, verify schema initialization and run representative workflows with isolated fixtures. When existing data must move, rehearse with an authorized snapshot and compare constraints, relationships, and business totals. Keep fixtures and snapshot credentials out of release artifacts.
- Record user decisions in observable terms. For example, distinguish a history page and API from writing audit events and from operational logging. State which behavior the decision covers and clarify only when an unresolved distinction materially changes the work.

## Ask the user about missing capabilities

- Record the PHP feature, package or extension, the behavior callers rely on, the pinned Rust version and enabled features, and evidence from official docs, release source, or a compile check. Distinguish equivalent support, partial support, confirmed absence, and unverified support. Documentation silence alone leaves support unverified.
- For a missing or materially incomplete equivalent, tell the user what would differ and ask them to choose among feasible options, such as keeping that slice in PHP, approving a specific adapter or dependency, or explicitly changing or deferring the behavior. Explain compatibility, data, and operational implications as applicable. Wait for the decision before implementing the affected behavior or changing its contract. Continue independent slices.
- Treat a substantial unresolved compatibility question the same way after checking the relevant source and configuration. Record the decision with the affected tests. Apply approved changes only to the behavior covered by that decision.

## Migrate test-first

1. **Red.** Write and run the first Laravel Rust test before implementing the slice. Assert the PHP contract through the target entry point. Establish that it fails for the expected missing behavior and diagnose build, fixture, or environmental failures separately.
2. **Green.** Implement the smallest change that satisfies the test using documented Laravel Rust facilities. Run it again. Extend the cycle for invalid input, authorization, existing data, and relevant failure or retry paths.
3. **Refactor.** Simplify the implementation with the assertions intact, then rerun the slice and broader regression suite. For data-dependent behavior, verify against the deployed engine and driver with isolated fixtures.
4. **Verify.** Run the repository's checks or the applicable defaults `cargo fmt --all -- --check`, `cargo clippy --all-targets`, and `cargo test` with the project's workspace and feature selection. Report the commands and outcomes, any approved differences, and checks that could not run. Claim parity only for behavior supported by evidence.

Use Laravel's [testing harness](https://laravel.com/rust/docs/testing) and `#[laravel::test]` for full-stack tests. Use framework factories, database refresh, fakes, and controllable time when applicable. Assert dispatch with a fake and test execution separately when worker behavior matters. Use a committed fixture in a dedicated test database for behavior that requires a real external worker or a transaction commit. Use ordinary Rust unit tests for pure computations.

## Verify acceptance through normal entry points

- Give each slice observable acceptance criteria tied to an HTTP request, command, or job. Include the relevant response, stored state and side effects. Track implementation and evidence separately. Label each criterion as verified on both runtimes, verified in Rust against PHP source, or still open. Record approved differences with the affected criterion.
- For a runnable app, check a fresh local start as soon as the start command exists. Use the documented command with an isolated, empty database and verify that schema initialization, the homepage, and a session-backed page work. If the startup contract requires an explicit migration step, exercise that sequence. Restart against the same fixture to check that initialization is repeatable and preserves data. Apply this check again if startup or migrations change.
- Use the same representative fixture across related entry points. For example, verify that a reading outside a room-specific threshold produces the same warning on save, in the observations list, and on the room screen. Reuse shared rules for date conversion, number normalization and precise units where the application uses them across slices.
- Treat UI behavior and visual parity as separate checks. For an interface migration, exercise representative success, empty and validation states, plus the same navigation on mobile and desktop. Record which screens were compared and what still differs. Passing backend tests establishes only the behavior those tests exercise.

## Implement in idiomatic Rust

- Use the framework router, middleware, typed extractors, validation, authorization, response types, container, and persistence or integration APIs where they cover the required behavior. Keep the framework's web/API middleware semantics and adapt application code within its documented extension points. Use Laravel's own database query facilities for queries that go beyond its model API.
- Model domain invariants with structs, enums, newtypes, and precise boundary types. Keep omitted, null, and supplied values distinct when the PHP contract distinguishes them. Make borrowing the default when ownership is unnecessary, and clone or share state for a concrete ownership requirement.
- Use `Option` for absence and `Result` for recoverable failure, propagate with `?`, and map domain errors to documented Laravel responses at the boundary. Preserve internal error context and the public error contract. Keep request and job paths free of panic-based error handling and use safe Rust for application logic.
- Use async framework APIs for I/O and the documented Laravel task facility for unavoidable blocking work. Preserve transaction, after-commit, retry, and idempotency semantics. Keep concurrency bounded by the application's workload and driver limits.

Review ownership at task boundaries. Move owned inputs into spawned tasks, keep lock guards short-lived, and release synchronous guards before awaiting I/O. Use exhaustive matches for domain states. Introduce a trait where callers need a real behavioral boundary. Check integer ranges, decimal precision, and serialization against PHP fixtures before choosing Rust field types.

## Optional performance measurement

Enable this workflow only when the user requests performance measurement. For ordinary migrations, proceed directly through parity tests and the project's existing checks. When requested, use the [performance measurement guide](references/performance.md) to choose the workload, baseline, and tool for the question.

A migration plan can stop after identifying mapped slices, acceptance criteria, and decisions needed. An implementation slice is complete when its tests and checks pass and any approved contract changes are recorded.

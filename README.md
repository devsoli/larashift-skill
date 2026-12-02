# LaraShift

**Migrate Laravel PHP to Laravel Rust with tests that capture what your application does today.**

LaraShift is an [Agent Skill](https://agentskills.io/) for planning and implementing migrations to the [Laravel Rust framework](https://laravel.com/rust). Start with a single route, queued job, or feature, or map an entire application into independently verifiable slices.

## Install

Run this from your project directory with Node.js and npm available. Choose your coding agent when prompted.

```bash
npx skills add devsoli/larashift-skill --skill larashift
```

Open your coding agent with access to the PHP source and, if it already exists, the Rust target. Ask it to use LaraShift. In Codex, you can invoke it explicitly with `$larashift`.

## Try it

| Goal | Example prompt |
| --- | --- |
| Plan a migration | “Use LaraShift to plan the migration of this Laravel app to Laravel Rust. Inventory the routes, commands, and jobs, then propose a first slice with testable exit criteria. Plan only.” |
| Port one endpoint | “Use LaraShift to migrate `GET /api/orders/{id}` from `./php-app` to `./rust-app`. Capture the PHP baseline and cover the success, forbidden, and missing-order responses.” |
| Verify an existing port | “Use LaraShift to compare the PHP and Rust order submission flows. Check validation errors, database writes, and queue dispatch. Report which behaviors you verified by running both applications.” |

## How LaraShift works

1. **Capture the PHP contract.** Trace the entry point through validation, authorization, persistence, and side effects. Use existing tests or reproducible fixtures to capture behavior.
2. **Check framework support.** Match each behavior to the pinned Laravel Rust version and enabled Cargo features. If support is missing or materially incomplete, LaraShift surfaces the trade-offs so you can choose how to proceed.
3. **Implement test-first.** Write a failing Rust test for the expected behavior, then implement the slice through its normal HTTP, CLI, or job entry point.
4. **Report parity with evidence.** Compare responses, stored state, and side effects where applicable. The report identifies which cases ran on both runtimes, which were compared against PHP source, and which remain open.

For implementation and runtime verification, provide the project’s PHP and Rust dependencies and any services the slice needs, such as a test database or queue. Isolated fixtures make runs reproducible. If PHP cannot boot, LaraShift can still inspect the source and verify the Rust implementation where possible.

## Explore the skill

- [Skill instructions](SKILL.md)
- [Migration scope template](assets/migration-scope.md)
- [Framework and compatibility checks](references/framework-and-compatibility.md)
- [Commands by migration phase](references/commands.md)
- [Optional performance measurement](references/performance.md)

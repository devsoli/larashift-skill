# Commands by migration phase

Prefer documented project scripts and CI commands. Inspect manifests and test configuration before running commands that boot the application.

| Phase | Working directory | Commands and purpose |
| --- | --- | --- |
| Identify versions | PHP source | `php -v`, `composer --version`, and `php artisan --version`. Inspect `composer.json` and `composer.lock` for dependencies and scripts. |
| Inventory entry points | PHP source | Use `php artisan route:list` and, when scheduling is in scope and supported, `php artisan schedule:list`. Cross-check jobs, commands, middleware, and package registrations in source. |
| Characterize behavior | PHP source | Run the existing test runner against an isolated test configuration, for example `php artisan test --filter OrderLookupTest` when supported. Use the existing Pest or PHPUnit command if the project defines one. |
| Scaffold a new target | Destination parent | Check `rustc --version`, `cargo --version`, and `laravel --version`. Follow the official Laravel Rust installation guide for the selected release. Create the target with `laravel new store-rust --rust` when the selected destination is `store-rust`. |
| Verify the Rust port | Rust destination | Inspect `Cargo.toml`, `Cargo.lock`, and `rust-toolchain.toml` when present. Run `cargo test <test-filter>` for Red and Green. Run the broader `cargo test`, `cargo fmt --all -- --check`, and `cargo clippy --all-targets` with the workspace, feature, and target selection used by the project. |
| Verify database setup | Rust destination | Inspect test database configuration before invoking tests or migrations. If schema setup is part of the task, run the documented Laravel Rust migration command against the intended disposable database. |

Use the same fixtures and isolated configuration for PHP and Rust comparisons. If a command fails because the app or test environment cannot boot, resolve or report that blocker separately from a behavior assertion. For opt-in performance tools, see the [performance guide](performance.md).

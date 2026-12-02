# Framework and compatibility checks

Use the docs for the relevant subsystem, then confirm the selected Cargo version, features, and runtime driver. For a beta version, the checked-out release source and a focused compile or behavior test help resolve differences between the docs and the application.

| PHP behavior to trace | Laravel Rust documentation and parity checks |
| --- | --- |
| Routes, controllers, middleware, and form requests | [Routing](https://laravel.com/rust/docs/routing), [validation](https://laravel.com/rust/docs/validation), and [responses](https://laravel.com/rust/docs/responses). Check middleware order, the API prefix, route binding, status, redirects, headers, response shape, and error bags. Use typed input with explicit authorization and `Sometimes<Option<T>>` where omission differs from null. |
| Guards, policies, sessions, and credentials | [Authentication](https://laravel.com/rust/docs/authentication), [authorization](https://laravel.com/rust/docs/authorization), and [session](https://laravel.com/rust/docs/session). Test guest and forbidden behavior separately. Where existing clients must carry over, verify PHP-issued credentials and preexisting hashes, tokens, cookies, or encrypted values with sanitized fixtures and test keys. |
| Eloquent, query builder, and migrations | [Models](https://laravel.com/rust/docs/models), [database](https://laravel.com/rust/docs/database), and [migrations](https://laravel.com/rust/docs/migrations). Inspect PHP scopes, casts, observers, relationships, and serialization. Check existing-row compatibility, ordering, pagination, decimals, time zones, constraints, and rollback. Use Laravel's bound query APIs for raw SQL. |
| Jobs, events, and integrations | Use the relevant queue, scheduler, event, mail, storage, and other guides in the [Laravel Rust documentation index](https://laravel.com/rust/docs/installation). Check worker payloads, dispatch and commit timing, retries, deduplication, and failed jobs. A shared driver establishes connectivity. Test payload and execution compatibility separately. |
| Views and frontend | Consult the Inertia, Views, and Templates guides in the [documentation index](https://laravel.com/rust/docs/installation). Verify the existing frontend's public behavior, including shared props, redirects, and validation display. Check each PHP-only directive, component, or package used by the slice. |

## Baselines and coexistence

For a parity comparison, replay the same inputs against equivalent starting state. Normalize only agreed nondeterministic values, such as generated request IDs. Assert both public output and side effects. Check that rejected requests leave protected state unchanged.

If both runtimes will coexist, identify the schema migration owner and test shared reads, writes, and rollback on a disposable copy using the production database engine. Verify the migration ledger and framework-owned tables before using Laravel Rust migrations against an existing schema. Determine which runtime owns each scheduled command and consumes each job type. Prove wire and storage compatibility before sharing a queue, session store, cache namespace, or token store. Surface unresolved differences through the user decision step.

For a migration that includes rollout planning, document how traffic and background work switch, what existing jobs or sessions require, and how to return to the PHP runtime without losing writes. Treat rollout execution as a separate action from writing and testing the port.

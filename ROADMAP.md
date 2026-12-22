# Memento Mori — Laravel backend roadmap

This roadmap expands the notification delivery and backend part of the existing [product roadmap](README.md). It does not replace the original vision of Memento Mori or change the order of its philosophical and platform goals.

## Why Laravel?

Memento Mori already has a Next.js web application, a Python CLI, a curated content library and a Web Push delivery system. The server currently manages subscriptions, queues, scheduling, retries and process locking through custom TypeScript code and JSON files.

Relevant existing files:

- `lib/server/data.ts` — JSON persistence
- `lib/server/subscriptions.ts` — device subscriptions, preferences and delivery history
- `lib/server/queue.ts` — persistent delivery queue
- `lib/server/schedule.ts` — notification timing rules
- `lib/server/scheduler.ts` and `scripts/scheduler.ts` — scheduling and delivery loop
- `lib/server/lock.ts` — scheduler process locking
- `lib/server/delivery-service.ts` and `app/api/` — delivery API
- `lib/delivery-api.ts` — frontend API client

This implementation is suitable for a prototype, but managing concurrent JSON updates, failure recovery and background processing becomes more difficult as the number of devices grows. Laravel provides an established foundation for database migrations, transactions, background jobs, scheduling, validation, authorization and testing.

The goal is not to introduce PHP for its own sake. Laravel should reduce the amount of infrastructure Memento Mori maintains and make notification delivery more reliable. If it does not achieve that, keep the existing backend and improve it instead.

## Target architecture

```text
Next.js frontend / PWA
          |
          | HTTP API
          v
Laravel backend
  |-- Subscription and preferences API
  |-- Content selection and delivery service
  |-- Scheduler
  |-- Queue workers --> Web Push --> Browser / PWA
  |
  +-- Relational database
       
Python CLI (independent, offline)
Optional AI service (future, only if needed)
```

- Keep the existing Next.js frontend, service worker, notification permission flow and Python CLI.
- Use Laravel only for the server-side application and delivery infrastructure.
- Use SQLite for simple local development and PostgreSQL for production. Begin with a database-backed queue; introduce Redis only if measured workload or operational needs justify it.
- Reuse the current curated content, stable content IDs and notification rules. Keep one authoritative content source or a reproducible export so the Laravel, web and CLI versions do not silently diverge.
- Use a maintained, compatible Web Push package or library for VAPID and browser push delivery; Laravel's notification system alone does not implement browser Web Push.
- Do not introduce accounts, cloud synchronization, AI services or microservices as prerequisites for the migration.

## Milestone 1 — Prove that Laravel is a better backend

- [ ] Document the existing API contracts, notification payloads and scheduling behavior, including the status, preferences, pause and subscription endpoints.
- [ ] Run the existing tests and establish a baseline using synthetic subscriptions. Record job-processing latency, duplicate attempts, recovery behavior and deployment complexity.
- [ ] Create an isolated Laravel application under `backend/` using a supported PHP and Laravel release.
- [ ] Add a database-backed proof of concept for device subscriptions and a scheduled notification job using a fake push sender.
- [ ] Compare the proof of concept with the current TypeScript implementation for persistence, concurrency, retries, testing and maintenance cost.
- [ ] Record the decision in a short architecture note. If Laravel adds more operational complexity than it removes, stop the migration.

**Completion criteria:** The proof of concept is tested and demonstrates a concrete advantage in at least one of the existing delivery or persistence problems without weakening product behavior or privacy. Laravel adoption is a decision, not a mandatory outcome.

## Milestone 2 — Build the delivery API and persistence layer

- [ ] Add Eloquent models and migrations for push subscriptions, delivery preferences, delivery history and scheduled delivery state; keep the schema as small as possible.
- [ ] Store stable identifiers and enforce uniqueness and referential integrity in the database. Use transactions for subscription updates and related scheduling state.
- [ ] Implement subscription creation, renewal and removal, delivery status, preference updates, pause and resume.
- [ ] Preserve the current frontend API semantics and payloads where practical. Document any necessary breaking changes.
- [ ] Keep subscriptions accountless by default. Introduce a revocable per-device credential or another verified ownership mechanism for reading or changing subscription state. A push endpoint URL by itself is not authentication.
- [ ] Validate requests, constrain allowed push destinations and outbound requests, implement rate limits, and prevent unauthorized access to other devices.
- [ ] Treat push endpoints and subscription keys as sensitive data. Protect them in storage and backups, avoid returning them unnecessarily, and redact them from logs.
- [ ] Provide deletion and opt-out behavior that removes or invalidates scheduled deliveries and respects existing privacy expectations.
- [ ] Implement an import command for the old subscription, queue and outcome JSON files. Support dry runs, validation, repeatable imports and explicit error reporting. Do not silently discard malformed records.

**Completion criteria:** API feature tests pass against a clean migrated database. Subscription changes are isolated, unauthorized requests fail, and a dry-run import reconciles input records against expected output. No user-facing frontend redesign is required.

## Milestone 3 — Replace custom scheduling and queue infrastructure

- [ ] Preserve configurable frequency, active hours, quiet hours, user time zones, daily limits, pause/resume, randomized timing and repeat prevention.
- [ ] Port or adapt the domain behavior from `lib/server/schedule.ts`, `lib/server/scheduler.ts` and the content selector. Reuse shared test fixtures with a controllable clock and random source.
- [ ] Use Laravel Scheduler to find due deliveries and enqueue jobs.
- [ ] Use Laravel Queues to process jobs, with bounded retries, backoff, timeouts and failed-job monitoring.
- [ ] Use database constraints, atomic job claims and appropriate shared locks to prevent overlapping schedulers or workers from claiming the same logical delivery. Recheck preferences and subscription validity immediately before sending.
- [ ] Give each logical delivery an idempotency identifier. Handle the case where a worker crashes after the push provider accepts a message but before the delivery is recorded; do not claim exactly-once delivery from Web Push. Design for bounded duplicate risk and use a stable notification tag where appropriate.
- [ ] Integrate Web Push and preserve service-worker payload compatibility. Keep VAPID keys stable when migrating existing subscriptions, and use secure environment configuration.
- [ ] Retry transient failures, respect provider throttling, and remove or disable expired subscriptions when appropriate. Keep delivered, failed, skipped and expired outcomes distinguishable.
- [ ] Implement scheduler and worker health checks and record useful operational metrics without collecting personal reflections.

**Completion criteria:** Automated tests cover normal delivery, time zones and daylight-saving transitions, quiet hours, daily limits, expired subscriptions, retry exhaustion, concurrent workers, restart recovery, and a preference change while a job is queued. There is no deliberate dual delivery by the Laravel and legacy schedulers.

## Milestone 4 — Integrate the frontend and deploy safely

- [ ] Connect the existing Next.js API client to Laravel. Prefer a same-origin reverse proxy where practical; otherwise configure explicit allowed CORS origins and an appropriate credential model.
- [ ] Keep the existing PWA UI, installation flow and local content experience working without a backend when possible.
- [ ] Test Web Push with a closed application on supported Android and Windows browsers, including denied permission and renewed subscriptions.
- [ ] Provision the PHP runtime, database, scheduler and supervised queue worker. Start with one deployable application rather than a distributed architecture.
- [ ] Add environment examples, local development instructions, an operational runbook, migrations and backup/restore procedures.
- [ ] Add CI for PHP tests, formatting and static analysis, with frontend tests and builds preserved. Run integration tests when shared contracts change.
- [ ] Test against PostgreSQL before production, including concurrent job claims.
- [ ] Stage the migration: back up legacy data and VAPID configuration, stop the old sender, import and reconcile data, then enable the new sender. Never run both active senders against the same subscriptions.
- [ ] Provide a cutover and rollback plan that accounts for notifications already sent, pending jobs and preferences changed after migration. Do not restart the old scheduler blindly from a stale backup.
- [ ] Keep GitHub Pages for static content if desired, but deploy Laravel on a server that can run PHP, scheduled commands, database connections and background workers.

**Completion criteria:** The PWA receives real push notifications through Laravel, the delivery API passes contract tests, deployments are reproducible, and a recovery rehearsal succeeds. Once parity is verified, remove redundant TypeScript server infrastructure and update documentation.

## Milestone 5 — Improve Memento Mori after the migration

Only introduce new backend features after notification delivery is stable.

- [ ] Improve content diversity and non-repeating selection while keeping the curated content library authoritative.
- [ ] Add optional theme preferences and explicit feedback, without turning Memento Mori into a productivity tracker or engagement-maximizing platform.
- [ ] Evaluate a lightweight content administration interface only if editing and reviewing the content becomes difficult; do not add an admin panel just to use another Laravel package.
- [ ] Evaluate an AI attendant separately. Laravel may orchestrate API calls or background generation, while Python can handle retrieval, embeddings or model-specific work if that is the better tool. Do not build a second service unless required.
- [ ] Keep personal reflections local by default. Require explicit permission before synchronizing or sending personal context to external AI providers.
- [ ] Measure notification delivery reliability, latency, duplicate attempts, recovery and operational cost against the original baseline. Document where Laravel helped and where it did not.

**Completion criteria:** Improvements are supported by actual product needs and evidence. The system delivers thoughtful notifications reliably, remains privacy-conscious and is no more complicated than necessary.

## Out of scope

- Rewriting the React/Next.js frontend in Blade or Livewire.
- Rewriting the Python CLI in PHP.
- Introducing Redis, Kubernetes, microservices or a separate AI backend without a concrete reason.
- Making account registration mandatory to receive notifications.
- Replacing the product's philosophical direction with a conventional reminder or social media application.

## References

- [Laravel task scheduling](https://laravel.com/docs/scheduling)
- [Laravel queues](https://laravel.com/docs/queues)
- [Laravel notifications](https://laravel.com/docs/notifications)
- [Laravel database](https://laravel.com/docs/database)
- [Laravel testing](https://laravel.com/docs/testing)

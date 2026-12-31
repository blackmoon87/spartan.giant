# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Blade: the inline form `@section('name', $value)` now escapes `$value`, as
  Laravel does. `@yield` prints sections raw, so a section filled from user
  input (`@section('title', $post['title'])`) was an XSS hole. Values written
  with `@lang()` or `{{ }}` are escaped once, as before. Compiled views are
  rebuilt automatically (compiler version 4).

### Changed

- Sessions are lazy. A request without the session cookie gets no session —
  and no session file — until something is written to it (a login, a flash
  message, a form's CSRF token). Previously every request started one and the
  CSRF token was generated at boot, so every bot, health check and API call
  wrote a session file: 20,000 cookieless requests left 20,000 files, and
  throughput fell as the directory grew. Hello-world framework cost went from
  ~192 µs to ~68 µs; bearer-token API requests write no session at all.
  - The CSRF token is created on first use: `@csrf`, `csrfTokenValue()` or the
    new `Application::csrfToken()`.
  - `Request::validateCsrf()` rejects a request whose session holds no token
    (an empty submitted token no longer compares equal to a missing one).
  - A failed FormRequest flashes errors and old input only when it redirects
    back to a form; JSON clients get the 422 body and no session.
  - A session write after output has been sent logs one warning per request
    (the data still works for that request, as before).
  - The root and helpdesk layouts no longer print a `csrf-token` `<meta>` tag
    (neither has JavaScript); add it only to pages that send AJAX requests.


- `QueryBuilder::pluck()`: a bare column name that is ambiguous after `join()`
  now throws a `PDOException` that says to qualify it (e.g.
  `pluck('users.name')`) instead of only the raw driver error, which is kept
  as the previous exception. Behaviour is otherwise unchanged.

### Fixed

- `Router`: a `HEAD` request is answered by the matching `GET` route instead
  of a 404, so uptime monitors and health checks that send `HEAD` work.
- `QueryBuilder`: `first()`, `count()`, `exists()` and the count query inside
  `paginate()` now close their cursor. Statements are cached and reused, and
  one left mid-result kept its SQLite read lock (or WAL snapshot) for the rest
  of the process: under concurrent writes most writers failed at once with
  "database is locked", and the connection's own later queries with error 21.
  20 parallel writers went from 65 of 1,000 ticket flows succeeding to 1,000
  of 1,000 (and 5,000 of 5,000 with 50 writers). `cursor()` also releases its
  lock when the caller stops iterating early.
- `DatabaseQueueDriver::fetchPending()` claims jobs with `BEGIN IMMEDIATE` on
  SQLite, so parallel workers wait for each other instead of failing with
  "database is locked" (16 workers, 3,000 jobs: 0 errors, every job run once).

### Added

- `examples/helpdesk`: a complete example application (support tickets with
  roles, policies, uploads, queued notifications, tagged cache and a token
  JSON API).

### Removed

- The `examples/` apps (`blogger`, `taskforge`) and their screenshots in
  `docs/screenshots/`.
- Test and benchmark files: `tests/`, `phpunit.xml`, `BENCHMARKS.md`,
  `docs/ai/testing.md`, the example apps' `test.php` / `heavy_stress_test.php`,
  and the `phpunit/phpunit` dev dependency. PHPStan (`composer analyse`) remains.

### Added

- AI assistant guide: `AGENTS.md` (canonical, auto-loaded by Codex, Cursor,
  Copilot and other agents), `CLAUDE.md` (imports it), `.github/copilot-instructions.md`,
  and verified topic guides in `docs/ai/` — database, HTTP, views, auth
  (login / registration / logout / roles / gates), validation, services.
- AI guides for JSON APIs (token auth, CORS, JSON errors), third-party Composer
  packages (policy: built-in first, user approval, wrap in a service), testing,
  and deployment (production checklist, Nginx/Apache, cron, custom CLI
  commands, FrankenPHP worker mode).
- `errors()` / `errors('field')` helper for validation messages in views
  (`@flash()` is for strings and failed on the error array).
- `src/Views/error_500.php` in the skeleton (the 500 page rendered
  "View [error_500] not found.").
- Distributable package: the framework is now `spartan/framework`, autoloaded
  under the `Spartan\` namespace from `framework/src/`. The application skeleton
  keeps the `App\` namespace in `src/`.
- `Spartan\Paths` resolves the project root, so the framework no longer infers
  paths from its own location and can be installed in `vendor/`.
- PHPUnit test suite (379 tests) alongside the existing dependency-free runner.
- PHPStan static analysis at level 5, clean.
- GitHub Actions CI: PHP 8.1–8.4 matrix, lowest-dependency run, static analysis,
  coverage, and a job that boots an example application and checks its routes.
- `SECURITY.md` with a private disclosure process and application hardening notes.
- Trusted-proxy support: `TRUSTED_PROXIES` (IPs, CIDR ranges, or `*`).
- `Cache::increment()` with atomic counters (file locking, or Redis `INCR`).
- `JobQueue::reclaimStale()` returns jobs abandoned by a dead worker.
- `Session::start()` / `Session::close()` for worker-mode request lifecycles.

### Fixed

- **`composer install --no-dev` broke the skeleton:** `App\` is mapped only under
  `autoload-dev`, so production installs could not load any controller.
  `public/index.php`, `spartan` and `worker.php` now always register the
  `App\` namespace (and the framework when `vendor/` is absent — `worker.php`
  previously failed without `vendor/`).
- **Worker mode resumed the previous request's session.** PHP keeps the session
  ID after `session_write_close()`, so a request without a cookie inherited the
  last user's session. `Session::start()` now re-reads the current cookie.
- **The skeleton had no CSRF protection.** `public/index.php` now registers
  `CsrfMiddleware` globally; the contact form carries the token.
- **Open redirect.** `Response::redirect()` accepted `//evil.com`, `/\evil.com`,
  `https://app.com.evil.com` and `https://app.com@evil.com`. Absolute targets
  must now match the app URL's scheme, host and port exactly.
- **File cache returned expired or overwritten values** through the has()/get()
  memo. The memo is gone; `Cache::remember()` now does a single read itself
  (also one Redis round-trip instead of two), and a reader no longer deletes an
  entry it catches mid-write.
- **Forged client IPs behind a proxy.** `getIp()` trusted the left-most
  `X-Forwarded-For` entry; it now walks right-to-left past trusted proxies.
  `isSecure()` only honours `X-Forwarded-Proto` from a trusted proxy.
- **Column whitelist accepted any function** (`?sort=SLEEP(5)`, `STRCMP(password,'m')`)
  and unbalanced quotes. Functions now come from a fixed list with strict arguments.
- **`FormRequest` called `exit`**, killing worker processes, and a non-AJAX
  authorization failure was sent as `200 OK`. Failures now throw
  `HttpResponseException`, which `Application::run()` sends. Password fields are
  no longer flashed to the session.
- `Router::redirect()` wrote to a stale Response in worker mode.
- `old()` never saw input flashed by `FormRequest` (`old_input` vs `_old_input`).
- Blade compiled directives inside email addresses (`info@authority.com` →
  fatal `ParseError`). Added `@@` and `@{{ }}` escapes. Output buffers are
  released when a template throws. Compiled views are keyed by compiler version.
- Worker mode kept the first request's locale for every later request.
- `Model::create()` / `save()` crashed with a custom `AuthInterface`; `save()`
  no longer loads the current user from the database to compare ids.
- Redis queue ignored retry backoff (retries now wait in a delayed set). Both
  queue drivers count a reclaim as an attempt (a job that kills its worker no
  longer loops forever), and long batches refresh their claim so they are not
  run twice. `on_failure` values now fit the jobs table's ENUM; `run_at` is
  stamped by PHP, avoiding DB/PHP timezone drift.
- `RedisCacheDriver::flush()` ran `FLUSHDB`, wiping queues sharing the database.
  Cache keys now live under `spartan:cache:`; the rate-limit counter is atomic
  and can no longer lose its TTL.
- `ExceptionHandler` sent headers/body prepared before the failure with the 500.
- `UploadedFile::hashName()` kept executable extensions (`shell.php`).
- JSON log entries with invalid UTF-8 were silently dropped.
- `select("COALESCE(a, 'b') as c")` was split on the inner comma.
- Route literal segments were regex (`/files/{name}.json` matched `/files/aXjson`).
- `public/index.php` read `APP_DEBUG` before `.env` was loaded.
- **Inline `@section('name', $value)` compiled to a `ParseError`** (unescaped
  quote in the generated code), crashing any template using it — this was the
  long-standing taskforge test failure.
- `first()`, `paginate()` and `pluck()` left LIMIT/OFFSET/SELECT behind on the
  builder; it is now reusable after them.
- Migrations no longer split on `;` inside strings, comments or
  `CREATE TRIGGER ... END` bodies. On SQLite each file runs in a transaction
  (a failure leaves nothing applied and nothing recorded); on MySQL, where DDL
  commits implicitly, the failing statement is reported. `_down.sql` lookup
  no longer breaks on names containing `.sql`.
- Redis queue: claiming a job is one atomic Lua call (a worker dying between
  `RPOP` and `HSET` lost the job) — and ~70% faster.
- An empty `UPLOAD_PATH=` (as shipped in `.env.example`) resolved to an empty path.

- **Worker mode leaked the authenticated user between requests.** The resolved
  identity stayed in the container, so the next request — including an anonymous
  one — could resolve the previous user.
- **SQL identifiers and operators were interpolated unchecked.** Column
  expressions and comparison operators are now validated against a whitelist,
  so a user-supplied `?sort=` parameter can no longer inject SQL.
- **Migrations produced `NULL` primary keys on SQLite.** The MySQL→SQLite
  translation missed column definitions aligned with multiple spaces, leaving a
  non-rowid `INT PRIMARY KEY` — which silently broke the job queue.
- **Query parameters bound as strings returned wrong rows.** Integers now bind
  as integers, fixing comparisons in expressions without column affinity
  (for example `HAVING` on an aggregate alias).
- **`X-Forwarded-For` was trusted unconditionally**, letting any client forge an
  IP and bypass rate limiting.
- **CSRF was only enforced on POST.** Native PUT, PATCH and DELETE are covered.
- **A rejected CSRF token produced a 500.** It now renders a 403.
- **Global middleware did not run on 404s**, so security headers and rate limits
  were absent on unmatched paths — exactly the traffic scanners generate.
- **`count()` silently dropped joins and `groupBy`**, producing wrong numbers or
  SQL errors; it now shares one builder with `paginate()`.
- **Rate-limit counters lost hits under concurrency**, letting parallel clients
  exceed the configured limit.
- **Routes with multiple closure parameters fataled** ("Unknown named
  parameter"); arguments are now always passed positionally.
- **A typo'd controller action raised a raw `ReflectionException`** instead of
  `BadMethodCallException`.
- Nested `Model::transaction()` calls no longer attempt a second `BEGIN`.
- Corrupt or truncated cache files degrade to a miss instead of a warning.
- Compiled views and the route cache are written atomically (temp file + rename).
- Compiled view cache keys include the full source path, preventing collisions
  between two view roots.
- Self-referencing middleware groups raise `LogicException` instead of looping
  forever.
- `Model::save()` respects an explicitly supplied `updated_at`, matching `create()`.

### Removed

- The `shop` and `css_showcase` examples (and `shop-stack-demo.html`): they
  duplicated what `blogger` and `taskforge` already cover. Their screenshots
  were removed with them.

### Changed

- Example demo databases are generated, not committed: each example builds its
  SQLite database from its migrations and seed on the first request. The
  `blogger` example now defaults to SQLite, so it runs with no configuration.

- **Middleware is a real onion.** The route runs inside the pipeline, so code
  after `$next()` runs after the route and receives its result. A middleware
  that returns without calling `$next()` now stops the route; a rejecting
  guard stops inner middlewares. Resolved middleware stacks are memoised —
  dispatch through middleware is ~9% faster.
- **Validator:** an unknown rule now throws instead of silently passing. Rules
  may be given as an array (needed for `regex:` patterns containing `|`).
  `unique:table,column,ignoreId[,idColumn]` ignores the record being updated.
- **Read/write splitting is used by the ORM.** With `DB_READ_WRITE_SPLIT=true`,
  `Model::table()` sends SELECTs to a replica; after any write in the request,
  and inside transactions, reads stay on the primary (read-your-writes).
  Replicas may now be SQLite files. Disabled: no overhead.
- `VIEW_CACHE_ENABLED=true` now means production mode: compiled views are reused
  without checking template timestamps (run `php spartan view:clear` after
  deploying templates). `false` recompiles changed templates as before.
- The skeleton's default upload directory is `storage/uploads` (outside the
  web root) instead of `public/uploads`.
- `QUEUE_STALE_AFTER` (default 600) sets when a claimed job counts as abandoned;
  `new JobQueue($pdo, $staleAfter)`. Delivery is at-least-once — keep jobs
  idempotent and set this above your longest job's runtime.
- Route authorization attributes resolve the user via `Gate::resolveUser()`
  (honours `auth.model`) instead of a hard-coded `App\Models\User`.

- `examples/` no longer vendor a copy of the framework source; each example
  requires `spartan/framework` through a Composer path repository.
- Router: dynamic-route patterns are compiled once and static routes are skipped
  during pattern matching; authorization attributes are reflected once per
  class/method. Router throughput improved roughly 20% and worst-case dynamic
  matching about 3×.
- `QueryBuilder` caches compiled column expressions per dialect (~65% faster
  SQL generation).
- The README performance section now documents what the benchmark measures and
  how to reproduce it, instead of comparing against other frameworks.

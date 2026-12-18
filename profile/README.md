<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/platform-shared/.github/raw/main/profile/banner-dark.png?v=2">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/platform-shared/.github/raw/main/profile/banner-light.png?v=2">
  <img alt="Platform.Shared — building blocks for .NET microservices" src="https://github.com/platform-shared/.github/raw/main/profile/banner-dark.png?v=2">
</picture>

The plumbing every service needs, written and proven once: a service brings its domain, these libraries bring the
rest. They know no product — capabilities only, never a domain feature.

### The domain and its contracts

| Package | What it gives a service |
|---|---|
| `Platform.Shared.Kernel` | Entities and aggregates, domain events, UUIDv7 keys, results and typed domain errors, the error codes the platform answers by itself, the one JSON policy (numbers as numbers, enums by name, on every channel), the contract of a list (pages, cursors, sorts) |
| `Platform.Shared.Contracts` | The envelope of an integration event: its id, its time, the trace it belongs to |
| `Platform.Shared.Validation` | The checks of a list request in the application layer: its page (a registry no deeper than 100 000 rows), its cursor, its search text — a bad one is a 400 under its field |

### Data and messages

| Package | What it gives a service |
|---|---|
| `Platform.Shared.Infrastructure` | EF Core on PostgreSQL: one save per command, the outbox, audit and soft-delete, every aggregate's optimistic concurrency, lists read by keyset or page, the database checked at start, scheduled jobs — each run a trace of its own |
| `Platform.Shared.Messaging` | MassTransit on RabbitMQ: retries, the inbox and the outbox (a service that only consumes gets the inbox alone, a process with no database consumes with neither), one trace across the broker, a log line for every consumed message |
| `Platform.Shared.Caching` | Redis as a best-effort cache: it speeds a read up and never fails one; an entry is read only in the shape it was written in, and a read never puts back a value a write replaced meanwhile |
| `Platform.Shared.Storage` | Any S3-compatible object storage, its buckets made at start |

### The edge

| Package | What it gives a service |
|---|---|
| `Platform.Shared.Web` | One error contract (ProblemDetails with an error code and the trace), typed answers and an API document described from the service's own comments in one form — every answer and each error's codes, who may call — read on a page the service serves itself, sending nothing outward, readiness a container's health check can ask, rate limits per account or per client network (an IPv6 address by its /64), request logs, a request as a trace of its steps and the process's metrics shipped over OpenTelemetry where a deployment names a receiver, the API document and stacks shown by a deployment's setting, settings from an environment file |
| `Platform.Shared.Security` | JWT bearer sign-in, every route closed unless it says it is open, the caller's id read in one place, scopes, the admin policy, an expired token refused after a small, explicit clock skew |
| `Platform.Shared.Bff` | A backend-for-frontend in a few calls: the sign-in by Authorization Code + PKCE, the session in Redis behind a random secret in an HttpOnly cookie, the access token refreshed in silence — one refresh per session at a time, its expiry never guessed — and attached to every proxied request, CSRF, the sign-out that ends the identity provider's sign-in too, a refused sign-in told to the app, every session of an account ended at once, an API document naming every operation it proxies as its app calls it; for an app with higher rights a new sign-in each time, a session's cap, an idle time only a person renews and a hub's connection ended with its session |

### Quality

| Package | What it gives a service |
|---|---|
| `Platform.Shared.Testing` | The test kit: containers at the stack's own versions, a quiet step log, an OpenID Connect stand-in, the checks of a list's index, a schema, the settings and who may call each route, a check that names every problem it finds, an error answer asserted whole (status, error code, trace), a check that holds the API document to one form, a test host's requests from a proxy's address |
| `Platform.Shared.Build` | The shared checks every project of a repository builds under: the analyzers, every warning an error, the banned APIs, the dependency rule of a service's layers, the audit of vulnerable packages, the secret scanner's rules, a package's public API described whole |

### Proven where it lives

Each tested here once, so a service tests only its own configuration:

- retries and the outbox on a real broker, and the trace across it; a failed message moved back from its error queue,
  handled once;
- the cache's failure, a lost concurrent change refused, the database's collation;
- the body limit on a real Kestrel;
- a BFF's sign-in, refresh and sign-out, and the end of an account's sessions, against an OpenID Connect stand-in;
- a line for each consumed message, and log levels decided in one place;
- the API document's form: every operation named and described, every answer typed, every error the platform's
  problem naming its codes — and a BFF's naming what its app calls.

Versioned together (one version for every package), published to GitHub Packages, each version's notes on the
repository's Releases page; every public type and member is described, and an IDE shows it from the package.

### Status

The repository is open: it builds and tests from a clone alone — everything it depends on comes from nuget.org.

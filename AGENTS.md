# AGENTS.md

`user-service` owns the `user_profiles` row for each user — first and last
name, phone and address — and the public display-name projection derived from
it. `auth-service` owns identity, credentials, username and email uniqueness,
the authoritative `users` table and token issuance. The profile references a
user id across that boundary with no foreign key. This file holds what is true
of this repository; the shared Go rules live in the
[duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/user.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/user.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

CI (`.github/workflows/check.yml`) runs `pr-checks`, `go-check` (test + lint),
gitleaks, sonar and notify on every PR.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

Generate the local coverage profile with
`go test -race -coverprofile=coverage.out ./...`.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` for HTTP
validation, mapping and delegation) → logic (`internal/logic/v1/` for business
rules) → core (`internal/core/` for the domain model, repository interface and
Postgres implementation).

HTTP is the only transport. There is no gRPC server, client or worker. JWTs
are verified by `github.com/duynhlab/pkg/authmw`. Observability, the pool and
the response envelope come from `pkg/obsx`, `pkg/dbx` and `pkg/httpx`.

The migration init container reuses the app image with `args: ["migrate"]`.

## Invariants

Rules an implementer can violate at the keyboard.

- **Owner scoping is structural: never add a private route that takes an id.**
  Private handlers resolve the profile from the JWT subject alone, and return 401
  when that context value is empty. This is what makes a cross-user read
  *unrepresentable* rather than merely forbidden — a `/:id` private route would
  hand that property away.
- **Identity fields come from the verified token, never the request body.** The
  update request carries only name and phone; there is no id field to trust.
- **Do not hand-roll JWT parsing.** Use `authmw`. Verifier construction failure
  is fatal on purpose, and the verifier refreshes JWKS in the background rather
  than blocking on an unreachable endpoint, which is why building it at startup
  is safe.
- **Never query auth's tables.** This service owns only `user_profiles`; the
  authoritative `users` table lives in another service across a cluster boundary
  with no foreign key. Resolve the display name locally and leave identity fields
  empty rather than reaching across.
- **The public view is a deliberate minimal projection** — id and name only. It
  omits email and everything else sensitive. Adding a field to it is a contract
  change, not a convenience.
- **Profiles are provisioned just-in-time, never by a create route.** The
  private read falls back to the verified token's claims when no row exists, and
  the update upserts — together that *is* the provisioning path (ADR-041). The
  old cluster-only create route is gone; do not reintroduce one, and never mint
  an identity here: ids belong to the Keycloak realm.
- **`user_id` is the OIDC token subject** — an opaque string, never an integer
  (ADR-042). Code that parses it is a bug.
- **Partial update means empty preserves and non-empty replaces**, expressed as
  `COALESCE(NULLIF(…))` in a single statement. Switching to an unconditional
  `SET` would blank a name on a phone-only update.
- **The profile upsert is update-then-insert and is not atomic.** Concurrent
  first-writes for the same user can collide on the unique index. Do not build on
  an idempotency guarantee that is not there — the contract records this gap.
- **Pooler-safe database settings live in `pkg/dbx`.** Simple protocol and
  disabled statement caches are required by the pooler. One DSN serves the app
  and migrations so both connect identically; pool sizing stays off the DSN
  because the driver migrations use rejects `pool_*` parameters.
- **`seed` is development-only** and refuses production. It is invoked explicitly
  — never from `migrate` or the serve path — and must not use golang-migrate:
  seeds are idempotent `ON CONFLICT` statements and must not share the
  `schema_migrations` version table.
- **Graceful-shutdown ordering is load-bearing:** flag not-ready → readiness drain
  delay → HTTP shutdown → pool close → OTel shutdown last, so pending spans,
  metrics and logs still flush.
- **Metric labels are bounded enums — no user ids, usernames, emails or other
  PII.** Persistence failures are deliberately not counted; they surface as
  database spans instead.
- **Probe suppression is one contract across logs and traces.** Successful
  `/health` and `/ready` requests are excluded from spans *and* access logs
  through the same skip list; a **failing** probe is still recorded. 4xx logs at
  warn, 5xx at error.
- **The logged `trace_id` must be the active span's, or absent.** A synthesised
  id looks joinable while joining to nothing, which is worse mid-incident than no
  field at all. The generated fallback belongs only on the response header, which
  is a separate client contract.
- **Handlers must not open their own span.** otelgin already opened the server
  span and owns its lifecycle; annotate it, never end it.
- **Raw binder and validator errors must never reach the client** — sanitise
  them, for security and for the message the caller actually needs.

## Repository map

- `cmd/main.go` — bootstrap, subcommand dispatch, routes, graceful shutdown
- `config/config.go` — env config, `Validate()`, `BuildDSN()`
- `internal/web/v1/` — handlers, the public projection, and validation sanitising
- `internal/logic/v1/` — business rules, span annotation, metrics
- `internal/core/` — pool wiring, domain model, repository interface and Postgres implementation
- `db/migrations/` — forward-only golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded
- `middleware/` — tracing and logging only

## Gotchas

- The issuer owns the JWKS location: `OIDC_ISSUER` (the Keycloak realm) derives
  `<issuer>/protocol/openid-connect/certs`; `OIDC_JWKS_URL` overrides it only
  where the browser-facing issuer is unreachable in-cluster. The retired
  `/auth/v1/public/auth/jwks` paths are gone — do not copy either into config or
  docs.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.

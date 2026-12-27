# http-client-go

A Go library for outgoing HTTP calls: retries with exponential backoff, lifecycle hooks,
structured logs and OpenTelemetry client spans, on top of `net/http`.

```go
import httpclient "github.com/edaniel30/http-client-go"

client, err := httpclient.New(httpclient.DefaultConfig(),
    httpclient.WithRetry(3, 100*time.Millisecond, 2*time.Second),
    httpclient.WithLogger(logger),
)
defer client.Close()

resp, err := client.Get(ctx, url, httpclient.WithTraceID(id))
user, err := httpclient.DecodeJSON[User](resp) // closes the body
```

## Stack

Go 1.26 (`go.mod`: `go 1.26.4`, `toolchain go1.26.12`; CI builds with 1.26.12, a patched release
govulncheck accepts). Runtime dependencies: OpenTelemetry
(trace SDK, OTLP/HTTP exporter). Tests: `testing`, `net/http/httptest`, testify, the OTel in-memory
exporter. No Docker, no external services.

## Commands

```bash
make setup                        # pre-commit install: pre-commit and commit-msg hooks
make test                         # go test -v ./...
make test-race                    # go test -race -v ./...
make pre-commit                   # every hook on every file: tidy, golangci-lint, govulncheck, tests
golangci-lint run                 # lint (.golangci.yml; CI pins v2.15.0)
govulncheck ./...                 # vulnerabilities (CI job Security)
go mod tidy && git diff --exit-code go.mod go.sum   # CI fails on an untidy module
go vet ./...
make test-coverage                # coverage report; fails on a failing test or under 90 %, like CI
```

`make test-coverage` and the CI *Coverage* job measure the same thing: the root package, with
`internal/telemetry` excluded (listed in `.coverignore`), against the same 90 % threshold.

## Layout

```
client.go         Client, New, Close, Do, Get/Post/Put/Patch/Delete/Head/Options, DecodeJSON[T], retry loop
config.go         Config, RetryConfig, TelemetryConfig, DefaultConfig, With* options, validate()
request_opts.go   RequestOption: WithSkipLog, WithTraceID, WithTags, WithObfuscatedHeaders, WithRequestHeaders
hooks.go          Hook interface: OnRequestStart, OnRequestEnd, OnError
logger.go         Logger interface (Info/Error/Warn/Debug/Close); the client never calls Close
errors.go         ConfigError, RequestError, ResponseDecodeError, ErrClientClosed
internal/telemetry/  OTLP tracer provider (Init/Shutdown) and the span Hook
docs/             user guides, one per feature
scripts/conventional-commit.sh   commit message check (hook and CI)
```

One public package, `httpclient`, at the root; everything users must not import lives in
`internal/`.

## Behavior to preserve

- `New(cfg, opts...)` applies options to `cfg`, then validates; an invalid config returns a
  `*ConfigError` naming the field. Telemetry failing to initialize is logged, not returned.
- `Do`: rejects a closed client with `ErrClientClosed`; sets default headers only where the request
  has none; `WithTraceID` sets `X-Trace-Id`; hooks run before and after; any failure comes back as
  `*RequestError` wrapping the cause (`errors.Is`/`errors.As` must keep working).
- Retries only on a transport error, 429 or 5xx; the body of a discarded response is closed; backoff
  is `MinBackoff·2^attempt`, capped at `MaxBackoff`, with 50–100 % jitter; a done context stops the
  wait and returns `ctx.Err()`.
- `Close` is idempotent and safe to call concurrently (`sync.RWMutex`); it flushes telemetry
  best-effort with a 5 s timeout.
- Spans are named `<METHOD> <host>`, never per URL, and `url.full` redacts credentials and query
  values: keep span names low-cardinality and URLs free of secrets.

## Conventions

- `ctx context.Context` is the first parameter of anything that does I/O; build requests with
  `http.NewRequestWithContext`.
- Configuration is functional options (`Option func(*Config)`, `RequestOption`); a new option gets a
  `With*` constructor, its default in `DefaultConfig`/`defaultRequestOpts`, and a check in
  `validate()` when it can be invalid.
- Errors are typed structs with `Error()` and, when they carry a cause, `Unwrap()`; their messages
  start with `httpclient`. Return errors, don't log and return; no `panic` in library code.
- The library depends on interfaces (`Logger`, `Hook`), never on a concrete logger.
- No `init()`, no package-level variables except sentinel errors, no goroutines the caller cannot
  stop.
- Exported identifiers have a doc comment; comments say why, not what.
- A `//nolint:<linter> // <reason>` always names the linter and the reason (`nolintlint`).
  An error dropped on purpose is `_ = f() //nolint:errcheck // <why>`.
- Code is gofmt-formatted and passes `.golangci.yml` (errcheck with blank checks, govet, staticcheck,
  gocritic, bodyclose, noctx, errorlint, exhaustive, depguard, among others).
- A user-visible change updates `README.md` and the matching guide in `docs/`.

## Testing

- `make test-coverage` and CI fail under **90 %** total coverage of the root package; keep new code
  covered. A package left out of the measure goes in `.coverignore` with the reason.
- Tests are black-box against `httptest.NewServer`; hand-written `mockLogger`/`mockHook` in
  `client_test.go`; telemetry asserts spans with `tracetest.NewInMemoryExporter`.
- `require` for what the test needs to continue, `assert` for the checks; table-driven with `t.Run`
  when cases share a shape.
- Run `make test-race` after touching `Client` state, hooks or the telemetry hook (it keeps a
  request→span map under a mutex).

## Commits and releases

- Branch from `develop`; PRs target `develop`. CI runs on every PR: *Conventional commits*, *Lint*,
  *Coverage* (tidy, vet, tests, threshold), *Security* (govulncheck).
- Every commit subject is a conventional commit, `<type>[(scope)][!]: <description>`, with type
  `feat|fix|perf|refactor|revert|build|docs|test|ci|chore|style`. `scripts/conventional-commit.sh`
  checks it locally (`commit-msg` hook, installed by `make setup`) and on every commit of the PR in
  CI. Fix a rejected one with `git rebase -i` (reword) and push again.
- Releases are automatic: a `release/*` or `hotfix/*` PR merged into `main` **with a merge commit,
  never squash**, triggers semantic-release (`.releaserc.json`). Breaking change → major, `feat` →
  minor, `fix`/`perf`/`refactor`/`revert`/`build` → patch, `docs`/`test`/`ci`/`chore`/`style` → no
  release. The `vX.Y.Z` tag is the Go module version.

## Deeper docs — read only when the task needs them

- `docs/retry.md` — before changing retry conditions or backoff
- `docs/hooks.md` — before changing the `Hook` interface or when hooks run
- `docs/logging.md` — before changing log messages, levels or fields
- `docs/request_options.md` — before adding or changing a `RequestOption`
- `docs/telemetry.md` — before touching `internal/telemetry` or span attributes

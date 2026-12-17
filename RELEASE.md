# Release History

*****************

## Release ONDEWO CSI Go Client 5.10.0

### Improvements

* Tracking API Version [5.10.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.10.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Go Client 5.9.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak authentication with offline-token start-up, the same behaviour as ondewo-csi-client-python 5.9.2: `RefreshToken` in `client.Config` (the Keycloak fields, `RefreshToken` last, validated before any network I/O) hands the client a Keycloak *offline* refresh token instead of a password. The client then starts with one `grant_type=refresh_token` exchange and never sends a password grant, not even as a fallback; a refused token is never answered with a password login. Keycloak's brute-force detection counts failed LOGINS, so N processes booting at once with one technical user are a burst the realm penalises, while N refresh grants of one offline token are not.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak configuration needs a password OR a refresh token, and the Keycloak URL, realm and client id are all-or-nothing; when both credentials are set the token wins. The password and the token are redacted from every rendering of the configuration and take part (hashed) in the shared-provider registry key, so two token-only configurations of different tenants never share a provider. The `token_expiration_in_s` window is armed on both start-up paths.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `auth.KeycloakTokenProvider` serves both the lazy `PerRPCCredentials` path and a background refresher, and `NewChannel` attaches the shared provider of the credential set.

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A failed token refresh never ends the background refresh: any failure of the token endpoint (a 502 from a proxy, a DNS failure, a restarting Keycloak, a dead offline session) is retried with one full-jitter backoff (5 s doubling up to 300 s, measured from the moment the failure is recorded) that the `PerRPCCredentials` path shares, and a success resets it. Concurrent callers during an outage share one in-flight refresh, so an outage costs one token request, not one per call.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A token that is still valid keeps being served when its refresh fails inside the 30 s expiry leeway; only an EXPIRED token raises `auth.KeycloakAuthenticationError`, whatever failed underneath: a transport error, a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` or a non-numeric `expires_in`, each with the original error as its cause. A malformed response changes no provider state, and a password login whose response carries no `refresh_token` keeps the previous one, as the python SDK does.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) One Keycloak contract across every ONDEWO client SDK, with the python SDK as the reference: the same constants, log lines and error texts. The token request is bounded by 10 s, quoted Keycloak error bodies are cut at 500 characters, a token response is reported by its field names only (never its values), and each failure logs one WARNING with the attempt number and the retry delay, the first success afterwards one INFO; no credential appears in either line.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Tests implement the cross-SDK test catalogue T01-T62 plus edge cases, on a fake token endpoint and clock, with 100 % coverage of the hand-written authentication code.
* Tracking API Version [5.9.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.9.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) ); the generated code is unchanged against 5.9.0.

*****************

## Release ONDEWO CSI Go Client 5.9.0

### Improvements

* Tracking API Version [5.9.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.9.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )
* Generated with ondewo-proto-compiler 5.17.0; new runtime floors: `google.golang.org/grpc` v1.85.0, `google.golang.org/protobuf` v1.36.12, genproto v0.0.0-20261116203732-fd2c7689a808, `go 1.26.0`.

*****************

## Release ONDEWO CSI Go Client 5.7.0

### Improvements

* Tracking API Version [5.7.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.7.0) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Go Client 5.6.2

### Improvements

* Tracking API Version [5.6.2](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.6.2) ( [Documentation](https://ondewo.github.io/ondewo-csi-api/) )

*****************

## Release ONDEWO CSI Go Client 5.6.0

### New Features

* Generated from [ONDEWO CSI API 5.6.0](https://github.com/ondewo/ondewo-csi-api/releases/tag/5.6.0)
  (was 5.5.0). New in the API, and therefore in `api/ondewo/csi/`:
  * `Conversations.SetCallMediaControl`: per-call operator media control pushed by ondewo-sip. The
    request `CallMediaControlLevel` carries the full effective level (`bot_muted`,
    `listening_paused`), a monotonic `generation` and a `reason`; the response
    `SetCallMediaControlResponse` reports `applied`, `changed`, `stale`, `bot_playback_in_flight`
    and `refusal_reason`.
  * `ControlStreamResponse.media_control`: set only on media-control messages of
    `GetControlStream`; a client must handle such a message as media control and must not apply
    its echoed `control_status`.
* Purely additive on the wire: no field, enum value or RPC was renumbered or removed, and the
  vendored NLU, S2T and T2S protos are unchanged, so code built against 5.5.x keeps compiling and
  stays wire-compatible.

### Improvements

* The stubs are generated by version 5.15.5 of the
  [ONDEWO Proto Compiler](https://github.com/ondewo/ondewo-proto-compiler) (was 5.15.2).
* `tests/api_surface_test.go` pins the new `SetCallMediaControl` RPC.

*****************

## Release ONDEWO CSI Go Client 5.5.1

### New Features

* `client.NewChannel(cfg client.Config, opts ...grpc.DialOption)` opens the gRPC connection for
  plaintext, TLS or mutual TLS, following the TLS contract of the python SDKs
  (`ondewo-client-utils` 4.1.1), so one set of certificates works with every ONDEWO client.
  `client.Config` carries `Host`, `Port`, `Insecure`, an optional `Logger` and the PEM **content**
  (never a file path) of the CA (`GrpcCert`, empty = system roots) and of an optional client
  identity (`GrpcClientCert` / `GrpcClientKey`).
* Refused with an error before gRPC sees them: half a client identity, a certificate and key that
  do not form a pair, a `GrpcCert` that holds no PEM certificate (typically a path), and
  `Insecure: true` combined with a client identity. No error message contains a PEM, a key or the
  whole `Config`; they name the field and `host:port`.
* A plaintext connection logs a warning naming `host:port` through `log/slog` (`Config.Logger`, or
  `slog.Default()`); the package never configures logging. Every `fmt` verb and `slog` rendering of
  a `Config` redacts the client key.
* Bare IPv6 literal hosts are bracketed (`::1` -> `[::1]:<port>`); bracketed hosts and hosts with a
  scheme are used as they are. PEMs with CRLF line endings work.
* Connection defaults of the python SDKs that grpc-go exposes: keepalive pings every 30 s with a
  20 s timeout, only while an RPC is active; 5 s maximum reconnect backoff; 2^31-1 byte maximum
  message size in both directions. Every `grpc.DialOption` passed in is applied after them and wins.
  Documented gaps: grpc-go has no `http2.max_pings_without_data` and only one keepalive timeout, and
  no per-method retry policy is configured (only gRPC's transparent retries apply).

### Improvements

* `tests/tls_test.go` runs real TLS and mutual-TLS handshakes against an in-process server with a
  PKI generated per run; the 100% coverage gate now spans `auth/` and `client/`.
* `tests/release_notes_test.go` pins the `RELEASE.md` slice the GitHub release body is built from:
  the Makefile's perl range, the spelling of every release heading, the `*****` separator closing
  every section, and non-empty notes for the current version.
* README: new section "TLS, mutual TLS and certificates" (modes, connection defaults, a test PKI with
  openssl, TLS security notes, troubleshooting).
* The ONDEWO proto compiler submodule is pinned to 5.15.2 (was 5.15.1).

*****************

## Release ONDEWO CSI Go Client 5.5.0

### New Features

* Initial release of the ONDEWO CSI (Conversational Speech Interface) gRPC client for Go. The module
  ships the stubs generated from the [ONDEWO CSI API](https://github.com/ondewo/ondewo-csi-api)
  by version 5.15.1 of the
  [ONDEWO Proto Compiler](https://github.com/ondewo/ondewo-proto-compiler): one `*.pb.go` of
  messages and one `*_grpc.pb.go` of service stubs per `.proto` — 40 files from 21 protos, below
  `api/ondewo/{csi,nlu,s2t,t2s}/` — compiled against the `google.golang.org/protobuf` and
  `google.golang.org/grpc` runtimes pinned by the compiler image. It exposes 19 services — its own `ondewo.csi.Conversations` plus the sixteen `ondewo.nlu.*`, `ondewo.s2t.Speech2Text` and `ondewo.t2s.Text2Speech` that `ondewo-csi-api` vendors.
* The generated stubs are **committed**. A Go module is resolved straight from its version control
  tree — `go get` clones the tag and compiles what is in it — so a module that generated its code at
  build time would publish nothing.
* A hand-written `auth` package carries the ONDEWO credential: `auth.WithBearerToken(token)` is a
  `grpc.DialOption` that sends the Keycloak access token as `authorization: Bearer <token>` on every
  call, and refuses to attach itself to a plaintext connection.
* `make build` reproduces the whole client from the two submodules — proto compiler image, stub
  generation and `go build` — and `make check_build` asserts that every `.proto` of the API
  produced a stub.

### Improvements

* A real test suite under `tests/`, run by `.github/workflows/ci.yml` on go 1.25 and go 1.27. It
  needs no network and no ONDEWO server: gRPC connections are made over an in-memory `bufconn`
  listener, so a generated client stub, a generated server stub and a real HTTP/2 connection are
  exercised in-process. Messages round-trip on the wire, the two generators' views of every service
  are cross-checked against each other, and all 361 generated unary stubs are called for real.
* `make test_coverage` gates the build on the coverage of the **hand-written** packages
  (`COVERAGE_THRESHOLD`, currently 100%) and fails if it ends up measuring no function at all, so a
  deleted package cannot turn the gate into a green no-op. `make test_coverage_generated` reports
  the generated stubs' figure without gating it.
* `make check_stubs` runs first in CI and fails unless `api/` holds both message and service stubs
  alongside `go.mod`/`go.sum` — no later step is allowed to pass by finding nothing to do.
* The module path carries the `/v5` major-version suffix its release number requires
  (`github.com/ondewo/ondewo-csi-client-go/v5`). Go resolves a module straight from its VCS path,
  and from major version 2 on that path has to carry the major
  ([module reference](https://go.dev/ref/mod#major-version-suffixes)): a `5.5.0` tag on a module
  declared without `/v5` is invisible to `go get`.
* The release targets tag each release twice on the same commit: with the ONDEWO release number
  (`5.5.0`) that the rest of the fleet uses, and with the `v`-prefixed spelling (`v5.5.0`) that is
  the only tag shape the Go module resolver accepts. `make publish_go_module` then warms
  `proxy.golang.org` so the new version is immediately installable with `go get`.

*****************

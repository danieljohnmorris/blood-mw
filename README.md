# blood-mw

[![CI](https://github.com/danieljohnmorris/blood-mw/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/blood-mw/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-blood--mw-dc1f3a)](https://danieljohnmorris.github.io/blood-mw/)
[![blood.so](https://img.shields.io/badge/blood.so-listed-dc1f3a)](https://blood.so/project/danieljohnmorris--blood-mw/?utm_source=github&utm_medium=badge)
[![Blood](https://img.shields.io/badge/blood-0.0.26-8B0000)](https://blood-lang.org)
[![Capabilities](https://img.shields.io/badge/caps-none%20(%5B%5D)-brightgreen)](./package.blood)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

**Zero-capability (`caps: []`), pure-Blood HTTP middleware & security primitives (`namespace mw`) for [Blood](https://github.com/anomalyco/blood) (`v0.0.26`).**

Zero host capabilities, zero C/CRT FFI, deterministic & testable:

- **GCRA Rate Limiter ([ratelimit.blood](./ratelimit.blood)):** Integer-interval Generic Cell Rate Algorithm with conservative ceiling intervals, burst capacity, monotonic clock clamping, `X-RateLimit-*` / `Retry-After` headers, and O(1) fail-closed saturation (never evicts active rate-limited keys under IP-rotation DoS).
- **Authenticated Encrypted Cookie Sessions ([session.blood](./session.blood)):** AES-256-GCM (`std.crypto.AesGcmKey`) cookie sessions with zero-downtime key rotation (`active` + unique `previous` key IDs), cookie-name AAD binding, `__Host-` / `__Secure-` prefix enforcement, opaque `SealedSessionToken` formatting, overflow-safe absolute + idle expiry, and redacted `Show`.
- **Stateless CSRF Protection ([csrf.blood](./csrf.blood)):** Dedicated `CsrfKey` HMAC-SHA256 tokens bound to authenticated session ID + timestamp with constant-time MAC verification (`std.crypto.ct_eq`), key rotation, safe-method exemption, `Sec-Fetch-Site`, and configurable `require_origin` + `Origin` allowlist checks.
- **Security Headers & CORS Policy ([security.blood](./security.blood)):** `SecurityHeaders.strict()` (HSTS, `nosniff`, `DENY`, `Referrer-Policy`, `Permissions-Policy`, plus optional CSP) and `CorsPolicy` (forbids `*` + `Allow-Credentials: true` at construction, validates preflight methods AND `Access-Control-Request-Headers`, emits `Vary` headers).
- **Bounded HTTP Response Cache ([cache.blood](./cache.blood)):** Complete-`GET` in-memory HTTP cache with selected RFC 9111 semantics: shared-cache `Authorization`/`Cookie` restrictions, quote-aware conservative `Cache-Control` parsing, multi-variant `Vary` matching (distinguishing absent vs empty headers), weak `ETag` `If-None-Match` (`304 Not Modified`), `initial_age_secs` + residence `Age` accounting, logical metadata+body byte limits, and amortized O(1) FIFO eviction.

- **Documentation (v0.2.0):** [danieljohnmorris.github.io/blood-mw/](https://danieljohnmorris.github.io/blood-mw/) · [Coming from Rust Tower](https://danieljohnmorris.github.io/blood-mw/from-tower.html)

## Security & Integration Notes

- **Nonce lifecycle (`SessionCipher.seal`):** Because `blood-mw` declares `caps: []`, callers supply a fresh 12-byte random `nonce` per `seal` call from host CSPRNG (`std.sys.Random`). Never reuse a `(key, nonce)` pair across requests, workers, or restarts, and always generate a fresh nonce (while preserving `issued_at`) when re-sealing rotated sessions.
- **Key separation:** `SessionKey` and `CsrfKey` are distinct types—generate independent 32-byte keys for session encryption and CSRF signing.
- **Stateless CSRF:** Signed CSRF tokens are replayable until `ttl_secs` expires; bind `session_id` to an authenticated server-side session identifier.

## Install

```sh
blood pkg add github:danieljohnmorris/blood-mw@v0.2.0
```

## Verification

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Contributing & Security

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for local verification and PR guidelines.
- See [SECURITY.md](./SECURITY.md) for vulnerability reporting.

## License

MIT — Copyright (c) 2026 Daniel John Morris

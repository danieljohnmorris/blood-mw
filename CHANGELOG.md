# Changelog

## v0.2.0 — 2026-12-29

### Added
- **Composable Tower-style `Middleware` trait & pipeline ([pipeline.blood](./pipeline.blood)):** Zero-capability (`caps: []`) `Middleware` trait, `MwRequest`/`MwResponse`/`MwAction`, `apply_middleware`, `SecurityHeadersMw`, and `GcraRateLimitMw` (automatic `429` short-circuit + `RateLimit-*` header injection).
- **Property-based verification (`pkg/verify`):** Added 100-trial GCRA burst-capacity property tests (9/9 tests).

## v0.1.1 — 2026-12-29

### Security
- Fixed GCRA clock latch, HTTP cache `Vary`/FIFO/validation bugs, and CORS method enforcement (`c3609af`).

## v0.1.0 — 2026-12-29
- Initial zero-capability (`caps: []`) HTTP middleware and security pack for Blood.

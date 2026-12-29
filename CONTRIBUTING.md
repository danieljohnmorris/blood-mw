# Contributing to `blood-mw`

Thank you for your interest in contributing to `blood-mw`!

## Requirements

- Blood toolchain `0.0.26` (`blood --version`)

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Guidelines

- Keep `blood-mw` pure Blood with `caps: []` (zero host capabilities, zero FFI).
- Use `std.crypto.ct_eq` for all MAC/token comparisons; never leak key bytes in `Show` implementations.
- Add regression tests for every security invariant, boundary condition, or bug fix.

# `blood-psp-webhooks` — Agent & Contributor Guide

Constant-time HMAC webhook signature and explicit `now_unix` replay verification (Stripe, Standard Webhooks, GitHub, Shopify, Adyen, `caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_psp_webhooks.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `crypto.blood` — Constant-time HMAC-SHA256 verification (`ct_eq`) and hex/base64 decoders
- `stripe.blood` — Stripe `Stripe-Signature` (`t=...,v1=...`) verifier with replay window
- `standard_webhooks.blood` — Standard Webhooks (`webhook-id`, `webhook-timestamp`, `webhook-signature`) verifier
- `providers.blood` — GitHub, Shopify, and Adyen webhook signature verifiers
- `webhooks_tests.blood / bench_tests.blood` — Provider vectors, replay-window, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` — clock timestamps are passed explicitly (`now_unix`), never read from ambient `.Clock`.
- All MAC comparisons must be constant-time (`std.crypto.ct_eq`); fail closed on expired or future-skewed timestamps.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```

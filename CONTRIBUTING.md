# Contributing to `blood-psp-webhooks`

`blood-psp-webhooks` is a pure, deterministic, zero-capability (`caps: []`) PSP webhook signature verification library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Clock`, `.Net`, `.Fs`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` clauses to production functions. All replay-window checks take an explicit `now_unix: u64`.
- **Fail-closed parsing & strict encodings:** Reject missing/duplicate `t=` timestamps, non-canonical or zero timestamps, malformed hex or Base64, empty secret lists, and empty/malformed individual secrets deterministically.
- **No short-circuit digest comparison:** Verify decoded 32-byte HMAC-SHA256 digests through `ct_eq` and check all candidate `(secret, signature)` pairs.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers pass `blood check` cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.

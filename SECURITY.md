# Security Policy (`blood-psp-webhooks`)

> **Pre-Alpha / Unaudited:** `blood-psp-webhooks` is experimental, built on pre-alpha `anomalyco/blood` (`v0.0.28`), and has not undergone an independent cryptographic or security audit.

## Constant-Time Caveat

`ct_eq` implements a best-effort XOR-accumulator byte comparison using `.black_box()` without inline assembly barriers. Because compiler codegen and CPU microarchitecture behavior are not formally verified constant-time in Blood `0.0.28`, treat timing resistance as best-effort.

## Security Scope

High-priority security issues include:
- Signature verification bypasses, key-rotation confusion, or encoding malleability (hex/Base64/canonical signing)
- Replay-window bypasses, integer overflow/underflow in timestamp validation, or duplicate `t=` smuggling
- Panics, traps, or memory safety issues on untrusted webhook headers or payloads
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" -> "Report a vulnerability") with a minimal reproducer or seeded test case.

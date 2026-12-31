<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-psp-webhooks — Constant-time HMAC & explicit-clock replay checks (Stripe, Standard, GitHub, Adyen)" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Constant-time HMAC &amp; explicit-clock replay checks (Stripe, Standard, GitHub, Adyen).</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-99.03%25-238636?style=flat-square" alt="Mutation kill rate 99.03%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · explicit `now_unix: u64` |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 13/13 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (210 cases, 16 corpus, **1,137 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **99.03%** (102/103 viable killed, **0 unviable**, 0 timeouts; 1 mathematically equivalent `>=` vs `>`) |
| **Native `-O3` Speed** | `bench_verify_standard_webhook`: **250.3 ns/iter** (~4.00M/s) · `bench_verify_stripe_webhook`: **256.7 ns/iter** (~3.90M/s) |

## Features (`v0.1.0`)

- **Crypto & Replay Primitives (`crypto.blood`):**
  - `ct_eq(a, b)`: Best-effort constant-time byte comparison via `.black_box()` XOR accumulator (honestly documented as best-effort without inline assembly barriers; all webhook verifiers compare decoded fixed 32-byte digests).
  - Strict lowercase/uppercase ASCII hex (`hex_decode`, `hex_decode_32`, `hex_encode`) and strict RFC 4648 standard Base64 (`base64_encode`, `base64_decode`, `base64_decode_32`).
  - One-shot and zero-allocation streaming HMAC-SHA256 wrappers over `std.crypto` (`hmac_sha256`, `hmac_sha256_dot2`, `hmac_sha256_dot3`).
  - Strict canonical Unix timestamp parser (`parse_unix_timestamp`) and replay-window validator (`validate_timestamp_window(ts, now_unix, max_age_secs, max_future_skew_secs)`) rejecting `ts == 0`, expired deliveries (`now - ts > max_age`), and excessive future skew (`ts - now > max_future`).
- **Stripe (`stripe.blood`):**
  - `verify_stripe_webhook(header, payload, secrets, now_unix, tolerance_secs)` and `parse_stripe_signature_header(header)`.
  - Parses `t=<u64>,v1=<64-hex>` pairs, supporting multiple `v1=` signatures and multiple active signing secrets for zero-downtime key rotation, ignoring legacy `v0=` keys while rejecting missing/duplicate `t=`, malformed hex, empty secrets, and out-of-window timestamps.
- **Standard Webhooks / Svix (`standard_webhooks.blood`):**
  - `verify_standard_webhook(msg_id, timestamp_header, sig_header, payload, secrets, now_unix, tolerance_secs)`.
  - Strips optional `whsec_` prefix and strictly Base64-decodes active secrets, parses space-delimited `v1,<base64_sig>` entries (ignoring unknown versions while requiring at least one matching `v1`), and verifies `HMAC-SHA256(decoded_secret, "${msg_id}.${timestamp}.${payload}")`.
- **GitHub, Shopify & Adyen (`providers.blood`):**
  - `verify_sha256_hex_webhook(header, prefix, payload, secrets)` — GitHub `X-Hub-Signature-256` (`prefix = "sha256="`) or bare hex (`prefix = ""`) with multi-secret rotation.
  - `verify_sha256_b64_webhook(header, payload, secrets)` — Shopify `X-Shopify-Hmac-Sha256` / generic Base64 HMAC-SHA256 with multi-secret rotation.
  - `compute_adyen_signing_string(...)` & `verify_adyen_webhook(...)` — exact 8-field `:`-joined `NotificationRequestItem` canonical signing string (matching Adyen's official Node SDK `hmacValidator.ts`, without legacy HPP escaping) with hex-decoded HMAC key and Base64 signature verification.

## Install

```sh
blood pkg add github:blood-finance/blood-psp-webhooks@v0.1.0 --name blood_psp_webhooks
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_psp_webhooks"
        source: .Git {
            url: "https://github.com/blood-finance/blood-psp-webhooks"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_psp_webhooks
```

## Quick Example

```blood
namespace demo

pub fn handle_stripe(
    sig_header: str,
    raw_body: str,
    active_secrets: [str],
    now_unix: u64,
) fails { blood_psp_webhooks.Error } {
    blood_psp_webhooks.verify_stripe_webhook(
        sig_header,
        raw_body,
        active_secrets,
        now_unix,
        300,
    )?
}
```

> Star `blood-psp-webhooks` to keep explicit-clock Stripe, Svix/Standard Webhooks, Adyen, Shopify, and GitHub verifiers handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_psp_webhooks.bench_verify_stripe_webhook` | **256.7 ns/iter** | 279.8 ns/iter | 1.7 MiB | Full `Stripe-Signature` parse + replay check + streaming HMAC-SHA256 + `ct_eq` (~3.90M/s) |
| `blood_psp_webhooks.bench_verify_standard_webhook` | **250.3 ns/iter** | 252.3 ns/iter | 1.8 MiB | Full Standard Webhooks / Svix `whsec_` decode + `v1,<b64>` parse + streaming HMAC-SHA256 + `ct_eq` (~4.00M/s) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).

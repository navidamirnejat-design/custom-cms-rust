# Custom CMS — Rust

Rust CMS services with Axum, Askama, and sqlx — when latency and safety are the hard part.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** CMS اختصاصی راست: Axum، Askama و sqlx برای مسیر محتوای حساس به کارایی و امنیت.

## Why this exists

Rust is a good CMS language when the **public content path, media pipeline, or multi-tenant API** is the hard part — not when the hard part is 40 admin CRUD screens. You get memory safety, predictable latency, and a single static binary; you pay with compile times, a thin CMS/admin ecosystem, and framework churn. There is no Filament, Django admin, or Orchard Core for Rust: every list, filter, editor, media library, revision, and permission screen is yours.

## When to use it

- A high-traffic public content API or renderer where p95 latency and memory headroom are measured requirements.
- A media/image/video pipeline, search service, or multi-tenant content backend that feeds web and mobile clients.
- On-premises or regulated deployments that want one static binary, no runtime, and a small container image.
- A security-sensitive content service where a small team can audit every dependency and keep the surface closed.
- Extending an existing Rust product with a small editorial backend, or running on constrained hardware (2 vCPU, 512 MB) without a JVM/Node/PHP runtime.

## What it covers

- Non-negotiables
- Stack and version baseline
- Architecture and folder structure
- Content modeling
- Auth and authorization
- Security checklist
- Performance
- Persian/RTL and i18n
- Deployment and operations
- Admin panel/editor UX
- Build vs buy
- Marketplace/productization notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Threat model, data classification, tenant boundary, and admin hostname documented.
- [ ] `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo audit`, `cargo deny check`, and `cargo build --locked` pass in CI.
- [ ] Argon2id hashing, 2FA for admins, login/reset/OTP rate limits, no user enumeration.
- [ ] Sessions server-side, rotated, revocable; `__Host-`/Secure/HttpOnly/SameSite verified; CSRF + Origin check on every unsafe method.
- [ ] Policies + tenant-scoped queries on every resource; two-tenant tests return 404, not 403; DTOs reject unknown fields; no mass assignment.
- [ ] Rich text sanitized with `ammonia`; `<script>`/`onerror` tests fail safely; CSP/HSTS/nosniff configured.
- [ ] Uploads sniffed, decoded/re-encoded, pixel-capped, private, non-executable, served with safe headers.
- [ ] SQLx offline cache committed; migrations forward-only, advisory-locked, restore drill passed.
- [ ] Top queries `EXPLAIN`-reviewed; keyset pagination; no blocking in async; p95 budgets met.
- [ ] RTL admin, Vazirmatn self-hosted, Shamsi display, Toman/Rial labels, Persian validation.
- [ ] Graceful shutdown drains requests and tasks; `/healthz` + `/readyz` live.
- [ ] Distroless non-root image, SBOM/checksums, secrets from env, no debug logging; backup + restore tested with documented RPO/RTO.
- [ ] Admin UX: revisions, preview, schedule, media alt text, publish checklist.
- [ ] Docs: install, env, admin guide, editor guide, upgrade, backup, incident contacts.
- [ ] If sold: binaries/Docker, license with offline grace, demo reset, support SLA, no secrets in the package.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/custom-cms-rust.git ~/.agents/skills/custom-cms-rust

# Claude Code
git clone https://github.com/navidamirnejat-design/custom-cms-rust.git ~/.claude/skills/custom-cms-rust
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/custom-cms-rust pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سرویس محتوایی با Rust و Axum بساز
- احراز هویت و CSRF را در این پروژه Axum بررسی کن
- این API راست را برای استقرار آماده کن

Or name it explicitly: *"Use the `custom-cms-rust` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-go`](https://github.com/navidamirnejat-design/custom-cms-go) — Custom CMS — Go
- [`custom-cms-dotnet`](https://github.com/navidamirnejat-design/custom-cms-dotnet) — Custom CMS — .NET / C#

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)

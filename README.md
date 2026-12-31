# Keyturn

One sign-in for a whole estate of products: the sign-in, recovery, consent and account-security screens, the session gate
every request passes through, and the glue that makes one account mean the same thing everywhere.

**Live:** https://silikauth.siliktech.com · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## Built on Ory
The identity engines are the open-source [Ory](https://www.ory.sh) projects, not my work: **Ory Kratos** (identities,
sessions, self-service flows), **Ory Hydra** (OAuth 2.0 and OpenID Connect provider), **Ory Oathkeeper** (identity and
access proxy) and **Ory Keto** (permissions, deployed in the platform stack). Keyturn is two Go services around them: a
server-rendered UI that drives the Kratos and Hydra flows, and a service that implements the platform's rules
(account policy, the session gate Oathkeeper calls, app isolation, developer APIs). Ory is a trademark of its owners; this
project is not affiliated with them.

## What it does
- Sign-in through a single upstream identity provider over OpenID Connect; password sign-in is disabled on this instance.
- Recovery, verification, consent, account settings, TOTP multi-factor with backup codes, active-session list and
  revocation.
- Consent places the email on both the ID token and the userinfo claims so relying parties can identify the account.
- One session cookie on the parent domain, so every product behind the proxy sees the same signed-in user and receives
  the identity as a header.
- A second, separate "auth as a service" instance design for other companies' end users, with per-application identity
  pools, providers, allowed email domains, webhooks and a developer API.

## The one rule
Products never implement sign-up or sign-in. They redirect here, and the proxy hands them an identity they must trust
only because nothing else can reach them.

## Stack
Go · server-rendered HTML templates · PostgreSQL · Ory Kratos, Hydra, Oathkeeper (Keto in the stack) · OpenID Connect

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)

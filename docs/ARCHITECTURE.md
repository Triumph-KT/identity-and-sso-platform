# Architecture

```mermaid
flowchart LR
  B[Browser] --> EDGE[CDN, cache, tunnel]
  EDGE --> OK[Ory Oathkeeper: access rules]
  OK -->|cookie_session check, original method| GATE[Policy service: session gate]
  GATE -->|whoami, cached 10 s| KR[Ory Kratos]
  OK -->|identity as header| PROD[Product pods]
  B -->|sign-in, recovery, consent, settings| UI[Auth UI: Go templates]
  UI --> KR
  UI --> HY[Ory Hydra]
  UI -->|app login check| GATE
  PROD -->|OIDC| HY
  KR -->|OIDC upstream| IDP[Upstream identity provider]
  GATE --> DB[(PostgreSQL: clients, app users, webhooks)]
  KT[Ory Keto] -.- GATE
```

Keto runs in the stack as the permissions engine; the two services described here do not call it.

| Part | Design |
|---|---|
| Edge chain | CDN, tunnel, router, cache, Oathkeeper, then the product. Oathkeeper holds 57 access rules (committed, 2026-12-31) and requires exactly one to match a request |
| Session gate | Oathkeeper's session authenticator calls the policy service rather than Kratos, so one policy applies to every rule at once. It forwards the original HTTP method, so the gate answers every method |
| Gate cache | Successful checks cached for 10 s (configurable, clamped to 60), keyed on the session cookie only, one retry on transport failure |
| Cookie | One session cookie scoped to the parent domain; Hydra runs in production mode so its cookies carry the Secure attribute |
| UI | Go templates, 10 pages, drives Kratos self-service flows and Hydra login and consent; TOTP QR codes, backup codes, second-factor upgrade, session list and revoke |
| Identity header | The proxy injects the Kratos identity id; products key their data on it, so it never changes for a person |
| Account migration | A mailed six-digit code moves an existing account to the platform's mail identity without creating a second identity, and writes the OIDC credential so the next sign-in matches |
| Two instances | Internal (one identity pool, one upstream method) and auth-as-a-service (one pool per customer application, several providers), same images, separate databases and secrets, selected by `INSTANCE_MODE` |
| App isolation | An identity is bound to the application that first signed it in; the login path checks the binding before accepting any subject, including Hydra's remembered-subject branch; pairwise subject ids |
| Developer API | OAuth clients, embed details, app-scoped users, webhooks for user and session events |
| Release | Push to main builds an image, the node pulls it, health check, automatic rollback |

## Trust model
Oathkeeper is the only gate: the proxy decides who a request is, and everything behind it trusts the injected header.
Anonymous routes use a mutator that cannot forward a client-supplied identity. The app-isolation check fails closed; the
estate-wide session gate fails open on infrastructure error, a deliberate choice recorded in Decisions.

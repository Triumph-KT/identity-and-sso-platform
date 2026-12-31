# Problems faced and how they were solved

### 1. Nothing could be written, anywhere (2026-08-19)
Reads worked on every product and no write did. The 401s pointed at the session, the one place that was fine. Oathkeeper
forwards the original request's method to the session gate, and the gate route was registered for GET only, so every POST,
PUT, PATCH and DELETE got a 405, which Oathkeeper cannot tell from invalid credentials. Fix: the gate answers every method.

### 2. Random sign-outs, about 2% of requests (2026-08-21)
Every request asked Kratos, which answered in about 600 ms median with a tail past 2 s, against a 3 s client timeout. A
timeout turned into a 503 and then a 401. Fix: cache successful checks for 10 s keyed on the session cookie, retry once
on transport failure, stop logging caller cancellation as our error. Measured after: 93 to 95% of checks no longer reach
Kratos, zero spurious 401s over 200 sequential and 300 concurrent requests plus full product walks, p99 under concurrency
6.3 s to 2.0 s. A follow-up made an expired cookie no worse than no cookie (2026-08-30).

### 3. A host went down from overlapping rules (2026-08-16)
Oathkeeper does not use the first match: two rules matching one request return a 500 for both. A catch-all appended for a
nicer 404 matched every path and took a whole product down, public pages included. Rule: never add a catch-all; a rule
linter checks the globs before shipping.

### 4. Root path 404 and anonymous 500s after the rebuild
An all-match glob did not match the empty path, so every product 404'd at its root; and a header mutator that read the
identity returned a 500 on anonymous requests until it was guarded. Also, the API needed its own host name because two
rules on one host always collide.

### 5. Cross-site login failed on one product only
Hydra ran in development mode, which drops the Secure attribute from its cookies; browsers silently discard a
`SameSite=None` cookie that is not Secure, so the CSRF cookie never arrived on the one product on a different parent
domain. Everything else was same-site and survived, which made it look like that product's bug. Fix: production mode and
the forwarded-protocol header injected at the proxy.

### 6. Everyone signed in twice
A first sign-in created the identity but issued no session, so every new user had to sign in again (2026-08-28). Fix: a
session hook after OIDC registration, which Kratos hot-reloads.

### 7. The session cookie never reached products
The cookie was named differently from what the proxy expected and scoped to the auth host. Fix: parent-domain scope and a
matching name in one place.

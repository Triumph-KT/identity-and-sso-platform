# Metrics

## Size (counted 2026-12-31)
| Measure | Value |
|---|---|
| Commits | 27 in the policy service (2026-07-03 to 2026-12-22); 53 in the UI (2026-07-02 to 2026-12-22) |
| Application code | about 3,600 lines Go (policy service), about 3,400 lines Go (UI) |
| UI pages | 13 templates |
| Database migrations | 4 (auth schema, app users, mail-identity claims, app isolation) |
| Oathkeeper access rules | 57 (committed, 2026-12-31) |
| Test functions | 13 (policy service), 9 (UI) |

## Tests (run 2026-12-31, no database)
| Package | Statement coverage |
|---|---|
| Policy service, handlers | 15.0% |
| UI, handlers | 11.0% |
| UI, session view | 9.3% |

All packages with tests passed. Coverage is low; most of the behaviour was verified by walks against the live estate
(sign-in, session, write paths), not by unit tests, and those walks were not re-run for this write-up.

## Reliability fixes with figures (2026-08-21)
| Measure | Before | After |
|---|---|---|
| Kratos session check | about 600 ms median, tail over 2 s | 93 to 95% of checks never reach Kratos |
| Spurious 401s | about 2% of requests (1 in 40 to 1 in 50) | 0 in 200 sequential and 300 concurrent requests |
| p99 under concurrency 6 | 6.3 s | 2.0 s |

## Live site (one request from one client, 2026-12-31)
| Check | Result |
|---|---|
| Auth host root | 303 redirect, first byte 0.34 s |

## Not claimed
No account, sign-in volume or customer counts are stated: none are documented. The auth-as-a-service instance is built
and documented; its live status was not checked for this write-up.

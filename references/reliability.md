# Reliability and observability

11 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| REL-01 | Structured logs | 2+ | Logs are JSON with time, level and request ID, and contain no passwords, tokens or personal data | Trigger an error and read its log line | P1 |
| REL-02 | OpenTelemetry tracing | 2+ | One request can be followed across the API, database, queue and outside calls | Open one trace from start to finish | P2 |
| REL-03 | P95 latency | 2+ | P95 is measured per endpoint, has a target and raises an alert when it is exceeded | Check the dashboard and the alert rule | P2 |
| REL-04 | API timeouts | 2+ | Every outside call and database query has an explicit timeout. Retries are limited and used only for safe operations | Search HTTP clients and database config for timeouts | P1 |
| REL-05 | Integration tests | 2+ | Tests cover sign-in, the main user journey and payments against a real test database, and run before deployment | Run the test suite | P1 |
| REL-06 | Automatic backups | 1+ | Backups run on a schedule, are kept off the main server and have a set retention period | Check the schedule and the date of the latest backup | P0 |
| REL-07 | Auto-rollback | 1+ | A failed health check after deployment restores the previous version automatically | Read the deployment config; test on staging | P1 |
| REL-08 | Backup restore test | 1+ | A recent backup has been restored to a separate environment and its data checked. The time taken is recorded | Ask for the date and result of the last restore, or run one in isolation | P0 |
| REL-09 | Error tracking, uptime alerts and health checks | 1+ | Frontend and backend errors are captured, uptime is watched from outside, health endpoints show readiness and alerts reach a named person | Trigger a test error and a test alert on staging | P1 |
| REL-10 | Payment reconciliation | 1+, if it takes payments | A scheduled job compares orders, payments and refunds with the gateway. Late, missing and out-of-order webhooks are corrected, and mismatches raise an alert | In test mode, drop, delay and reorder webhooks, then run the job | P0 |
| REL-11 | Domain and SSL safety | 1+ | Domains and certificates renew automatically with expiry alerts. The registrar account uses MFA. No DNS record points to an unused service someone else could claim | Check expiry dates, renewal settings and every DNS record | P1 |

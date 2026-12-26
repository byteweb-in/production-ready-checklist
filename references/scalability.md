# Scalability and high availability

13 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| SCALE-01 | Horizontal scaling | 3 | Two or more instances can run together without conflicts, including scheduled jobs | Run two instances and test the main flows | P2 |
| SCALE-02 | Load balancer | 3 | Traffic is spread across healthy instances and stops going to a failed one | Stop one instance and watch the requests | P2 |
| SCALE-03 | Stateless servers | 2+ | Sessions, uploads and shared state live outside the app process and its local disk | Search for in-memory sessions and local file writes | P1 |
| SCALE-04 | Queue for heavy work | 2+ | Email, exports, media processing, bulk sends and AI calls run in the background with retries and a place for failed jobs | Look for slow work inside request handlers | P1 |
| SCALE-05 | Circuit breakers | 3 | Repeated failures of an outside service stop further calls for a while and trigger a fallback | Simulate the service being down | P2 |
| SCALE-06 | Idempotency keys for payments | 1+, if it takes payments | Repeating the same payment request or webhook creates one charge and one order, backed by a unique constraint | Send the same request twice in test mode | P0 |
| SCALE-07 | Indexes and safe migrations | 1+, if it has a database | Common filters, joins and sorts use indexes. Migrations are versioned, avoid long locks, work with the previous app version and have a recovery plan | Run EXPLAIN on the slowest queries; run migrations on a production-sized copy | P1 |
| SCALE-08 | Cost limits | 1+, if it uses paid usage | AI, SMS, WhatsApp, email and cloud usage have per-user limits, a total cap and spending alerts | Read the limits in code and the provider budget settings | P1 |
| SCALE-09 | Database connection pooling | 2+ | Connections are pooled, and all instances and workers together stay below the database limit | Multiply pool size by maximum instances and compare with the limit | P1 |
| SCALE-10 | Load testing | 3 | The main flows are tested at expected peak and beyond, and the breaking point is recorded | Run k6 or a similar tool on staging and record P95, errors and the first bottleneck | P1 |
| SCALE-11 | Autoscaling limits and graceful shutdown | 3 | Scaling has minimum and maximum limits. Instances finish active requests and jobs before stopping | Deploy under light load on staging and count failed requests | P1 |
| SCALE-12 | Per-tenant quotas | 3, if multi-tenant | Requests, storage and background jobs have tenant limits, so one tenant cannot starve the others | On staging, load one tenant and measure another | P1 |
| SCALE-13 | Failover and recovery targets | 3 | Single points of failure are known. Downtime (RTO) and data loss (RPO) limits are agreed, and failover has been tested | Review the architecture and the latest recovery drill | P1 |

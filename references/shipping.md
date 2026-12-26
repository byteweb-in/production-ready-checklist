# Code quality, delivery and compliance

7 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| SHIP-01 | AI-generated code review | 1+ | No invented packages or APIs, mock data, fake success responses, swallowed errors, disabled auth, test accounts or unfinished TODOs remain | Check that each dependency is real and maintained; search for mock, TODO, FIXME, placeholder and empty catch blocks | P0 |
| SHIP-02 | CI/CD and staging | 2+ | Every production change passes lint, type checks, tests and build, then staging. Production deployments are repeatable | Read the pipeline and its latest production run | P1 |
| SHIP-03 | Privacy | 1+, if it collects personal data | Only needed data is collected, with a notice and consent where required. Users can request access and deletion, retention is defined, and laws such as India's DPDP Act have been reviewed by a qualified person | Trace personal data from form to storage to third parties; test deletion | P1 |
| SHIP-04 | SEO basics | 1+, if it has public pages | Public pages have unique titles and descriptions, canonical URLs, a sitemap, correct robots rules, structured data and redirects for changed URLs. Staging is not indexed | Crawl the site and inspect robots.txt, sitemap and page source | P2 |
| SHIP-05 | README and incident runbook | 2+ | A new developer can run the project from the README. The runbook covers rollback, restore, key replacement and contacts | Follow the README from a clean checkout | P2 |
| SHIP-06 | Email deliverability | 1+, if it sends email | SPF, DKIM and DMARC pass for the sending domain. Bounces are handled, and marketing email has an unsubscribe link | Send test emails to major providers and read the authentication results in the headers | P1 |
| SHIP-07 | Money, time zones and language | 1+, if it handles money, dates or several languages | Money is stored as integer minor units or exact decimals, never floats. Tax such as GST and rounding follow rules confirmed by an accountant. Times are stored in UTC and shown in the user's zone. Unicode text displays correctly | Test rounding, tax totals, dates near midnight IST and Indian-language text | P1 |

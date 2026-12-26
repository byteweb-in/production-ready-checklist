# Performance and frontend

8 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| PERF-01 | Search debouncing | 1+, if it has search | Search waits about 300 ms after typing stops, and older responses cannot overwrite newer ones | Type quickly and count the requests | P2 |
| PERF-02 | Lazy-loaded images | 1+ | Images below the fold load lazily; the main image at the top does not | Inspect image tags and network order | P2 |
| PERF-03 | WebP images | 1+ | Photos and large graphics are served as WebP at a suitable size | Check image response types and sizes | P2 |
| PERF-04 | Brotli compression | 1+ | HTML, CSS, JS, JSON and SVG are sent with Brotli, with gzip as fallback | Check the content-encoding response header | P1 |
| PERF-05 | Pagination | 1+, if it has lists | Every list endpoint has a default and a maximum page size, enforced on the server | Request a list with no limit and with a huge limit | P1 |
| PERF-06 | No N+1 queries | 1+, if it has a database | The query count stays flat as the number of rows grows | Turn on query logging and load a list page; look for queries inside loops | P1 |
| PERF-07 | Caching and CDN | 1+ | Static files are fingerprinted, cached for a long time and served from a CDN. Private or per-user responses are never stored in a shared cache | Check cache-control and CDN headers signed in and signed out | P1 |
| PERF-08 | Page speed targets | 1+ | At the 75th percentile, LCP is 2.5 s or lower and INP is 200 ms or lower. Each key page has a JavaScript size budget | Use real-user data where available, otherwise Lighthouse on a mobile profile for LCP and bundle size; mark INP Not verified without real-user data | P1 |

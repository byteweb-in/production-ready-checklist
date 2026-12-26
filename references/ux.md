# User experience and interface

8 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| UX-01 | Skeleton loaders | 1+, if it loads data | Data-driven views show a skeleton shaped like the final content, not a blank screen | Throttle the network and reload | P2 |
| UX-02 | Optimistic UI | 2+ | Low-risk actions such as likes update instantly and roll back if the request fails. Never use this for payments or deletions | Force the request to fail and check the rollback | P2 |
| UX-03 | Smooth page transitions | 1+ | Navigation has no white flash or jump, and respects the reduced-motion setting | Move between the main routes | P2 |
| UX-04 | No layout shift | 1+ | Space is reserved for images, embeds, fonts and late content; CLS is 0.1 or lower | Run Lighthouse on the key pages | P1 |
| UX-05 | Responsive layout | 1+ | No horizontal scroll, overlap or unusable control | Test at 360, 768, 1024 and 1440 px wide | P1 |
| UX-06 | Empty states | 1+, if it loads data | Every list, table, search and dashboard explains why it is empty and offers a next step | Open each view with a new account or no data | P2 |
| UX-07 | Error states | 1+ | Forms show clear errors beside the field and keep what the user typed. Custom 404 and 500 pages exist. Failed loads offer a retry | Submit bad data, open a missing URL, block the API | P1 |
| UX-08 | Accessibility | 1+ | Key flows work by keyboard with visible focus. Inputs have labels, images have alt text and normal text has at least 4.5:1 contrast | Run an axe or Lighthouse scan, then complete one flow using only the keyboard | P1 |

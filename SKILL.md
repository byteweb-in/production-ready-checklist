---
name: production-ready-checklist
description: Use when building, reviewing, auditing or launching any website, web app, API or SaaS project, to check performance, UX, security, vulnerabilities, scalability and reliability before production.
license: MIT
metadata:
  author: ByteWeb IT Solutions Private Limited
  website: https://byteweb.in
---

# Production-Ready Checklist

Created by [ByteWeb IT Solutions](https://byteweb.in).

Take a project from "works in development" to "safe to run in production". The checklist has 83 checks in seven areas. Judge each one from evidence in the code or a running build, never from assumption.

## 1. Check files

The checks live in one file per area. Read a file just before working on that area, not all of them at the start.

| Area | Checks | File |
|---|---|---|
| SEC | 30 | [references/security.md](references/security.md) |
| VULN | 6 | [references/vulnerabilities.md](references/vulnerabilities.md) |
| REL | 11 | [references/reliability.md](references/reliability.md) |
| SCALE | 13 | [references/scalability.md](references/scalability.md) |
| SHIP | 7 | [references/shipping.md](references/shipping.md) |
| PERF | 8 | [references/performance.md](references/performance.md) |
| UX | 8 | [references/ux.md](references/ux.md) |

## 2. Pick the mode

The user may give arguments with the command, such as `audit SEC` or `fix SEC-04 PERF-06`. The first word sets the mode. The rest limits the scope to areas or check IDs. For a limited scope, report only those checks and give no overall verdict.

| Mode | When | What to do |
|---|---|---|
| Build | Writing a new feature or project | Read the files for the areas the work touches and apply those checks as you write the code. At the end, list which IDs you covered and which remain. |
| Audit | "Check this project", "is this ready?", before launch | Work through the areas in the order above, then give the report in section 5. Do not change code until the user approves the fixes. |
| Fix | User approves findings | Fix in priority order, verify each fix, then update the report. |

If neither the arguments nor the request makes the mode clear, use Build when code is being written and Audit otherwise.

## 3. Profile the project

Read the package manifests, config, routes, database schema and deployment files. Identify the stack, then choose a tier:

- **Tier 1, content site:** marketing site, blog or landing page with no login.
- **Tier 2, application:** has user login, or an application with its own database or API.
- **Tier 3, high-traffic or multi-server SaaS.**

**A website beside an app:** treat the marketing site, app frontend, admin panel, API and CMS as one attack surface. If they share a domain, server, database, login or keys, use the highest tier among them for SEC and VULN checks. Map every path from a public page to the backend (forms, APIs, uploads, CMS, scripts, subdomains) before judging those checks. If part of the system is not in the repository, list it as Not verified.

Also note whether the project takes payments, takes user input, receives webhooks, fetches user-supplied URLs, uses AI, uses a CMS, loads third-party scripts, stores private files, sends email, uses third-party services, stores personal data or serves several tenants.

Each check has an "Applies" value. `1+` means every tier, `2+` means tiers 2 and 3, and `3` means tier 3 only. Some also have a condition. Mark a check N/A, with a short reason, when its tier or condition is not met. Do not add load balancers, queues or failover to a small site just to complete the list.

## 4. Priorities

- **P0, blocks launch:** can expose data, lose data, charge someone twice, or make the app appear to work when it does not.
- **P1, fix before launch:** users will notice it, or it will fail under normal load.
- **P2, improve soon:** polish, or needed only as the project grows.

The priorities in the files are defaults. Raise or lower one when the project's situation justifies it, and say why.

## 5. Audit report format

Start with the verdict, then the problems. Keep passed checks brief.

```
Verdict: READY / READY WITH RISKS / NOT READY
Project: [stack] | Tier: [1, 2 or 3]
Pass: n | Fail: n | Not verified: n | N/A: n

Findings (P0 first)
[ID] [Priority] [Check name]
  Evidence: file:line, or the test result
  Impact: what goes wrong for users or the business
  Fix: the specific change to make

Not verified: [ID] - what is needed to check it
Passed: [IDs]
N/A: [ID] - reason
```

Verdict rules:

- **NOT READY:** any P0 check fails or is not verified.
- **READY WITH RISKS:** no P0 problem, but a P1 check fails or is not verified.
- **READY:** every applicable P0 and P1 check passes.

After the report, ask which findings to fix. Never describe a project as free of vulnerabilities; the verdict covers only these checks.

## 6. Working rules

- Mark a check as passed only with evidence. If it depends on hosting, dashboards or access you do not have, mark it Not verified.
- Test only systems the user owns or is authorised to test.
- Run burst, load, failure, attack-style and duplicate-payment tests only on local or staging builds, with test accounts and test payment keys.
- Never print a secret in full. Give its location and the last four characters at most.
- Ask before replacing keys, rewriting Git history, running migrations or restoring a backup.
- Follow the project's existing stack and conventions. Ask before adding a paid service, a new infrastructure component or a major dependency.
- Re-run the check after each fix, and run the project's tests before calling the work done.
- Do not silently drop a check. In a full audit, every one of the 83 ends as Pass, Fail, Not verified or N/A.

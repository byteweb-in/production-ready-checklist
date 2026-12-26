# Production-Ready Checklist

**Created by [ByteWeb IT Solutions](https://byteweb.in)**

A Claude Code skill that checks whether a website, web app, API or SaaS project is ready for production. It runs 83 checks, shows evidence for each problem and fixes only what you approve.

It is useful for any project, and especially for code written quickly with AI.

## What it checks

| Area | Checks | Examples |
|---|---|---|
| Security (SEC) | 30 | Access control, tenant isolation, injection, secrets, website-to-backend attacks |
| Vulnerabilities (VULN) | 6 | Dependencies, exposed infrastructure, CI scanning, DDoS protection |
| Reliability (REL) | 11 | Backups and restore tests, logs, alerts, payment reconciliation |
| Scalability (SCALE) | 13 | Queues, connection pooling, load testing, quotas, failover |
| Shipping (SHIP) | 7 | AI-code review, CI/CD, privacy, SEO, email deliverability |
| Performance (PERF) | 8 | Images, caching, N+1 queries, page speed targets |
| User experience (UX) | 8 | Loading, empty and error states, responsive layout, accessibility |

Checks depend on the project. A small website is not failed for lacking load balancers or failover.

## Install

You need [Git](https://git-scm.com) and Claude Code. Replace `YOUR-USERNAME` with the GitHub account that hosts this repository.

### macOS or Linux

```bash
git clone https://github.com/YOUR-USERNAME/production-ready-checklist.git
mkdir -p ~/.claude/skills
cp -R production-ready-checklist/production-ready-checklist ~/.claude/skills/
```

### Windows (PowerShell)

```powershell
git clone https://github.com/YOUR-USERNAME/production-ready-checklist.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force production-ready-checklist\production-ready-checklist "$HOME\.claude\skills\"
```

### For one project only

Copy the inner `production-ready-checklist` folder into that project's `.claude/skills/` folder and commit it. Everyone who works on the project then gets the skill.

Restart Claude Code if the command does not appear.

## Use

Open your project in Claude Code and run one of these:

| Command | What it does |
|---|---|
| `/production-ready-checklist audit` | Full audit with a final verdict |
| `/production-ready-checklist audit SEC VULN` | Security and vulnerability checks only |
| `/production-ready-checklist fix SEC-04 PERF-06` | Fixes specific findings |
| `/production-ready-checklist build` | Applies the checks while you build |

You can also ask in plain words: "Is this project ready for production?"

## Reading the result

| Verdict | Meaning |
|---|---|
| NOT READY | A P0 check failed or could not be verified |
| READY WITH RISKS | No P0 problem, but a P1 check failed or could not be verified |
| READY | Every P0 and P1 check that applies has passed |

- **P0:** blocks launch
- **P1:** fix before launch
- **P2:** improve soon

"Not verified" means the skill could not see enough to judge, which is common for firewalls, backups and cloud settings. Check those by hand.

## Use it safely

- Test only systems you own or have permission to test.
- Run load, attack-style and duplicate-payment tests on local or staging builds, never on production.
- Remove keys and customer data before sharing a report.

## Limits

This skill reduces risk. It does not prove that a project is secure, and Claude can miss or misjudge an issue. Projects that handle payments or customer data still need an independent penetration test. The privacy and tax checks are not legal or financial advice.

## Repository structure

```
README.md
LICENSE
production-ready-checklist/
  LICENSE
  SKILL.md               Modes, project tiers, report format and rules
  references/
    security.md
    vulnerabilities.md
    reliability.md
    scalability.md
    shipping.md
    performance.md
    ux.md
```

## Update

Run `git pull` in the cloned folder, then repeat the copy step.

## Contribute

Open an issue or pull request. A new check needs:

1. The next free ID in its area, such as `SEC-31`
2. The project tier and any condition for when it applies
3. A clear pass condition
4. A way to verify it
5. A priority: P0, P1 or P2

Update the check counts in `SKILL.md`, the area file and this README.

## Author and credit

Created and maintained by [ByteWeb IT Solutions Private Limited](https://byteweb.in), a software development company in Vadodara, India.

If you share, adapt or publish this skill, please credit us with a link:

```markdown
Based on the [Production-Ready Checklist](https://github.com/YOUR-USERNAME/production-ready-checklist) by [ByteWeb IT Solutions](https://byteweb.in)
```

## License

[MIT](LICENSE). You can use, change and share this skill, including in commercial work. Every copy must keep the ByteWeb copyright and license notice.

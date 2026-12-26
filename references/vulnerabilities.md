# Vulnerabilities and exposure

6 checks. "Applies" gives the lowest project tier and any condition. If either is not met, mark the check N/A.

| ID | Check | Applies | Pass when | How to verify | Priority |
|---|---|---|---|---|---|
| VULN-01 | Dependency vulnerabilities | 1+ | Lockfiles are committed and no known critical or high vulnerability remains without a written reason | Run the package manager audit or OSV-Scanner | P0 |
| VULN-02 | Infrastructure exposure | 1+ | Databases, caches, queues, admin panels, env files, Git folders, debug mode and private source maps cannot be reached publicly | Read firewall, port and proxy config; request those paths on the project's own hosts | P0 |
| VULN-03 | Least privilege | 2+ | The app's database user, cloud keys, containers and CI tokens have only the access they need. The app does not run as root | Review grants, IAM policies, container user and CI permissions | P1 |
| VULN-04 | Automated scanning in CI | 2+ | Code, secrets and container images are scanned on every pull request, and serious findings block the merge | Read the CI config and its latest run | P1 |
| VULN-05 | Patching and penetration testing | 2+ | Fix deadlines exist for each severity, with an owner. An independent penetration test is done before major launches or major security changes | Ask for the policy and the latest report | P2 |
| VULN-06 | DDoS, bot and origin protection | 1+ | A CDN or firewall filters abusive traffic, and public forms have bot protection. The origin server accepts web traffic only through that layer, so its IP address cannot be used to bypass it | Review CDN and firewall rules; request the project's own origin IP directly | P1 |

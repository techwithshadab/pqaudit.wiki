# Compliance Policies, Remediation & Portfolio Governance

## 1. Six Built-In Compliance Policy Packs (`--policy`)

| Pack | Authority | Horizon |
|---|---|---|
| `nist-ir-8547` | NIST (US) | 2030 deprecation / 2035 disallowance |
| `cnsa-2.0` | NSA (US National Security Systems) | 2025-2033 strict CNSA 2.0 suite |
| `omb-m-23-02` | US OMB | Annual inventory + priority HNDL remediation |
| `eu-pqc` | European Commission / NIS2 / DORA | 2026 inventory / 2030 high-risk / 2035 full |
| `uk-ncsc` | UK NCSC | 2028 planning / 2031 priority / 2035 complete |
| `hyperscaler-2029` | Industry Consensus (Google / Microsoft) | 2029 hybrid TLS/SSH + core PQC |

```bash
pqaudit policies
pqaudit audit --no-env --path . --policy nist-ir-8547
```

## 2. Guided Config Hardening (`pqaudit remediate`)

Generates dry-run unified diffs (or applies in place with `--apply` and `.bak` backups) for **Nginx**, **Caddy**, **Apache**, **HAProxy**, **OpenSSH (`sshd_config`)**, and **PostgreSQL (`postgresql.conf`)**:

```bash
pqaudit remediate ./infra/ --format diff
pqaudit remediate ./infra/nginx.conf --apply
```

## 3. Org-Wide Portfolio Aggregation (`pqaudit aggregate`)

Merge JSON audit snapshots and CycloneDX 1.6 CBOMs across repositories into an interactive Executive HTML dashboard, consolidated CBOM, and cross-repo burn-down trend:

```bash
pqaudit aggregate ./org-reports/ --format html --output org-dashboard.html
pqaudit aggregate ./q2-reports/ --baseline q1-portfolio.json --format markdown
```

Full documentation: [Compliance Policies](https://techwithshadab.github.io/pqaudit/guides/compliance-policies/) | [Remediation & Portfolio](https://techwithshadab.github.io/pqaudit/guides/remediation-portfolio/)

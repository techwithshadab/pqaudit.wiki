# Compliance Policies, Remediation & Portfolio Governance

## 1. Six Built-In Compliance Policy Packs (`--policy`)

| Pack | Authority | Horizon |
|---|---|---|
| `nist-ir-8547` | NIST (US) | 2030 deprecation / 2035 disallowance |
| `cnsa-2.0` | NSA (US National Security Systems) | 2025-2033 strict CNSA 2.0 suite |
| `eo-14412` | US Executive Office of the President | HVA key establishment 2030-12-31 / signatures 2031-12-31 |
| `omb-m-26-15` | US OMB | Agency migration plan + prioritised HVA remediation |
| `omb-m-23-02` | US OMB (superseded by M-26-15) | Annual inventory + priority HNDL remediation |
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

### What `--apply` will and will not touch

Remediation is dry-run by default; `--apply` is the only command in pqaudit that
writes to files it discovered itself, so it is deliberately conservative:

- **Symlinks are skipped**, and every target is checked to resolve inside the
  path you passed, so a link inside a scanned tree cannot redirect a write.
- **Backups and patch leftovers** (`.bak`, `.orig`, `.rej`, `.swp`) are never
  targets, so re-running leaves your original `.bak` intact.
- **Source and documentation files are never rewritten.** A `.py`, `.md` or
  `.json` file that merely mentions `Ciphers` or `ssl_protocols` is not a config.
- **File mode and line endings are preserved**, so a `0600` config keeps its
  permissions and a CRLF file stays CRLF.
- Configs that are not valid UTF-8 are patched byte-for-byte rather than skipped.

> **Upgrading from 1.0.2 or earlier?** The first three protections above were
> added in 1.0.3. See the
> [security advisory](https://github.com/techwithshadab/pqaudit/blob/main/SECURITY.md#security-advisories)
> for what to check if you ran `--apply` on an older version.

## 3. Org-Wide Portfolio Aggregation (`pqaudit aggregate`)

Merge JSON audit snapshots and CycloneDX 1.6 CBOMs across repositories into an interactive Executive HTML dashboard, consolidated CBOM, and cross-repo burn-down trend:

```bash
pqaudit aggregate ./org-reports/ --format html --output org-dashboard.html
pqaudit aggregate ./q2-reports/ --baseline q1-portfolio.json --format markdown
```

Full documentation: [Compliance Policies](https://techwithshadab.github.io/pqaudit/guides/compliance-policies/) | [Remediation & Portfolio](https://techwithshadab.github.io/pqaudit/guides/remediation-portfolio/)


## Which US federal pack?

`omb-m-26-15` is the current one. Executive Order 14412 (22 June 2026) and OMB
M-26-15 (24 June 2026) replaced the 2022 inventory-only posture of M-23-02, and
final NIST IR 8547 (27 October 2026) set the schedule: quantum-vulnerable
public-key cryptography is deprecated after 2030 and disallowed after 2035.
`cnsa-2.0` and `eo-14412` require FIPS 203 ML-KEM specifically, so a host
offering only `sntrup761x25519-sha512@openssh.com` does not satisfy them.

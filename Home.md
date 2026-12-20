# Welcome to the `pqaudit` Wiki

**Zero-dependency post-quantum cryptography readiness auditor, Scoring v2 engine, compliance policy gate, config remediator, and AI/MCP security scanner** (Python 3.10+ standard library only, **Apache-2.0**).

![pqaudit Architecture Overview](https://raw.githubusercontent.com/techwithshadab/pqaudit/main/docs/assets/pqaudit-architecture-overview.png)

## Quick Install (Zero-Install `uvx`, PyPI, Docker, Homebrew)

```bash
# Try in 1 second with zero install
uvx pqaudit scan --host cloudflare.com --ssh github.com:22
uvx pqaudit audit --path .

# Or install via PyPI / Docker / Homebrew
pip install pqaudit
docker run --rm -v "$PWD:/workspace:ro" ghcr.io/techwithshadab/pqaudit:latest audit --no-env --path /workspace
brew install --formula https://raw.githubusercontent.com/techwithshadab/pqaudit/main/packaging/homebrew/pqaudit.rb
```

## Wiki Navigation

| Guide | What You Will Learn |
|---|---|
| **[[Getting Started\|Getting-Started]]** | Install `pqaudit`, run your first repo and live TLS/SSH audit, generate HTML/CBOM/SARIF outputs, and configure `pqaudit.toml`. |
| **[[Scoring v2 Guide\|Scoring-v2-Guide]]** | Understand Readiness (`0-100` or `N/A`), Crypto-Agility, Coverage, `L0`-`L4` Maturity, Score Waterfall, What-If Quick Wins, `--org-profile`, and `--target-type`. |
| **[[AI and Agentic PQC\|AI-and-Agentic-PQC]]** | Audit Model Weights, RAG / Vector DBs, remote MCP configs (`--probe-mcp`), and Non-Human Identities (NHI). |
| **[[Compliance Policies and Remediation\|Compliance-Policies-and-Remediation]]** | Enforce 8 built-in policy packs (`nist-ir-8547`, `cnsa-2.0`, `eo-14412`, `omb-m-26-15`, `eu-pqc`, `uk-ncsc`, `omb-m-23-02`, `hyperscaler-2029`), patch configs (`pqaudit remediate`), and aggregate org portfolios (`pqaudit aggregate`). |
| **[[GitHub Action and MCP Server\|GitHub-Action-and-MCP-Server]]** | Drop `uses: techwithshadab/pqaudit@v1` into GitHub Actions CI and connect `pqaudit mcp` to Antigravity, Claude Desktop, or Cursor. |

## Official Resources

- **Full MkDocs Documentation Site:** https://techwithshadab.github.io/pqaudit/
- **Live PQC Readiness Leaderboard (TLS 1.3 ML-KEM, SSHv2, 20 OSS Repos):** https://techwithshadab.github.io/pqaudit/leaderboard/
- **Live Interactive HTML Report Demo:** https://techwithshadab.github.io/pqaudit/demo/sample-report.html
- **GitHub Marketplace Action:** https://github.com/marketplace/actions/pqaudit-post-quantum-readiness-audit
- **PyPI Package:** https://pypi.org/project/pqaudit/
- **Source Repository:** https://github.com/techwithshadab/pqaudit

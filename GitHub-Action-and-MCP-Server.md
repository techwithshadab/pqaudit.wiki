# GitHub Action & MCP Server

## 1. Official GitHub Marketplace Action

Published on the **[GitHub Marketplace](https://github.com/marketplace/actions/pqaudit-post-quantum-readiness-audit)**. Add `techwithshadab/pqaudit@v1` directly to any workflow:

```yaml
- name: Run pqaudit Post-Quantum Readiness Audit
  uses: techwithshadab/pqaudit@v1
  with:
    path: .
    policy: nist-ir-8547
    fail-on: p0
    comment-pr: "true"
    upload-sarif: "true"
```

Outputs `readiness-score`, `readiness-grade`, `agility-score`, `agility-grade`, `p0-count`, `p1-count`, `policy-passed`, `json-path`, and `sarif-path`.

## 2. Pre-Commit Hook

```yaml
repos:
  - repo: https://github.com/techwithshadab/pqaudit
    rev: v1.0.2
    hooks:
      - id: pqaudit
```

## 3. Built-In Zero-Dependency MCP Server (`pqaudit mcp`)

Connect `pqaudit` directly to Antigravity, Claude Desktop, Cursor, or VS Code Copilot:

```json
{
  "mcpServers": {
    "pqaudit": {
      "command": "pqaudit",
      "args": ["mcp"]
    }
  }
}
```

Exposes 9 tools over JSON-RPC 2.0 stdio: `classify_primitive`, `audit_path`, `probe_tls`, `probe_ssh`, `analyze_pcap`, `enrich_sbom`, `generate_remediation_patches`, `aggregate_portfolio`, and `list_pqc_standards` / `list_compliance_policies`.

Full documentation: [GitHub Action & CI/CD](https://techwithshadab.github.io/pqaudit/guides/cicd-github-action/) | [MCP Server](https://techwithshadab.github.io/pqaudit/guides/mcp-server/)

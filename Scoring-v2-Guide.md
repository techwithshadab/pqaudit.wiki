# Scoring v2 Guide

![pqaudit Scoring v2 Model](https://raw.githubusercontent.com/techwithshadab/pqaudit/main/docs/assets/pqaudit-scoring-v2-model.jpg)

`pqaudit` Scoring v2 computes **four orthogonal, 100% deterministic metrics** (never a black-box score):

1. **Post-Quantum Readiness (`0-100 / A-F`, or `N/A (Unverified)` on 0-finding scans)**:
   - Empty or unverified scans never return a misleading `100/100 (Grade A)`.
   - Weighted by **Mosca's Theorem (`X + Y >= Z`)**, **discovery confidence** (`usedforsecurity=False` incurs `0` points), **usage role** (HNDL confidentiality vs. long-term signing vs. ephemeral JWT auth), **cryptanalytic qubit tier (`T0`-`T4`)**, and optional **CARAF data tiers** (`pqaudit.toml`).
2. **Crypto-Agility Score (`0-100 / A-F`, or `N/A`)**:
   - Penalizes rotation blockers: hardcoded code crypto, static public-key pins (`Public-Key-Pins` / `pin-sha256`), primitive sprawl, long-lived/unmanaged certs (`>365d`), missing hybrid TLS/SSH transport, middlebox ML-KEM drops, and static/long-lived Non-Human Identities.
3. **Audit Coverage (`unverified` / `partial` / `comprehensive`)**:
   - Tracks inspected vs. missing planes (`code`, `dependencies`, `configs_iac`, `certs_keys`, `live_transport`, `ai_agentic`).
4. **PQC Maturity Level (`L0` to `L4`)**:
   - `L0 Unassessed` -> `L1 Inventoried` -> `L2 Classically Clean & Agile` -> `L3 Hybrid Transit PQC` -> `L4 Full Post-Quantum Ready`.

## Score Waterfall, What-If Simulator & Profiles

```bash
# Calibrate Mosca's X, Y, Z for regulated financial/healthcare teams
pqaudit audit --no-env --path . --org-profile regulated-fin-health

# Opt-in contextual target type (app, library, protocol, infra, ai-agent)
pqaudit audit --no-env --path . --target-type library

# Persona views (developer, executive, auditor, agent)
pqaudit audit --no-env --path . --view executive
pqaudit audit --no-env --path . --view agent
```

Full documentation: [Scoring v2 & Risk Model](https://techwithshadab.github.io/pqaudit/guides/scoring-v2/)

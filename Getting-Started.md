# Getting Started

## 1. Install `pqaudit` (or Try Zero-Install via `uvx`)

Requires **Python 3.10+** with **zero external runtime dependencies**:

```bash
# Zero-install trial (uvx)
uvx pqaudit scan --host cloudflare.com --ssh github.com:22

# Or install via PyPI, Docker (GHCR), or Homebrew
pip install pqaudit
docker run --rm -v "$PWD:/workspace:ro" ghcr.io/techwithshadab/pqaudit:latest audit --no-env --path /workspace
brew install --formula https://raw.githubusercontent.com/techwithshadab/pqaudit/main/packaging/homebrew/pqaudit.rb
```

## 2. Run Your First Audit

```bash
# Audit the current repository with a 10-year confidentiality window
pqaudit audit --no-env --path . --data-lifetime 10 --horizon 10

# Executive 1-page Markdown summary
pqaudit audit --no-env --path . --view executive --format markdown

# Interactive dark-mode HTML report + Shields-style SVG badge
pqaudit audit --no-env --path . --format html --output audit.html --badge pqc-badge.svg
```

## 3. Probe Live TLS 1.3 Hybrid ML-KEM, Mail STARTTLS, and SSHv2

Works even on hosts with OpenSSL < 3.5 using our pure-stdlib FIPS 203 raw ClientHello wire prober:

```bash
pqaudit scan \
  --host cloudflare.com \
  --host smtp://mail.example.com:587 \
  --ssh github.com:22 \
  --require-pq-kex
```

`--require-pq-kex` accepts any post-quantum key exchange, including
`sntrup761x25519-sha512@openssh.com`. sntrup761 is genuinely post-quantum but is
not a NIST standard, so it satisfies neither CNSA 2.0 nor NIST IR 8547. Use
`--require-mlkem` where the gate must mean FIPS 203 ML-KEM specifically:

```bash
pqaudit scan --ssh github.com:22 --require-mlkem
```

Both flags are available on `scan`, `audit` and `pcap`, and exit `2` when the
gate fails.

## 4. Fleet Discovery & Offline PCAP Analysis

```bash
# Bulk targets file + opt-in Certificate Transparency subdomain discovery
pqaudit audit --no-env --targets-file fleet.txt --discover-ct example.com --policy hyperscaler-2029

# Pure-stdlib offline .pcap / .pcapng TLS & SSH handshake analyzer (no libpcap/scapy)
pqaudit pcap capture.pcapng --format html --output pcap-audit.html
```

## 5. Sector Configuration & Audited Suppressions

```bash
# Built-in presets: default, clinic, ngo, local-gov, startup
pqaudit init --profile clinic
```

To suppress an intentional non-security hash while preserving a full audit trail for reviewers:

```python
blob_id = hashlib.sha1(data).hexdigest()  # pqaudit: ignore reason="Git object blob hash"
```

Full reference: [MkDocs Getting Started](https://techwithshadab.github.io/pqaudit/guides/getting-started/) | [CLI Reference](https://techwithshadab.github.io/pqaudit/guides/cli-reference/)

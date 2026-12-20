# AI & Agentic Post-Quantum Auditing

![AI & Agentic Post-Quantum Threat Surface](https://raw.githubusercontent.com/techwithshadab/pqaudit/main/docs/assets/pqaudit-ai-agentic-pqc.png)

`pqaudit` inspects **four AI & Agentic threat layers** natively with zero external dependencies (`pqaudit/aiscan.py`):

| Layer | Discovered Assets | Threat Vector | Recommended Defense |
|---|---|---|---|
| **01. Model Weights & Training Data** | `.safetensors`, `.gguf`, `.ckpt`, S3/GCS/HuggingFace pipelines | High-Value HNDL (`>= 10y` IP shelf life) | Hybrid ML-KEM transit + AES-256-GCM at rest |
| **02. RAG & Vector Databases** | Pinecone, Qdrant, Weaviate, Milvus, Chroma, pgvector, OpenSearch | Concentrated Embedding Store HNDL | Verified TLS 1.3 + `X25519MLKEM768` |
| **03. Agent-to-MCP Transport** | `mcp.json`, `claude_desktop_config.json`, remote SSE/HTTP servers | Aggregated Context Capture | `--probe-mcp` to verify `X25519MLKEM768` live |
| **04. Non-Human Identities (NHI)** | Static service-account JSON keys, long-lived `RS256`/`ES256` agent JWTs | Harvest Now, Forge Later | Short-lived OIDC/SPIFFE (`<= 1h`) + roadmap `ML-DSA` |

## Run an AI / Agentic Audit

```bash
pqaudit audit \
  --no-env \
  --path . \
  --target-type ai-agent \
  --probe-mcp \
  --view agent
```

Full documentation: [AI & Agentic PQC Auditing](https://techwithshadab.github.io/pqaudit/guides/ai-agentic/)

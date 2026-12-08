<div align="center">
  <a href="https://factlot.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img src="./assets/banner-dark.svg" alt="FactLot — Open-Core Commercial Real Estate Infrastructure" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://factlot.com/"><img src="https://img.shields.io/badge/Platform-factlot.com-12171c?style=flat-square&labelColor=0d1114" alt="factlot.com" /></a>
  <a href="https://factlot.com/houston/"><img src="https://img.shields.io/badge/Houston_CRE-87k_HCAD_Parcels-b83707?style=flat-square&labelColor=0d1114" alt="Houston CRE Hub" /></a>
  <a href="https://factlease.com/houston"><img src="https://img.shields.io/badge/Rent_Ledger-factlease.com-0a6a57?style=flat-square&labelColor=0d1114" alt="factlease.com" /></a>
  <a href="https://factlot.com/llms-full.txt"><img src="https://img.shields.io/badge/AI_Reference-llms--full.txt-12171c?style=flat-square&labelColor=0d1114" alt="llms-full.txt" /></a>
  <a href="https://factlot.com/.well-known/agent.json"><img src="https://img.shields.io/badge/Google_A2A-agent.json-12171c?style=flat-square&labelColor=0d1114" alt="A2A Agent Card" /></a>
  <a href="mailto:robert@factlot.com"><img src="https://img.shields.io/badge/Contact-robert%40factlot.com-12171c?style=flat-square&labelColor=0d1114" alt="Contact" /></a>
</p>

---

### Open-Core Commercial Real Estate (CRE) Architecture

**FactLot** builds cited, deterministic infrastructure for Commercial Real Estate brokers, owners, institutional investors, and autonomous AI agents — pairing public-record parcel registries and dated asking-rent ledgers with verifiable underwriting math.

| Layer | Surface / Repository | What It Provides | License |
| :--- | :--- | :--- | :--- |
| **Layer 1 · Standard** | [**`factlot-core`**](https://github.com/9mp96ygnbk-alt/factlot-core) | Canonical `fl:*` IDs (`fl:parcel:*`, `fl:lease:*`, `fl:deal:*`), 50+ deterministic underwriting & Texas tax calculators, RFC 6962 Merkle proofs, zero-LLM PDF/XLSX deliverables, and `@factlot/mcp` | **Apache 2.0** |
| **Layer 2 · Operating System** | [**`factlot-os`**](https://github.com/9mp96ygnbk-alt/factlot-os) | Multi-tenant PostgreSQL 17 `FORCE RLS` CRE OS — Broker Deal OS, Owner Executive Hub, 10-stakeholder workflows, Brokerage CMS & 68-tool MCP / Google A2A server ([Live OS →](https://record.factlot.com)) | **FSL 1.1** |
| **Open Fact Layer** | [**`factlot`**](https://github.com/9mp96ygnbk-alt/factlot) | [`factlot.com`](https://factlot.com) web platform, [**Houston CRE Hub (87,717 HCAD parcels)**](https://factlot.com/houston/), [Texas §42.26 Tax Calculator](https://factlot.com/calculators/texas-unequal-appraisal/), hosted MCP & REST/OpenAPI (`api.factlot.com`), and Python SDK | **Apache 2.0** |
| **Public Rent Ledger** | [**FactLease**](https://factlease.com) | Dated public commercial asking-rent observations across Greater Houston & San Antonio — source-cited, never estimated, with interactive atlas & Streamable HTTP MCP | Public Ledger |
| **IDE & Agent Plugins** | [**`factlot-cursor-plugin`**](https://github.com/9mp96ygnbk-alt/factlot-cursor-plugin) | Commercial real estate underwriting & lease-analysis skills for Cursor backed by deterministic calculators | **Apache 2.0** |

---

### Connect an AI Agent in 10 Seconds

```bash
# Connect Claude Code directly to the live hosted FactLot MCP server (67 tools, zero key on free tier)
claude mcp add --transport http factlot https://api.factlot.com/mcp

# Or run the local standalone stdio MCP server directly from the GitHub release
npx -y https://github.com/9mp96ygnbk-alt/factlot/releases/download/v0.5.0/factlot-mcp-standalone-0.5.0.tgz
```

| Endpoint | Protocol | URL |
| :--- | :--- | :--- |
| **FactLot Hosted MCP** | Streamable HTTP / OAuth 2.1 | `https://api.factlot.com/mcp` |
| **FactLease Asking-Rent MCP** | Streamable HTTP | `https://factlease.com/mcp` |
| **Google A2A Agent Cards** | JSON (`/.well-known/agent.json`) | [`factlot.com`](https://factlot.com/.well-known/agent.json) · [`factlease.com`](https://factlease.com/.well-known/agent.json) |
| **MCP Discovery Manifests** | JSON (`/.well-known/mcp.json`) | [`factlot.com`](https://factlot.com/.well-known/mcp.json) · [`factlease.com`](https://factlease.com/.well-known/mcp.json) |
| **Machine Guides** | Markdown (`/llms.txt`, `/llms-full.txt`) | [`factlot.com/llms-full.txt`](https://factlot.com/llms-full.txt) · [`factlot.com/llms.txt`](https://factlot.com/llms.txt) · [`factlease.com/llms.txt`](https://factlease.com/llms.txt) |

---

### Engineering Principles

- **Source-level provenance** — Every parcel value, tax roll entry, and commercial asking rent carries its public source URL and observation date. Unstated fields remain `null` — never hallucinated or interpolated.
- **Deterministic underwriting math** — NER, CAM gross-up, WALT, debt sizing, direct cap, and Texas Tax Code §41.43 / §42.26 unequal-appraisal calculations run as pure, versioned, zero-LLM functions with SHA-256 receipts.
- **Open-core & agent-native** — Core standards and `@factlot/mcp` are permanently Apache 2.0; every public surface publishes clean Schema.org JSON-LD, OpenAPI, MCP, and Google A2A discovery.

<p align="center">
  <sub>Houston &amp; San Antonio, Texas &nbsp;&middot;&nbsp; <a href="https://factlot.com">factlot.com</a> &nbsp;&middot;&nbsp; <a href="https://factlease.com">factlease.com</a> &nbsp;&middot;&nbsp; <a href="mailto:robert@factlot.com">robert@factlot.com</a></sub>
</p>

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
  Maintainer account for the official <a href="https://github.com/factlot"><strong>@factlot</strong></a> GitHub organization.
</p>

<p align="center">
  <a href="https://github.com/factlot"><img src="https://img.shields.io/badge/GitHub_Org-github.com%2Ffactlot-12171c?style=flat-square&labelColor=0d1114" alt="github.com/factlot" /></a>
  <a href="https://factlot.com/"><img src="https://img.shields.io/badge/Platform-factlot.com-12171c?style=flat-square&labelColor=0d1114" alt="factlot.com" /></a>
  <a href="https://www.npmjs.com/package/@factlot/mcp"><img src="https://img.shields.io/npm/v/%40factlot%2Fmcp?style=flat-square&label=%40factlot%2Fmcp&labelColor=0d1114" alt="npm @factlot/mcp" /></a>
  <a href="https://factlot.com/houston/"><img src="https://img.shields.io/badge/Houston_CRE-87k_HCAD_Parcels-b83707?style=flat-square&labelColor=0d1114" alt="Houston CRE Hub" /></a>
  <a href="https://factlease.com/houston"><img src="https://img.shields.io/badge/Rent_Ledger-factlease.com-0a6a57?style=flat-square&labelColor=0d1114" alt="factlease.com" /></a>
  <a href="mailto:contact@factlot.com"><img src="https://img.shields.io/badge/Contact-contact%40factlot.com-12171c?style=flat-square&labelColor=0d1114" alt="Contact" /></a>
</p>

---

### Open-Core Commercial Real Estate (CRE) Architecture

**FactLot** builds cited, deterministic infrastructure for Commercial Real Estate brokers, owners, institutional investors, and autonomous AI agents — pairing public-record parcel registries (`1,099,275` commercial parcels across `87` hosted U.S. counties, including `323,785` in Texas and `87,717` in Harris County HCAD) and dated asking-rent ledgers with verifiable underwriting math.

All public repositories live under [**`github.com/factlot`**](https://github.com/factlot):

| Layer | Surface / Repository | What It Provides | License |
| :--- | :--- | :--- | :--- |
| **Open Fact Layer** | [**`factlot/factlot`**](https://github.com/factlot/factlot) | [`factlot.com`](https://factlot.com) web platform, [**Houston CRE Hub (87,717 HCAD parcels)**](https://factlot.com/houston/), [26 deterministic CRE calculators](https://factlot.com/calculators/), hosted MCP & REST/OpenAPI (`api.factlot.com`), and Python SDK | **Apache-2.0 / MIT** |
| **Layer 1 · Standard** | [**`factlot/factlot-core`**](https://github.com/factlot/factlot-core) | Canonical `fl:*` IDs (`fl:parcel:*`, `fl:lease:*`, `fl:deal:*`), 26 deterministic underwriting & Texas tax calculators, RFC 6962 Merkle proofs, zero-LLM PDF/XLSX deliverables, and `@factlot/mcp` | **Apache-2.0** |
| **Layer 2 · Operating System** | [**`factlot/factlot-os`**](https://github.com/factlot/factlot-os) | Multi-tenant PostgreSQL 17 `FORCE RLS` CRE OS — Broker Deal OS, Owner Executive Hub, 10-stakeholder workflows, Brokerage CMS & MCP / Google A2A server ([Live OS →](https://record.factlot.com)) | **FSL-1.1-Apache-2.0** |
| **IDE & Agent Plugins** | [**`factlot/factlot-cursor-plugin`**](https://github.com/factlot/factlot-cursor-plugin) | Commercial real estate underwriting & lease-analysis skills for Cursor backed by deterministic calculators | **Apache-2.0** |
| **Public Rent Ledger** | [**Fact Lease**](https://factlease.com) | Dated public commercial asking-rent observations across Greater Houston & San Antonio — source-cited, never estimated, with interactive atlas & Streamable HTTP MCP | Public Ledger |

---

### Connect an AI Agent in 10 Seconds

```bash
# Connect Claude Code directly to the live hosted FactLot MCP server (zero key on free tier)
claude mcp add --transport http factlot https://api.factlot.com/mcp

# Or run the local stdio MCP server via npm (Node 22.6+, zero network calls)
npx -y @factlot/mcp
```

| Endpoint | Protocol | URL |
| :--- | :--- | :--- |
| **FactLot Hosted MCP** | Streamable HTTP / OAuth 2.1 | `https://api.factlot.com/mcp` |
| **FactLot Scoped Packs** | Streamable HTTP | `https://api.factlot.com/mcp?pack=core` · `?pack=houston` |
| **Fact Lease Asking-Rent MCP** | Streamable HTTP | `https://factlease.com/mcp` |
| **Google A2A Agent Cards** | JSON (`/.well-known/agent-card.json`) | [`factlot.com`](https://factlot.com/.well-known/agent-card.json) · [`factlease.com`](https://factlease.com/.well-known/agent.json) |
| **MCP Discovery Manifests** | JSON (`/.well-known/mcp.json`) | [`factlot.com`](https://factlot.com/.well-known/mcp.json) · [`factlease.com`](https://factlease.com/.well-known/mcp.json) |
| **Machine Guides** | Markdown (`/llms.txt`, `/llms-full.txt`) | [`factlot.com/llms-full.txt`](https://factlot.com/llms-full.txt) · [`factlot.com/llms.txt`](https://factlot.com/llms.txt) · [`factlease.com/llms.txt`](https://factlease.com/llms.txt) |

---

### Engineering Principles

- **Source-level provenance** — Every parcel value, tax roll entry, and commercial asking rent carries its public source URL and observation date. Unstated fields remain `null` — never hallucinated or interpolated.
- **Deterministic underwriting math** — 26 calculators (NER, CAM gross-up, WALT, debt sizing, direct cap, DCF, waterfalls, and Texas Tax Code §41.43 / §42.26 unequal-appraisal arithmetic) run as pure, versioned, zero-LLM functions with audit trails.
- **Transparent open-core licensing** — Core standards, calculators, and `@factlot/mcp` are Apache-2.0 / MIT; FactLot OS is source-available under FSL-1.1-Apache-2.0 (converts to Apache-2.0 after 2 years); hosted registry packs and cloud conveniences run on `api.factlot.com`.

<p align="center">
  <sub>Houston &amp; San Antonio, Texas &nbsp;&middot;&nbsp; <a href="https://github.com/factlot">github.com/factlot</a> &nbsp;&middot;&nbsp; <a href="https://factlot.com">factlot.com</a> &nbsp;&middot;&nbsp; <a href="https://factlease.com">factlease.com</a> &nbsp;&middot;&nbsp; <a href="mailto:contact@factlot.com">contact@factlot.com</a></sub>
</p>

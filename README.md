# Gixo Remote MCP Servers & Public API Documentation

Official documentation, MCP client configuration, and OpenAPI specification for [Gixo](https://gixo.ai)'s hosted Model Context Protocol (MCP) connectors and public REST API.

Gixo builds workflow-specific AI document workspaces for content ([Gixo Quill](https://gixo.ai/quill)), presentations ([Gixo Lumen](https://gixo.ai/lumen)), proposals and RFPs ([Gixo Arc](https://gixo.ai/arc)), contracts ([Gixo Lex](https://gixo.ai/lex)), charts and visuals ([Gixo Prism](https://gixo.ai/prism)), and books ([Gixo Folio](https://gixo.ai/folio)).

---

## Hosted Remote MCP Servers

All Gixo MCP servers use **Streamable HTTP** transport with **OAuth 2.1** sign-in and are published in the official MCP Registry.

| Server | Official Registry Name | Endpoint URL | Tools | Docs |
| --- | --- | --- | --- | --- |
| **[Gixo Lumen](https://gixo.ai/lumen)** | `ai.gixo/lumen` | `https://gixo.ai/mcp/lumen` | 7 | [Setup Guide](https://gixo.ai/docs/mcp/lumen) · [Reference](./docs/lumen.md) |
| **[Gixo Arc](https://gixo.ai/arc)** | `ai.gixo/arc` | `https://gixo.ai/mcp/arc` | 9 | [Setup Guide](https://gixo.ai/docs/mcp/arc) · [Reference](./docs/arc.md) |
| **[Gixo Lex](https://gixo.ai/lex)** | `ai.gixo/lex` | `https://gixo.ai/mcp/lex` | 8 | [Setup Guide](https://gixo.ai/docs/mcp/lex) · [Reference](./docs/lex.md) |

> **All MCP connectors:** [https://gixo.ai/docs/mcp](https://gixo.ai/docs/mcp)

### What Each Server Does

- **Gixo Lumen (`https://gixo.ai/mcp/lumen`)** — Build presentation decks from notes or a web page, preview slide edits before saving, and export PowerPoint (`.pptx`) or PDF.
- **Gixo Arc (`https://gixo.ai/mcp/arc`)** — Analyze proposal drafts (no account required for `analyze_proposal_draft`), attach RFPs and check requirement coverage, insert approved-library answers with preview/apply approval, and export Word (`.docx`), PDF, or compliance matrix CSV.
- **Gixo Lex (`https://gixo.ai/mcp/lex`)** — Run deterministic contract checks for clause coverage, defined terms, cross-references, and execution readiness (no account required for `check_contract`), compare saved agreements against approved precedents, inspect lifecycle events, and export Word or PDF. *(Drafting assistance only; not legal advice.)*

---

## Quick Start

### Claude Code

```bash
claude mcp add --transport http gixo-lumen https://gixo.ai/mcp/lumen
claude mcp add --transport http gixo-arc https://gixo.ai/mcp/arc
claude mcp add --transport http gixo-lex https://gixo.ai/mcp/lex
```

Then run `/mcp` inside a Claude Code session, pick a connector, and sign in to Gixo via OAuth.

### Claude (Web & Desktop)

Install directly from Claude's official directory:
- [Gixo Lumen in Claude Directory](https://claude.ai/directory/gixo-lumen)
- [Gixo Arc in Claude Directory](https://claude.ai/directory/gixo-arc)
- [Gixo Lex in Claude Directory](https://claude.ai/directory/gixo-lex)

Or add manually under **Customize > Connectors > Add custom connector** using one of the endpoint URLs above.

### ChatGPT

Enable Developer Mode in ChatGPT settings, add a remote MCP connector pointing to `https://gixo.ai/mcp/lumen`, `https://gixo.ai/mcp/arc`, or `https://gixo.ai/mcp/lex` with OAuth sign-in, and authorize your Gixo account.

### Generic MCP Client (`mcp.json`)

See [`mcp-config.json`](./mcp-config.json) for a copy-pasteable Streamable HTTP configuration snippet:

```json
{
  "mcpServers": {
    "gixo-lumen": {
      "type": "http",
      "url": "https://gixo.ai/mcp/lumen"
    },
    "gixo-arc": {
      "type": "http",
      "url": "https://gixo.ai/mcp/arc"
    },
    "gixo-lex": {
      "type": "http",
      "url": "https://gixo.ai/mcp/lex"
    }
  }
}
```

---

## Public REST API & OpenAPI Specification

Gixo also provides an asynchronous REST API (`v1`) for Enterprise workspaces:

- **API Guide:** [https://gixo.ai/docs/api](https://gixo.ai/docs/api)
- **Live OpenAPI 3.0.4 Spec:** [https://gixo.ai/api/v1/openapi.json](https://gixo.ai/api/v1/openapi.json) (mirrored in [`openapi.json`](./openapi.json))
- **Authentication:** `Authorization: Bearer gixo_live_...` with scoped permissions (`{product}:read`, `{product}:write`) and `Idempotency-Key` support on `POST`.

---

## Links & Support

- **Website:** [https://gixo.ai](https://gixo.ai)
- **Pricing (14-day free trial):** [https://gixo.ai/pricing](https://gixo.ai/pricing)
- **Trust Center:** [https://gixo.ai/trust](https://gixo.ai/trust)
- **Privacy Policy:** [https://gixo.ai/privacy-policy](https://gixo.ai/privacy-policy)
- **Support:** [https://gixo.ai/support](https://gixo.ai/support) · `support@gixo.ai`

---

## Official Profiles & Resources

- **Official Link Hubs:** [linktr.ee/gixo.ai](https://linktr.ee/gixo.ai) · [beacons.ai/gixoai](https://beacons.ai/gixoai)
- **Product Overview Deck:** [Gixo Overview Flipbook (Heyzine)](https://heyzine.com/flip-book/d4261c4a8a.html) · [Gixo Lumen Showcase Deck (Slides.com)](https://slides.com/gixo/gixo-lumen)
- **Whop Storefront (Free 14-Day Trial):** [whop.com/gixo](https://whop.com/gixo/) · [AI Workspaces Listing](https://whop.com/gixo/ai-workspaces/)
- **Vendor & Product Profiles:** [SaaSHub (Gixo Arc)](https://www.saashub.com/gixo-arc) · [SaaSHub (Gixo Lex)](https://www.saashub.com/gixo-lex) · [SaaSHub (Gixo Quill)](https://www.saashub.com/gixo-quill) · [LinkedIn](https://www.linkedin.com/company/108664967/) · [Context7 Docs Index](https://context7.com/websites/gixo_ai) · [LobeHub MCP](https://lobehub.com/mcp/gixo-ai-gixo-mcp) · [The Org](https://theorg.com/org/gixo) · [Himalayas](https://himalayas.app/companies/gixo)
- **Engineering Notes:** [Shipping Stateless Streamable HTTP Remote MCP Servers (DEV.to)](https://dev.to/hardikparikh29/shipping-stateless-streamable-http-remote-mcp-servers-with-oauth-21-and-preview-before-apply-safety-1k9n) · [Hashnode Profile](https://hashnode.com/@hardikparikh) · [DevHunt](https://devhunt.org/tool/gixo-mcp-api)
- **Zenodo Open-Access Technical Overview (CERN):** [Gixo Architecture Overview (2026)](https://zenodo.org/records/25247465) · DOI [`10.5281/zenodo.25247465`](https://doi.org/10.5281/zenodo.25247465)

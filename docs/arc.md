# Gixo Arc MCP Server Reference

- **Product:** [Gixo Arc](https://gixo.ai/arc)
- **Official Registry Name:** `ai.gixo/arc`
- **Remote Endpoint:** `https://gixo.ai/mcp/arc`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 (`analyze_proposal_draft` works without an account)
- **Official Setup Page:** [https://gixo.ai/docs/mcp/arc](https://gixo.ai/docs/mcp/arc)

## Overview

Gixo Arc answers RFPs first and writes proposals second. Through MCP, AI assistants can evaluate proposal drafts, attach an RFP and extract requirements, check requirement coverage, create drafts, insert answers from your approved library after preview approval, and export Word (`.docx`), PDF, or CSV compliance matrices.

## Tools

| Tool | Description | Access |
| --- | --- | --- |
| `analyze_proposal_draft` | Checks a pasted proposal draft for structure and coverage. Saves nothing. | No account needed |
| `check_rfp_coverage` | Checks which requirements of an RFP a draft or saved proposal covers. Saves nothing. | Sign-in + Arc plan |
| `create_proposal_draft` | Creates a proposal draft in your Arc workspace. | Sign-in + Arc plan |
| `attach_rfp_to_proposal` | Attaches an RFP to an existing proposal and lists its requirements without altering text. | Sign-in + Arc plan |
| `get_proposal` | Shows a proposal's status, readiness, and requirement counts. | Sign-in |
| `list_my_proposals` | Lists your proposals, newest first. | Sign-in |
| `export_proposal` | Returns a download link for Word (`.docx`), PDF, or a CSV compliance matrix. | Sign-in |
| `preview_proposal_edit` | Proposes a text rewrite or inserts approved-library answers for blank requirements before saving. | Sign-in + Arc plan |
| `apply_proposal_edit` | Saves the changes approved from a preview. | Sign-in |

## Safe Edit Workflow

All text rewrites and approved-library insertions are previewed via `preview_proposal_edit` and written only when explicitly approved via `apply_proposal_edit`. Requirements with no approved answer in your library remain blank.

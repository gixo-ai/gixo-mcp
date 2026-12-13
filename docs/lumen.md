# Gixo Lumen MCP Server Reference

- **Product:** [Gixo Lumen](https://gixo.ai/lumen)
- **Official Registry Name:** `ai.gixo/lumen`
- **Remote Endpoint:** `https://gixo.ai/mcp/lumen`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1
- **Official Setup Page:** [https://gixo.ai/docs/mcp/lumen](https://gixo.ai/docs/mcp/lumen)

## Overview

Gixo Lumen builds presentation decks in your Gixo workspace from notes, a brief, or a web page, previews proposed slide edits before saving them, and exports decks as PowerPoint (`.pptx`) or PDF.

## Tools

| Tool | Description | Access |
| --- | --- | --- |
| `create_presentation` | Starts a deck from a brief or web page URL. Runs asynchronously in the background. | Sign-in + Lumen plan |
| `get_presentation` | Shows deck build progress, check report, and preview image once ready. | Sign-in |
| `list_my_presentations` | Lists your decks, newest first. | Sign-in |
| `export_presentation` | Returns a temporary download link for PowerPoint (`.pptx`) or PDF. | Sign-in |
| `list_brands` | Lists configured brands available for deck styling. | Sign-in |
| `preview_presentation_edit` | Proposes slide edits from natural-language instructions without saving. | Sign-in + Lumen plan |
| `apply_presentation_edit` | Saves the slide changes approved from a preview. | Sign-in |

## Safe Edit Workflow

1. Ask your assistant to revise slides; it calls `preview_presentation_edit` to display proposed slide-level diffs.
2. Nothing is persisted until you approve and the assistant calls `apply_presentation_edit`.
3. `create_presentation` and `get_presentation` also return a direct workspace link to present in the browser or export HTML/slide images alongside PPTX and PDF.

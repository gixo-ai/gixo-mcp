# Gixo Lex MCP Server Reference

- **Product:** [Gixo Lex](https://gixo.ai/lex)
- **Official Registry Name:** `ai.gixo/lex`
- **Remote Endpoint:** `https://gixo.ai/mcp/lex`
- **Transport:** Streamable HTTP (`streamable-http`)
- **Authentication:** OAuth 2.1 (`check_contract` works without an account)
- **Official Setup Page:** [https://gixo.ai/docs/mcp/lex](https://gixo.ai/docs/mcp/lex)

> *Drafting assistance only. Not legal advice.*

## Overview

Gixo Lex is AI contract management software with built-in review checks. Through MCP, assistants run deterministic checks on contract text for clause coverage, defined terms, cross-references, execution readiness, and structure, save agreements to Lex, compare them against approved precedents, inspect lifecycle obligations, and export Word or PDF files.

## Tools

| Tool | Description | Access |
| --- | --- | --- |
| `check_contract` | Checks pasted contract text and reports issues found. Saves nothing. | No account needed |
| `save_contract` | Saves pasted contract text to Lex as an agreement. | Sign-in + Lex plan |
| `list_my_agreements` | Lists your saved agreements. | Sign-in + Lex plan |
| `get_contract_checks` | Shows the rule-based check report for a saved agreement. | Sign-in + Lex plan |
| `export_contract` | Returns a download link for a saved agreement (Word or PDF). | Sign-in |
| `export_contract_checks` | Returns a download link for the check report (Word or PDF). | Sign-in + Lex plan |
| `compare_to_precedent` | Compares a saved agreement against your approved precedents. | Sign-in + Lex plan |
| `get_agreement_lifecycle` | Shows Agreement Pack status, approval/execution readiness, and scheduled/overdue obligations. | Sign-in + Lex plan |

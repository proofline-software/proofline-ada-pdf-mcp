# Proofline ADA Title II PDF Accessibility MCP

[![Proofline ADA Title II PDF Accessibility MCP connector](https://glama.ai/mcp/connectors/io.github.proofline-software/proofline-ada-pdf/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.proofline-software/proofline-ada-pdf)
[![mcptry](https://mcptry.com/badge/io.github.proofline-software/proofline-ada-pdf)](https://mcptry.com/servers/io.github.proofline-software/proofline-ada-pdf)

Hosted Streamable HTTP Model Context Protocol (MCP) server for automated DOJ ADA Title II (WCAG 2.1 AA / PDF/UA) PDF accessibility inspection, single-page municipal link scanning, and DOJ 28 CFR §35.201(a) remediation triage.

- **MCP Endpoint (Streamable HTTP):** `https://mcp.prooflinesoftware.com/mcp`
- **Homepage & API Keys:** https://mcp.prooflinesoftware.com
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.proofline-software/proofline-ada-pdf
- **MCPTry Listing:** https://mcptry.com/servers/io.github.proofline-software/proofline-ada-pdf
- **Companion Apify Store Actor (Full-Domain Crawls):** https://apify.com/proofline_software/ada-pdf-accessibility-scanner
- **Companion HTML Converter:** https://title2.prooflinesoftware.com

## Tools

### `inspect_pdf_accessibility`
`{ url, maxBytes? }`

Bounded single-PDF inspection checking PDF catalog and structure markers including `/StructTreeRoot`, `/MarkInfo`, `/Lang`, `/Title`, `/AcroForm`, `/Font`, and image-only scans.

### `scan_page_pdfs`
`{ url, maxPdfs? }`

Crawls one public HTML page, extracts `.pdf` and CivicPlus/Revize/Granicus links, inspects up to 5 PDFs, and flags multi-page sites for full-domain Apify crawls.

### `triage_pdf_metadata`
`{ documents }`

Batch DOJ 28 CFR §35.201(a) classification (`compliant`, `likely_archive_exempt`, `convert_to_html`, `manual_remediation`) and USD remediation cost rollups.

## Quick-Connect (Claude Desktop / Cursor)

```json
{
  "mcpServers": {
    "proofline-ada-pdf": {
      "type": "http",
      "url": "https://mcp.prooflinesoftware.com/mcp",
      "headers": {
        "X-API-Key": "OPTIONAL_API_KEY"
      }
    }
  }
}
```

> **Note:** An API key is optional for initial evaluation. Omit the `headers` block or leave it out until you provision a paid key at https://mcp.prooflinesoftware.com.

## Companion Tools

- **Full-Site Domain Audits:** Run the [ADA Title II PDF Accessibility Scanner](https://apify.com/proofline_software/ada-pdf-accessibility-scanner) on Apify Store for multi-page municipal, university, and agency domain crawls.
- **PDF-to-Accessible-HTML Conversion:** Convert legacy PDFs into WCAG 2.1 AA compliant HTML at https://title2.prooflinesoftware.com.

## Pricing

- **Free Evaluation:** 10 `tools/call` requests/day per IP (no signup required)
- **Starter:** `$29/mo` (1,000 calls/mo)
- **Agency:** `$99/mo` (10,000 calls/mo)

## Support

For questions, enterprise plans, or support, contact **Proofline Software** at `support@prooflinesoftware.com`.

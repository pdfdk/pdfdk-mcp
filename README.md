# PDF.dk MCP server

PDF.dk gives an AI assistant a full PDF and print-production toolbox: 40+ tools for compressing, converting, OCR, outlining fonts, bleed, PDF/X, PDF/A and CAD to PDF.

This repository holds the connection details and documentation only. The server is hosted by PDF.dk; there is nothing to install or run.

- Server URL: `https://pdf.dk/api/mcp` (Streamable HTTP)
- Sign-in: OAuth with your PDF.dk account. No API keys.
- Official MCP registry name: `dk.pdf/pdfdk`
- Full guide: https://pdf.dk/en/mcp/ (Danish: https://pdf.dk/mcp/)

## Connect

**Grok Build (formerly Cursor)**: add this to `.cursor/mcp.json` in your project, or globally in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pdfdk": { "url": "https://pdf.dk/api/mcp" }
  }
}
```

**Claude**: add PDF.dk from the connector directory: https://claude.ai/directory/connectors/pdf-dk

**Claude Code**:

```
claude mcp add --transport http pdfdk https://pdf.dk/api/mcp
```

**VS Code**: add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "pdfdk": { "type": "http", "url": "https://pdf.dk/api/mcp" }
  }
}
```

**Other clients**: any client that supports remote MCP servers with OAuth can use the server URL above. Steps for ChatGPT, Grok, Gemini and Copilot Studio are in the full guide.

The client shows a PDF.dk sign-in the first time a tool is used.

## Tools

| Area | Tools |
|---|---|
| Optimise | compress, optimise for web, grayscale, repair, flatten, OCR, resize, clean up |
| Convert from PDF | Word, Excel, PowerPoint, JPG, PNG, text, images |
| Convert to PDF | images, HEIC, PowerPoint, EML, vector files (SVG, EPS, AI); image to vector |
| CAD | STEP, STL, DXF and DWG to PDF |
| Print production | outline fonts, embed fonts, bleed and crop marks, colour profiles, PDF/X, PDF/A, booklet, imposition, split spreads, cut optimiser, white-ink check, mirror |
| Edit and secure | split, rotate, page numbers, watermark, insert blank pages, duplicate pages, protect, unlock, remove metadata |

Each tool takes one file and returns a download link.

## Example prompts

- "Compress this PDF so it fits in an email."
- "Outline the fonts and add 3 mm bleed with crop marks."
- "Convert this file to PDF/X-4 for the print shop."
- "Turn this DWG drawing into a PDF."
- "Run OCR on this scan and give me the text."

## Quota

Jobs count against your own PDF.dk account: 20 files per 30-day cycle on a free account, unlimited on Pro.

## Privacy

- Files are processed on PDF.dk's servers in the Nordics.
- Download links are valid for 60 minutes.
- Files are deleted after download or within 24 hours.
- Privacy policy: https://pdf.dk/en/privacy-policy/

## Support

support@pdf.dk

PDF.DK, CVR 46927044

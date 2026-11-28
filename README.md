# BTC.com Museum skills

Give your AI assistant Bitcoin and blockchain history with sources.

The [BTC.com Museum](https://btc.com) is a free online museum of Bitcoin and blockchain history: exhibition halls, a library of primary sources, a glossary, an FAQ and a guided reading of the whitepaper. This repository packages it for AI agents:

- **`bitcoin-history` skill**: tells your agent to look up history questions in the museum, fetch the full item, and answer with the museum page link and primary sources.
- **Read-only MCP server** at `https://btc.com/api/mcp` (Streamable HTTP, no sign-in, no API key), with `search` and `fetch` tools.

The skill works even without the MCP server: agents that can run shell commands call the endpoint directly, and others read the website.

## Install

**Any agent (Claude Code, Codex, Cursor, OpenCode and others), via the skills CLI**

```bash
npx skills add ransetid/btc-museum-skills
```

**Claude Code plugin (skill + MCP server together)**

```
/plugin marketplace add ransetid/btc-museum-skills
/plugin install btc-museum@btc-museum
```

**Claude.ai / Claude desktop**

Download `bitcoin-history.zip` from the Releases page and upload it under Customize → Skills. To add the MCP server: Settings → Connectors → Add custom connector → `https://btc.com/api/mcp`.

**MCP only**

```bash
claude mcp add --transport http btc-museum https://btc.com/api/mcp
```

Setup for other clients: https://btc.com/en/mcp · Technical reference: https://btc.com/en/mcp/docs

## Try it

- When was Bitcoin Pizza Day, and what did the 10,000 BTC buy?
- Why did Bitcoin split by accident in 2013?
- Was Hal Finney Satoshi Nakamoto?
- Why did Mt. Gox collapse?

## What it does not do

No live prices, price predictions or investment advice. The museum covers history only.

## Feedback

Corrections and suggestions: editorialoffice@btc.com

## License

The skill files in this repository are MIT-licensed. Museum content is subject to the terms at https://btc.com.

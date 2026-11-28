# bitcoin-history skill

Give your AI assistant Bitcoin and blockchain history with sources.

This skill grounds answers in the [BTC.com Museum](https://btc.com/?utm_source=github&utm_medium=referral), a free online museum of Bitcoin and blockchain history with exhibition halls, a library of primary sources, a glossary, an FAQ and a guided reading of the whitepaper. The museum publishes a free, read-only MCP endpoint; this repository packages a skill around it:

- **`bitcoin-history` skill**: tells your agent to look up history questions in the museum, fetch the full item, and answer with the museum page link and primary sources.
- **The museum's public MCP endpoint** at `https://btc.com/api/mcp` (Streamable HTTP, no sign-in, no API key), with `search` and `fetch` tools.

The skill works even without the MCP server: agents that can run shell commands call the endpoint directly, and others read the website.

## Install

**Any agent (Claude Code, Codex, Cursor, OpenCode and others), via the skills CLI**

```bash
npx skills add ransetid/bitcoin-history-skill
```

**Claude Code plugin (skill + MCP server together)**

```
/plugin marketplace add ransetid/bitcoin-history-skill
/plugin install bitcoin-history@bitcoin-history
```

**Claude.ai / Claude desktop**

Download `bitcoin-history.zip` from the Releases page and upload it under Customize → Skills. To add the MCP server: Settings → Connectors → Add custom connector → `https://btc.com/api/mcp`.

**MCP only**

```bash
claude mcp add --transport http btc-museum https://btc.com/api/mcp
```

Setup for other clients: [btc.com/en/mcp](https://btc.com/en/mcp?utm_source=github&utm_medium=referral) · Technical reference: [btc.com/en/mcp/docs](https://btc.com/en/mcp/docs?utm_source=github&utm_medium=referral)

## Try it

- When was Bitcoin Pizza Day, and what did the 10,000 BTC buy?
- Why did Bitcoin split by accident in 2013?
- Was Hal Finney Satoshi Nakamoto?
- Why did Mt. Gox collapse?

## What it does not do

No live prices, price predictions or investment advice. The museum covers history only.

## Feedback

Issues and pull requests for the skill are welcome here. For errors in museum content, use the contact details on [btc.com](https://btc.com/?utm_source=github&utm_medium=referral).

## License

The skill files in this repository are MIT-licensed. Museum content belongs to the BTC.com Museum and is subject to the terms at [btc.com](https://btc.com/?utm_source=github&utm_medium=referral).

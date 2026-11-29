# Bitcoin history skills

Give your AI assistant Bitcoin and blockchain history with sources.

These skills ground answers in the [BTC.com Museum](https://btc.com/?utm_source=github&utm_medium=referral), a free online museum of Bitcoin and blockchain history with exhibition halls, a library of primary sources, a glossary, an FAQ and a guided reading of the whitepaper. The museum publishes a free, read-only MCP endpoint at `https://btc.com/api/mcp` (Streamable HTTP, no sign-in, no API key) with `search` and `fetch` tools; this repository packages four skills around it:

| Skill | Use it for |
|---|---|
| `bitcoin-history` | Questions about Bitcoin and blockchain history: events, people, forks, hacks, halvings |
| `bitcoin-whitepaper` | Explaining the Bitcoin whitepaper section by section |
| `crypto-history-fact-check` | Checking dates, amounts and names about crypto history in a draft or answer |
| `bitcoin-glossary` | Plain-language definitions of Bitcoin terms |

Each one looks things up in the museum, fetches the full item, and answers with the museum page link and primary sources. They work even without the MCP server: agents that can run shell commands call the endpoint directly, and others read the website.

## Install

**Any agent (Claude Code, Codex, Cursor, OpenCode and others), via the skills CLI**

```bash
npx skills add ransetid/bitcoin-history-skill            # all four
npx skills add ransetid/bitcoin-history-skill --skill bitcoin-glossary   # just one
```

**Claude Code plugin (skills + MCP server together)**

```
/plugin marketplace add ransetid/bitcoin-history-skill
/plugin install bitcoin-history@bitcoin-history
```

**Claude.ai / Claude desktop**

Download the zip for each skill you want (`bitcoin-history.zip`, `bitcoin-whitepaper.zip`, `crypto-history-fact-check.zip`, `bitcoin-glossary.zip`) from the [Releases page](https://github.com/ransetid/bitcoin-history-skill/releases/latest) and upload it under Customize → Skills. To add the MCP server: Settings → Connectors → Add custom connector → `https://btc.com/api/mcp`.

**MCP only**

```bash
claude mcp add --transport http btc-museum https://btc.com/api/mcp
```

Setup for other clients: [btc.com/en/mcp](https://btc.com/en/mcp?utm_source=github&utm_medium=referral) · Technical reference: [btc.com/en/mcp/docs](https://btc.com/en/mcp/docs?utm_source=github&utm_medium=referral)

## Try it

- When was Bitcoin Pizza Day, and what did the 10,000 BTC buy?
- Explain section 6 of the Bitcoin whitepaper.
- Fact-check: "Mt. Gox collapsed in 2016."
- What is proof-of-work?

## What they do not do

No live prices, price predictions or investment advice. The museum covers history only.

## Feedback

Issues and pull requests for the skills are welcome here. For errors in museum content, use the contact details on [btc.com](https://btc.com/?utm_source=github&utm_medium=referral).

## License

The skill files in this repository are MIT-licensed. Museum content belongs to the BTC.com Museum and is subject to the terms at [btc.com](https://btc.com/?utm_source=github&utm_medium=referral).

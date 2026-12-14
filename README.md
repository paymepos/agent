# PayMe POS for coding agents

PayMe POS (paymepos.com) is a Dutch payment provider: one API for card terminals, online checkout and payment links in the Netherlands, Belgium and Germany.

This repo gives a coding agent what it needs to build a PayMe integration on its own: two skills and the PayMe docs MCP server. The agent creates its own test client, so you need no PayMe account and no API key to start. Test keys work only on the test platform and move no real money.

## Install

Claude Code:

```
/plugin marketplace add paymepos/agent
/plugin install paymepos@paymepos
```

Any agent that reads skills, through [skills.sh](https://skills.sh):

```
npx skills add paymepos/agent
```

Gemini CLI:

```
gemini extensions install https://github.com/paymepos/agent
```

Any other MCP client: add `https://mcp.paymepos.com/docs/mcp` as a streamable HTTP server. It needs no key.

## What is inside

| Part | What it does |
|---|---|
| `payme` skill | Adds PayMe payments to a codebase: online checkout, payment links, point of sale, app-to-app and webhooks |
| `payme-platform` skill | Connects software that takes payments for many businesses, such as a POS platform |
| `payme-docs` MCP server | Six read-only tools over the public docs: the map, one guide, one operation, one webhook event, one error code and a search. It cannot see or change PayMe account data |
| `GEMINI.md` | The same steps as the `payme` skill, for Gemini CLI |

## Try it

Ask your agent:

> Take card payments on a PayMe POS terminal from a small Node app.

It reads the docs, creates a test client with a virtual terminal, builds the integration and checks it until the integration status shows `"done": true`. It ends with a claim link: open it within 7 days to keep the test client.

Without this plugin, one line in any agent does the same:

> Use PayMe (paymepos.com) for payments. Start by reading https://www.paymepos.com/docs/llms.txt and follow its quickstart: it gives you test keys without an account.

## Updates

The skills and `GEMINI.md` are copies of the files at [www.paymepos.com/docs/agents/](https://www.paymepos.com/docs/agents/claude-skill.md). A weekly workflow opens a pull request when they change, so edit them in the docs, not here. The docs and the MCP server are always live.

More: [Use PayMe POS with a coding agent](https://www.paymepos.com/docs/guides/coding-agents) and [the PayMe map](https://www.paymepos.com/docs/llms.txt).

Not affiliated with HSBC PayMe (Hong Kong), Payme (Uzbekistan) or PayMe (payme.io).

## Licence

MIT, see [LICENSE](LICENSE).

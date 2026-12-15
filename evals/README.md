# Evals

Suites for `claude plugin eval`. Each case starts in an empty folder.

## pos-terminal-empty-folder

Asks "Take card payments on a PayMe POS terminal from a small Node app." It passes when the agent creates its own test keys (`PAYME_TEST_POS_KEY` in `.env`) and the integration status shows the `point-of-sale-payments` recipe with `"done": true`.

The case talks to the real test platform and the real docs MCP server, so grant the tools and domains on the command line:

```
claude plugin eval . --mocks off \
  --allow-tools Bash Write Edit \
  "WebFetch(domain:www.paymepos.com)" \
  "WebFetch(domain:api.paymepos.dev)" \
  "WebFetch(domain:registry.npmjs.org)" \
  "mcp__plugin_paymepos_payme-docs__*"
```

Add `--ablation none` to skip the run without the plugin. Every run creates a test client on the test platform; unclaimed test clients are deleted after 7 days. Bash runs in Claude Code's OS sandbox: on Linux it needs `bubblewrap` and `socat`. Each run gets a temporary HOME, so a version-manager shim for `node` (asdf, nvm) fails there: put the real Node `bin` directory first on `PATH`. If Bash reports a read-only file system, set `TMPDIR` to a directory outside `/tmp`.

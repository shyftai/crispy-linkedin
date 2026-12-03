# Installing Crispy for LinkedIn

Crispy is a hosted LinkedIn API and MCP server at https://crispy.sh/api/mcp (Streamable HTTP, OAuth 2.1). Nothing runs locally and there is no browser extension.

## Free standalone skills (no Crispy account needed)

Install all 12 skills into any Agent Skills harness (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, Copilot CLI):

```bash
npx skills add shyftai/crispy-linkedin
```

Five skills work completely offline with no account or MCP connection:
- `linkedin-safety-limits`: warm-up schedules, daily and weekly volume checks, and restriction prevention.
- `linkedin-outreach-copy`: write and review LinkedIn connection notes, first DMs, and follow-ups.
- `linkedin-post-writer`: draft, edit, and sharpen LinkedIn posts from rough notes or updates.
- `linkedin-inbox-triage`: prioritize LinkedIn messages by intent and draft concise replies.
- `linkedin-comment-drafter`: draft thoughtful, peer-level LinkedIn comments and comment replies.

## Full plugin (skills + hosted MCP server)

| Host | Install |
|---|---|
| Claude Code | `/plugin install crispy-linkedin --marketplace shyftai/crispy-linkedin` then `/mcp` |
| Cursor | Settings -> Plugins -> paste `https://github.com/shyftai/crispy-linkedin` |
| OpenAI Codex | `codex plugin marketplace add shyftai/crispy-linkedin` then `codex plugin add crispy-linkedin@crispy-linkedin` and `codex mcp login crispy` |
| Gemini CLI | `gemini extensions install https://github.com/shyftai/crispy-linkedin` then `/mcp auth crispy` |
| Antigravity | Customizations -> Plugins -> Install from URL -> `https://github.com/shyftai/crispy-linkedin` |
| Copilot CLI | `copilot plugin marketplace add shyftai/crispy-linkedin` then `copilot plugin install crispy-linkedin@crispy-linkedin` |

## MCP clients that take a JSON config (Claude, ChatGPT, Cline, Windsurf, n8n)

Preferred authentication is OAuth on the remote server (no API key to copy or store):

```json
{
  "mcpServers": {
    "crispy": {
      "type": "http",
      "url": "https://crispy.sh/api/mcp"
    }
  }
}
```

For unattended or scheduled workflows, create a key at https://crispy.sh/dashboard/api-keys, set `CRISPY_API_KEY` in your environment, and pass `Authorization: Bearer ${CRISPY_API_KEY}` by variable reference only. Never paste or commit literal keys.

Live pricing and documentation:
- Pricing: https://crispy.sh/pricing
- Tool catalog: https://crispy.sh/llms.txt
- Setup docs: https://crispy.sh/docs

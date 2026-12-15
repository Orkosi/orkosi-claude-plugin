# Orkosi plugin for Claude Code

A [Claude Code](https://code.claude.com) plugin that connects Claude to [Orkosi](https://orkosi.com), the platform that plans, builds, tests, deploys and hosts a product from plain-language tasks.

What it adds:

- The Orkosi MCP server (`https://orkosi.com/api/v1/public/mcp`, Streamable HTTP, sign-in with OAuth), declared in `.mcp.json`.
- The skill `/orkosi:products` ([`skills/products/SKILL.md`](skills/products/SKILL.md)): a short guide that tells Claude how to plan work, create products and tasks, follow them, and ask you before anything that publishes or spends.

This repository is also its own marketplace (`.claude-plugin/marketplace.json`), so it installs with two commands.

## Install

Inside Claude Code:

```text
/plugin marketplace add Orkosi/orkosi-claude-plugin
/plugin install orkosi@orkosi
```

Or from your shell:

```bash
claude plugin marketplace add Orkosi/orkosi-claude-plugin
claude plugin install orkosi@orkosi
```

Update later with `claude plugin update orkosi@orkosi`; remove with `claude plugin uninstall orkosi@orkosi`.

## Sign in

Type `/mcp` in Claude Code, pick the Orkosi server (listed as `plugin:orkosi:orkosi`) and sign in: the browser opens the Orkosi sign-in, and you choose **Approve**. You need an Orkosi account; create one at [orkosi.com](https://orkosi.com).

The plugin carries no key and asks for none. To use an API key instead of the sign-in (scripts, CI), skip the plugin and add the server yourself with a key created in the Orkosi app under **Integrations, API**:

```bash
claude mcp add --transport http orkosi https://orkosi.com/api/v1/public/mcp \
  --header "Authorization: Bearer $ORKOSI_API_KEY"
```

## What Claude can then do

Ask in plain words, or start with `/orkosi:products`:

- "List my Orkosi products."
- "Create a task on my notes app to add a contact page."
- "What is my newest task doing?"
- "Approve the task that is waiting, then give me its report."
- "How many credits do I have left?"

Claude can create and follow products and tasks, answer or approve what a task waits on, read reports, costs and credits, and run the free tools. A connection approved with workspace access can also read deployments, logs, analytics, social posts, ads and e-mail. Anything that publishes, spends or deletes is proposed first: Claude shows you exactly what would happen and acts only after you say yes. Creating a product or a task is real, and tasks spend credits when they run.

Sign-in, API keys, billing and team members stay in the Orkosi app.

## The skill on its own

The plugin's skill is deliberately short and points Claude at the playbook the server itself carries. The full skill, with every tool listed and a REST script for use without the connector, is a separate repository: [Orkosi/orkosi-skill](https://github.com/Orkosi/orkosi-skill).

## Links

- All assistants and packages: https://orkosi.com/build-with
- Documentation: https://orkosi.com/docs/ai-agents
- Support: https://orkosi.com/support
- Privacy: https://orkosi.com/privacy

## License

MIT. See [LICENSE](LICENSE).

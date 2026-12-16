# Orkosi plugin for Claude Code

A [Claude Code](https://code.claude.com) plugin that connects Claude to [Orkosi](https://orkosi.com), the platform that plans, builds, tests, deploys and hosts a product from plain-language tasks.

## What it adds

- The Orkosi MCP server (`https://orkosi.com/api/v1/public/mcp/claude`, Streamable HTTP, sign-in with OAuth). It is the address of Orkosi's listing in Claude's connector directory, with the same tools.
- The skill named products: a short guide that tells Claude how to plan work, create products and tasks, follow them, and show you a change that publishes, sends or deploys before it is made.

The plugin is those two things and nothing else. It runs nothing on your machine and reads none of your files, and its skill takes no instructions from anywhere else. The only thing that leaves your machine is what Claude sends to the Orkosi server above when it calls one of its tools, after you have signed in and approved the connection.

## Adding it and signing in

How to add the plugin to Claude Code is in the [Orkosi documentation](https://orkosi.com/docs/ai-agents#claude).

Signing in opens the Orkosi sign-in in your browser, where you choose **Approve**. You need an Orkosi account; create one at [orkosi.com](https://orkosi.com). The plugin carries no key and asks for none.

## What Claude can then do

Ask in plain words:

- "List my Orkosi products."
- "Create a task on my notes app to add a contact page."
- "What is my newest task doing?"
- "Approve the task that is waiting, then give me its report."
- "How many credits do I have left?"

Claude can create and follow products and tasks, answer or approve what a task waits on, read reports, costs and credits, and run the free tools. A connection approved with workspace access can also read deployments, logs, analytics, social posts, ads and e-mail. Publishing, scheduling, sending, deploying, ad changes and changes to a task are proposed first: Claude shows you exactly what would happen and acts only after you say yes. Creating a product or a task, and answering or approving what a task waits on, start at once and use the credits of your workspace. Renaming, pausing or archiving a product and saving a private blog draft also take effect at once.

Sign-in, API keys, billing and team members stay in the Orkosi app.

## The skill on its own

The plugin's skill is deliberately short and complete in itself. The full skill, with every tool listed, is a separate repository: [Orkosi/orkosi-skill](https://github.com/Orkosi/orkosi-skill).

## Links

- All assistants and packages: https://orkosi.com/build-with
- Documentation: https://orkosi.com/docs/ai-agents
- Support: https://orkosi.com/support
- Privacy: https://orkosi.com/privacy

## License

MIT.

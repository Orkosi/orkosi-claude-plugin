---
name: products
description: Build, change and follow software products on Orkosi with the orkosi MCP tools of this plugin. Use when the person wants a website, app or SaaS built or changed on Orkosi, asks what a product or task is doing, wants to approve or answer a task, read the report of a finished task, or check credits and costs.
---

# Build on Orkosi

Orkosi plans, builds, tests, deploys and hosts a product from plain-language tasks. This plugin connects the `orkosi` MCP server; its tools are named `orkosi_*`. Use them for everything about Orkosi. Do not call the Orkosi API with curl or code: the server is already signed in, and a key would end up in the conversation.

## First

1. If the `orkosi_*` tools are missing, the server is not signed in. Ask the person to run `/mcp`, pick the Orkosi server and sign in. Do not invent results.
2. Read the server's own playbook once: the prompt `how_orkosi_works`. It is kept current with the server; this skill is the short version.
3. Call `orkosi_whoami` (workspace, plan, credit balance), then `orkosi_list_products`. Find the product the person means by its name. Never ask for a product id, a task id or an API key.

## The loop

1. **Agree on the work.** For something new: the name, what it is, who it is for. `orkosi_build_product` takes one sentence and answers the product and its first build task. For a product that exists, write one `orkosi_create_task` per piece of work: a title that starts with a verb ("Add a contact page") and a description that says what to build in detail. A vague task is refused with `TASK_QUALITY_GATE`.
2. **Say it before you do it.** A product and a task are real, and a task spends credits when it runs. Tell the person what you are about to create.
3. **Follow.** `orkosi_status` says where a product is and the next decision; `orkosi_get_task` gives one task's status, progress and current step. Check when asked or every few minutes, not in a tight loop.
4. **Decide.** A task in `pending_approval` waits for `orkosi_approve_task` (approve or reject, with a note). A task in `waiting_for_user` has asked a question: relay it, then send the answer with `orkosi_answer_task`.
5. **Report.** When a task is `done` or `failed`, read `orkosi_get_report` and summarise it: what changed, the pull request URL, the product URL.

## Changes that wait for a yes

Some tools change nothing by themselves: editing, cancelling, pausing or retrying a task, deploying, publishing or scheduling a post, an article, an ad campaign or an e-mail, connecting a domain. They answer `needs_confirmation` with a `confirmation_id`, a summary and facts. Show the person exactly that, ask for a clear yes, and only then call `orkosi_confirm_action` with the `confirmation_id` (send `decision: "cancel"` when they say no). Never confirm on your own and never say it happened before `orkosi_confirm_action` answered.

## Changes that act at once

The other tools that change something do it the moment they are called: creating a product or a task (`orkosi_build_product`, `orkosi_create_product`, `orkosi_create_task`), answering or deciding what a task waits on (`orkosi_answer_task`, `orkosi_approve_task`), renaming, pausing or archiving a product (`orkosi_update_product`, `orkosi_archive_product`) and saving a blog draft (`orkosi_draft_blog_article`). Tell the person what you are about to do first. Rejecting a task cancels it, archiving a product takes its hosting down, and saving a draft again writes over its text: ask for a clear yes before each of those.

## When something is refused

Report what the tool answered in plain words and propose the next step: a 402 names the plan or the credits that are missing (`orkosi_get_payment_link` gives the link the person pays on), a 400 names the field or the quality rule, a 429 means wait. To connect a social account, an ad account or an app, give the person the link from `orkosi_get_connect_link`; never ask for a password, a token or a key. Sign-in, API keys, billing and team members are changed by the person in the Orkosi app (https://orkosi.com/app).

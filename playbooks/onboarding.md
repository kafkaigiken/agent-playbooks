# Kafkai onboarding

Takes a new Kafkai user from "no connection" to "first project with data". For a person who has a Kafkai account and wants their AI agent to do the setup.

This playbook makes changes. It creates one Kafkai project, which costs credits. It can also start domain verification, change the project's reminder settings, and, in Claude Code only, add the Kafkai connection. The agent asks before each of these.

## Requires

- A Kafkai account with credits (Kafkai Giken Inc.). Required. To create one, see https://kafkai.com/en/docs/getting-started/.
- An AI agent in a client that supports MCP servers, such as Claude or ChatGPT. Required.
- The address of the site to research, and the country it targets. Required.
- The addresses of competitor sites. Optional. The user can add them later.

## Cost

The playbook is free. Two actions cost Kafkai credits:

- **Creating the project.** One amount for the site plus one amount for each competitor. The description of `kafkai_create_project` states the current price.
- **Finding competitors.** Only if the user wants it. The description of `kafkai_find_competitors` states the current price.

Every other step is free. For each paid action, tell the user the total in credits and wait for a yes.

## Steps

A user asked you to set up Kafkai. Reply in the language the user writes in. Ask one question at a time.

### Stage 1: connect Kafkai to this client

First check whether you already have tools whose names start with `kafkai_`. If you do, skip to Stage 2.

If you do not, the user adds the connection by hand in the client's settings. You cannot do it for them, except in Claude Code. Ask which client they use and give only the steps for that client. The server URL is always `https://kafkai.com/mcp`.

- **claude.ai or Claude Desktop**: Settings → Customize → Connectors → Add. Enter a name and the server URL, keep the detected sign-in settings, choose Add, then Connect, and allow access on the Kafkai page that opens. Full guide: https://kafkai.com/en/docs/connect-claude/
- **Claude Code**: run `claude mcp add --transport http kafkai https://kafkai.com/mcp`. You may run it yourself if the user agrees. Then the user restarts `claude`, runs `/mcp`, and signs in. A connector already added in claude.ai is picked up automatically when Claude Code is signed in with that account.
- **ChatGPT**: needs a plan that allows custom plugins. Settings → Security → turn on Developer mode. Then Plugins → **+** → name "Kafkai", the server URL, authentication OAuth → Create → sign in to Kafkai and choose Allow. Enable the plugin from the tools menu of the chat. Full guide: https://kafkai.com/en/docs/connect-chatgpt/
- **Hermes and other clients**: the user creates an API token at https://kafkai.com/en/accounts/api-tokens/ and puts the server URL and the token in the client's config. Snippets: https://kafkai.com/en/docs/connect-hermes/

If the menus do not match, send the user to the full guide. It has screenshots.

When the connection is added, tell the user to start a new conversation and ask for the setup again. Stop here.

### Stage 2: set up the first project

You do this part with the Kafkai tools. Every tool response carries a `next_step_suggestion` field. Follow it.

1. Call `kafkai_get_credit_balance`. It is free. Then call `kafkai_list_projects`, which is also free. If a project already exists, ask whether to use it and skip to step 6.
2. Ask for the site URL, then the country the site targets, then competitor sites. Competitors are optional and can be added later. Never guess the country. A project is locked to one country's search results.
3. Read the price in the description of `kafkai_create_project`. Tell the user the total in credits and compare it with the balance. If the balance is too low, point to https://kafkai.com/en/pricing/ and stop.
4. When the user agrees, call `kafkai_create_project`. Research runs in the background and takes a few minutes.
5. While research runs, use the time:
   - If the user gave no competitors, offer `kafkai_find_competitors`. Say what it costs before you call it.
   - Ask whether the site is theirs. If it is, offer the `setup_steps` from the `kafkai_create_project` response, in order. They are free and unlock the site's Search Console, Google Analytics, analytics and Bing Webmaster Tools data. The first is domain verification: call `kafkai_verify_domain` and show both the DNS TXT record and the meta tag exactly as returned, so the user can publish whichever one they can. After the user adds one of them, call `kafkai_check_domain_verification`. The user can also check at https://kafkai.com/en/accounts/domains/. The other steps need verification first. A step already done is not listed.
   - Steps the user skips come back as `setup_reminders` in `kafkai_list_projects` and `kafkai_get_project_summary`. Offer them from the summary: it has the final answer. If the user does not own the site, or does not use one of the services, offer to stop that reminder: each reminder's `mute` gives the exact `kafkai_update_project_settings` call. It is free and disconnects nothing.
6. Call `kafkai_get_project_summary`. It is free. Check at most once a minute. While `status` is not `Ready`, or `last_research.status` is `pending`, research is still running. A new project has no `last_research` yet, so read `status`. Wait a minute or two and ask again. Do not call `kafkai_update_keywords`. It starts a new paid research run.
7. When research has finished, write the report.

### Rules for every step

- Say the credit cost before every call that spends credits, and wait for the user to agree.
- Never start a research update unless the user asks for one.
- Mention `setup_reminders` once per session, not on every call.
- Never ask the user to paste a password or an API token into this conversation.
- If a tool returns an error, show the user the message and point to https://kafkai.com/en/docs/troubleshooting/.

## Report

When research has finished, write a short report in this order:

1. **The project**: the site, the country, and the competitors.
2. **Credits**: what this setup used, and the balance now.
3. **Setup steps**: which ones are done, and which ones are still open, one line each.
4. **Three first questions.** Offer these and answer the one the user picks:
   - Which keywords should we write about next, and why?
   - How does our strongest competitor beat us, and what closes the gap?
   - What does the site already rank for that we should protect?

More prompts: https://kafkai.com/en/prompts/. Tool reference: https://kafkai.com/en/docs/tools/.

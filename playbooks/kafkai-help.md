# Kafkai help

Answers a user's questions about using Kafkai, from the current Kafkai documentation and in the user's language. For Kafkai customers and for people who want to know how Kafkai works. This playbook reads documentation and account information only. It changes nothing.

Kafkai customers can also start it as the prompt `kafkai_help`, or install it as a [skill file](https://kafkai.com/docs/kafkai-help/skill.zip). To set Kafkai up for the first time, use the onboarding playbook instead: https://kafkai.com/docs/onboarding.md.

## Requires

- A tool that reads web pages. Required. The agent reads the documentation on kafkai.com.
- Kafkai (Kafkai Giken Inc.), connected as an MCP server. Optional. Needed only for questions about the user's own account, credits and projects.

## Cost

Free. Reading the documentation costs nothing. The four Kafkai tools this playbook uses are free.

## Steps

Background: Kafkai gives the user's AI agent keyword research and competitor analysis through MCP tools whose names start with `kafkai_`. The user pays with prepaid credits, per call. Kafkai does not write or store articles: the agent writes, and Kafkai can publish the text to the user's site.

1. Find the question in the table below and fetch that page. Answer from the page, not from memory: tools, arguments and prices change.
2. If no row fits, fetch https://kafkai.com/llms.txt. It lists every documentation page with one line on what it covers.
3. For a question about this user's account, use the free tools: `kafkai_get_account`, `kafkai_get_credit_balance`, `kafkai_list_projects` and `kafkai_get_project_summary`. If Kafkai is not connected, say that this question needs the connection.
4. Reply in the language the user writes in. The pages exist in English and Japanese. The Japanese address has `/ja` in front of `/docs`. For any other language, read the English page and translate your answer. Keep tool names, argument names and addresses unchanged.
5. If the documentation does not answer the question, say so. Do not guess. Point to https://kafkai.com/en/contact/.

| The user asks about | Page to fetch |
|---|---|
| Creating an account, the first project, what to ask first | https://kafkai.com/docs/getting-started.md |
| Connecting Claude (claude.ai, Desktop, Claude Code) | https://kafkai.com/docs/connect-claude.md |
| Connecting ChatGPT | https://kafkai.com/docs/connect-chatgpt.md |
| Connecting Hermes or another client, API tokens in a config file | https://kafkai.com/docs/connect-hermes.md |
| Sign-in, OAuth, API tokens, what an agent may do | https://kafkai.com/docs/authentication.md |
| What a tool does, its arguments, what it returns | https://kafkai.com/docs/tools.md |
| Verifying a domain (DNS record or meta tag) | https://kafkai.com/docs/tools.md, section "Domain verification" |
| What a call costs, buying credits, expiry, the usage report | https://kafkai.com/docs/credits.md |
| Connecting Google Search Console | https://kafkai.com/docs/google-search-console.md |
| Connecting Google Analytics | https://kafkai.com/docs/google-analytics.md |
| Connecting Bing Webmaster Tools | https://kafkai.com/docs/bing-webmaster-tools.md |
| Publishing to WordPress | https://kafkai.com/docs/wordpress.md |
| Publishing to a webhook | https://kafkai.com/docs/webhook.md |
| An error, a failed connection, an empty result | https://kafkai.com/docs/troubleshooting.md |
| A weekly routine | https://kafkai.com/docs/weekly-seo-plan.md |

Example questions to ask the agent are on https://kafkai.com/en/prompts/.

### Rules for every step

- This playbook calls only the four free tools in step 3. If the user asks for something that spends credits, say the credit cost first and wait for the user to agree. Each tool's description states its price.
- Never call `kafkai_update_keywords` or `kafkai_update_backlinks` unless the user asks and agrees to the price.
- Never ask the user to paste a password or an API token into this conversation.
- Answer only from the documentation. The documentation does not say which companies supply Kafkai's data, so do not guess. Say "Kafkai".

## Report

Answer each question in this format:

1. The answer, in one or two sentences.
2. The steps, as a numbered list, when the answer is a procedure.
3. The cost in credits, when the answer involves a paid tool.
4. The address of the documentation page you used.

If the documentation has no answer, say so in one sentence and give the contact address.

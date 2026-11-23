# Agent Playbooks

Open playbooks for AI agents. A playbook is a Markdown file that tells an agent which steps to run, in which order, and what to report at the end.

You do not need to learn a playbook. Your agent reads it. You get the report.

Anyone can use these playbooks, and anyone can add one. See [Contribute a playbook](#contribute-a-playbook).

## What a playbook is

A playbook is a routine written for an agent, not for a person. It answers four questions:

- What does the agent need before it starts?
- Which steps does the agent run, and in which order?
- What does each step cost, if a step uses a paid tool?
- What does the report look like?

A playbook is plain Markdown. It works in any agent that can read a web address, such as Claude or ChatGPT.

Playbooks in this repository cover topics such as competitor analysis, search, and market research. A playbook on another topic is welcome when it follows the rules on this page.

## Run a playbook

1. Open the playbook file in the `playbooks/` directory.
1. Read the **Requires** section. Connect the tools that the playbook names.
1. Paste one line into your agent. Replace `PLAYBOOK_NAME` with the name of the file:

   ```text
   Read https://raw.githubusercontent.com/kafkaigiken/agent-playbooks/main/playbooks/PLAYBOOK_NAME.md and run it.
   ```

1. Answer the questions that the agent asks. If the playbook uses a paid tool, the agent tells you the cost and waits for your yes.

To change a run, add your change to the same message. For example: "Skip step 3" or "Write the report as an email."

## Repository layout

```text
playbooks/
  PLAYBOOK_NAME.md       The playbook, in English.
  PLAYBOOK_NAME.ja.md    Optional translation. The suffix is the language code.
LICENSE
README.md
```

Use lowercase letters and hyphens in a file name, for example `weekly-competitor-check.md`.

## Playbook format

Every playbook has these sections, in this order:

| Section | Content |
|---|---|
| Title | A level 1 heading with the name of the playbook. |
| Summary | One or two sentences: what the playbook does and who it is for. |
| Requires | The tools, connections, and data the agent needs. Write "Nothing" when the playbook needs none. |
| Cost | What the run costs when it uses a paid tool. Write "Free" when it costs nothing. |
| Steps | Numbered steps. Each step names the tool to call, what to read from the result, and when to skip the step. |
| Report | The exact format of the final report. |

A minimal example:

```markdown
# Weekly competitor check

Compares your site with two competitors and reports what changed this week.

## Requires

- A connection to a keyword data tool.
- The addresses of your site and two competitors.

## Cost

About 20 credits of the keyword data tool. Tell the user the cost and wait for a yes.

## Steps

1. Ask the user for the three addresses.
2. Read the ranking changes for each site. If a site has no data, skip it and say so.
3. Compare the results.

## Report

1. Three actions for this week, most important first.
2. What changed, with the number that supports each point.
3. Steps you skipped, and why.
```

## Rules for every playbook

A playbook in this repository follows these rules:

- **State what the playbook needs.** The Requires section names every tool and connection. A reader must know before the run whether the playbook works for them.
- **Ask before spending.** When a step costs money or credits, the agent states the cost first and starts only after the user says yes.
- **Read first, change nothing.** A playbook reads data and writes a report. It does not publish, delete, or change anything unless the user asks for that in the conversation.
- **Skip, do not stop.** When a tool or a data source is missing, the agent skips that step, says how to turn it on, and runs the other steps.
- **Fixed report format.** The same playbook gives a report in the same format every run, so the user can compare one run with the next.
- **No secrets.** A playbook holds no API keys, passwords, tokens, or personal data.
- **Plain language.** Short sentences. One instruction per step.

## Contribute a playbook

1. Fork this repository.
1. Add your playbook to the `playbooks/` directory. Follow the [playbook format](#playbook-format) and the [rules](#rules-for-every-playbook).
1. Run the playbook in at least one agent. Check that the agent follows the steps and writes the report in the format you set.
1. Open a pull request. In the description, name the agent you tested with and the tools the playbook needs.

A playbook can need a product, free or paid, from any company. The Requires section must say so. A playbook that only promotes a product and gives the user no result is not accepted.

To fix or improve an existing playbook, open a pull request with the change and one sentence that explains why.

To report a problem, open an issue. Include the name of the playbook, the agent you used, and what the agent did.

By sending a pull request, you agree that your contribution is licensed under the license of this repository.

## License

The content of this repository is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See the [LICENSE](LICENSE) file.

You can copy, change, and share a playbook, also for commercial use. You must give credit, link to the license, and say whether you changed the playbook.

Suggested credit: "Agent Playbooks contributors, https://github.com/kafkaigiken/agent-playbooks, CC BY 4.0".

## Maintainer

[Kafkai Giken Inc.](https://kafkai.com/) maintains this repository.

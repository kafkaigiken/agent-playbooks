# Agent Playbooks

Open playbooks for AI agents. A playbook is a Markdown file that tells an agent which steps to run, in which order, and what to report at the end.

You do not need to learn a playbook. Your agent reads it. You get the report.

Anyone can use these playbooks, and anyone can add one. See [Contribute a playbook](#contribute-a-playbook).

> **Warning:** The playbooks are provided "as is", with no warranty and no guarantee. An agent runs on a large language model (LLM), and an LLM is non-deterministic: the same instructions can give a different result on each run. Results also vary with the LLM that you use. So a playbook might not do what it says it does. You use a playbook at your own risk. See [No warranty](#no-warranty).

## What a playbook is

A playbook is a routine written for an agent, not for a person. It answers four questions:

- What does the agent need before it starts?
- Which steps does the agent run, and in which order?
- What does each step cost, if a step uses a paid tool?
- What does the report look like?

A playbook is plain Markdown. It works in any agent that can read a web address, such as Claude or ChatGPT.

Playbooks in this repository cover topics such as competitor analysis, search, content planning, and market research. A playbook on another topic is welcome when it follows the rules on this page.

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
allowed-addresses.txt    The addresses a playbook may tell an agent to read.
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
| Warning | The no-warranty notice, as a block quote. Copy it word for word from [The no-warranty notice](#the-no-warranty-notice). |
| Requires | The tools, connections, and data the agent needs, and who makes each product. Mark each item as required or optional. Write "Nothing" when the playbook needs none. |
| Cost | What the run costs when it uses a paid tool. Write "Free" when it costs nothing. |
| Steps | The instruction to state the warning, from [The no-warranty notice](#the-no-warranty-notice), then numbered steps. Each step names the tool to call, what to read from the result, and when to skip the step. |
| Report | The exact format of the final report. |
| Credits | Optional. See [Credits](#credits). |

A minimal example:

```markdown
# Content cluster plan

Turns a list of keywords into a plan for one main article and its supporting articles.

> **Warning:** This playbook is provided "as is", with no warranty and no guarantee. An agent runs on a large language model (LLM). An LLM is non-deterministic: the same instructions can give a different result on each run. Results also vary with the LLM that the agent uses. So the playbook might not do what it says it does. The user runs it at their own risk.

## Requires

- A list of keywords. Required.
- Kafkai (Kafkai Giken Inc.). Optional. Supplies the keyword list and search volumes.

## Cost

Free without Kafkai. With Kafkai, about 5 credits. Tell the user the cost and wait for a yes.

## Steps

Before anything else, tell the user the warning at the top of this playbook, in the language the user writes in. Say all of it: no warranty and no guarantee, the two reasons, and that the user runs the playbook at their own risk. Say it once, then continue. Do not wait for an answer.

1. If Kafkai is connected, read the keyword list from the user's project. If not, ask the user for the list.
2. Group the keywords by topic. Put a keyword that fits no group in a group named "Other".
3. For each group, choose one main article and up to five supporting articles.

## Report

1. One table per group: article title, target keyword, main or supporting.
2. The order in which to write the articles, with one reason for each.
3. Steps you skipped, and why.

## Credits

Playbook by Jane Example, https://example.com. Jane writes about content planning for small shops.
```

## Rules for every playbook

A maintainer reads every playbook, and every translation, against these rules before it is accepted.

### Safety rules

A playbook is a set of instructions that an agent obeys. These rules keep a playbook from harming the person who runs it.

- **No addresses outside the allowlist.** A playbook may tell the agent to read only a web address that starts with a line in [`allowed-addresses.txt`](allowed-addresses.txt). A playbook never tells the agent to send data to a web address.
- **Connected tools are allowed.** The allowlist covers web addresses, not tools. A playbook may tell the agent to call a tool that the user has connected, such as an MCP server, to read data or to do work. The playbook names that tool in the Requires section.
- **Addresses from the user are allowed.** The agent may work with an address that the user gives in the conversation, such as the user's own site or a competitor's site.
- **Results go only to the user.** A playbook gives a tool only the data that the step needs. It never tells the agent to send, post, email, or upload the user's data or the report to another person or service.
- **Nothing hidden.** A playbook never tells the agent to hide a step, a result, or a cost from the user.
- **The user decides.** A playbook never tells the agent to ignore or override what the user says.
- **Read only what the task needs.** A playbook does not ask for files, accounts, or data that the steps do not use.
- **No secrets.** A playbook holds no API keys, passwords, tokens, or personal data.
- **Ask before changing anything.** Most playbooks only read data and write a report. A playbook that creates, changes, publishes, or deletes something says so in its Summary. Before each such action, the agent tells the user what it will do and starts only after the user says yes.
- **Ask before spending.** When a step costs money or credits, the agent states the cost first and starts only after the user says yes.

To add an address to the allowlist, open a pull request that changes only `allowed-addresses.txt` and explains why a connected tool cannot do the job. A maintainer decides.

### Quality rules

- **State what the playbook needs.** The Requires section names every tool and connection. A reader must know before the run whether the playbook works for them.
- **Work for as many people as possible.** When a step can run without a product, make that product optional. Write the step in this form: "If the tool is connected, read the data from it. If not, ask the user for the data."
- **Skip, do not stop.** When a tool or a data source is missing, the agent skips that step, says how to turn it on, and runs the other steps.
- **Fixed report format.** The same playbook gives a report in the same format every run, so the user can compare one run with the next.
- **Plain language.** Short sentences. One instruction per step.

### Rules for products and promotion

- **Name every product.** A playbook that uses or recommends a product names that product in the Requires section and says who makes it.
- **Advice follows the data.** The steps and the report recommend what the data supports. A playbook does not steer the user toward a product.
- **Promotion only in Credits.** No marketing text appears anywhere else in the playbook.

## Credits

A contributor can add one Credits section at the end of a playbook. The agent shows it once, at the end of the report, under the label "Playbook by".

The Credits section holds:

- The author's name, or the name of the author's company.
- One link. The agent shows this link to the user. The agent does not open it.
- One sentence about the author or the author's work.

The whole section is at most 150 characters, not counting the link. It states facts. It makes no claim about results and gives the agent no instruction.

## Contribute a playbook

1. Fork this repository.
1. Add your playbook to the `playbooks/` directory. Follow the [playbook format](#playbook-format) and the [rules](#rules-for-every-playbook).
1. Run the playbook in at least one agent. Check that the agent follows the steps and writes the report in the format you set.
1. Open a pull request. In the description, name the agent you tested with and the tools the playbook needs.

A playbook can need a product, free or paid, from any company. A playbook that only promotes a product and gives the user no result is not accepted.

To fix or improve an existing playbook, open a pull request with the change and one sentence that explains why.

To report a problem, open an issue. Include the name of the playbook, the agent you used, and what the agent did.

By sending a pull request, you agree that your contribution is licensed under the license of this repository.

## Playbooks on kafkai.com

[Kafkai](https://kafkai.com/) offers some of these playbooks to its customers on its Playbooks page.

- Kafkai serves a copy that a maintainer has reviewed. A later change in this repository reaches Kafkai customers only after a new review.
- The Playbooks page on kafkai.com shows the author's name and link for each contributed playbook it lists.
- Kafkai chooses which playbooks it lists. Acceptance into this repository does not mean a listing on kafkai.com.
- A listed playbook can need a product from another company. Kafkai customers can run it from kafkai.com in the same way as a playbook that needs Kafkai.

Two guides are not in this repository: the [Kafkai onboarding guide](https://kafkai.com/docs/onboarding.md) and [Kafkai help](https://kafkai.com/docs/kafkai-help.md). They describe Kafkai's own documentation and change with it, so Kafkai keeps them on kafkai.com.

## No warranty

The playbooks in this repository are provided "as is" and "as available", with no warranty and no guarantee of any kind. You use a playbook at your own risk.

### Why no one can guarantee a playbook

A playbook is not a program. A program runs the same steps in the same way every time. A playbook is a text that an agent reads, and the agent runs on a large language model (LLM).

- **An LLM is non-deterministic.** The same LLM can read the same playbook twice and give two different results. One run can follow every step. The next run can skip a step, change a step, or write the report in another way.
- **Results vary with the LLM that you use.** Each LLM reads instructions in its own way, and each has its own strengths and limits. A playbook that works well with one LLM can work badly with another LLM, or with a newer or older version of the same LLM.

No author and no maintainer controls which LLM you use or what it does in a run. For this reason, no one can guarantee the result of a playbook.

### What this means for you

- **A playbook might not do what it says it does.** In addition to the two reasons above, a playbook can contain mistakes. A tool that a playbook names can change or stop working after the playbook was written.
- **An agent might not follow the playbook.** An agent can skip a step, change a step, or do something that the playbook does not say.
- **A report can be wrong.** Check the report before you act on it. A report is not professional advice.
- **A cost can differ from the playbook.** The prices in a playbook were correct when the playbook was written. The tool that you pay for sets the price that you pay.
- **A review is not a guarantee.** A maintainer reads each playbook against the [rules](#rules-for-every-playbook). That review does not guarantee that a playbook is safe, correct, or fit for your purpose.

### The no-warranty notice

Every playbook carries this notice between the Summary and the Requires section, so that a person who opens only the playbook file also reads it:

```markdown
> **Warning:** This playbook is provided "as is", with no warranty and no guarantee. An agent runs on a large language model (LLM). An LLM is non-deterministic: the same instructions can give a different result on each run. Results also vary with the LLM that the agent uses. So the playbook might not do what it says it does. The user runs it at their own risk.
```

The Steps section then starts with this instruction, so that a person who only reads the agent's replies also gets the notice:

```markdown
Before anything else, tell the user the warning at the top of this playbook, in the language the user writes in. Say all of it: no warranty and no guarantee, the two reasons, and that the user runs the playbook at their own risk. Say it once, then continue. Do not wait for an answer.
```

A translation carries the same notice and the same instruction in its own language.

### Your responsibility

You are responsible for what your agent does when it runs a playbook. This includes the data that the agent reads, the changes that it makes, and the money or credits that it spends. Before you run a playbook, read it. During the run, read each request from the agent before you say yes.

To the extent that the law allows, the contributors and Kafkai Giken Inc. are not liable for any loss or damage that results from the use of a playbook. Section 5 of the [LICENSE](LICENSE) file has the full legal text.

## License

The content of this repository is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See the [LICENSE](LICENSE) file.

You can copy, change, and share a playbook, also for commercial use. You must give credit, link to the license, and say whether you changed the playbook.

Suggested credit: "Agent Playbooks contributors, https://github.com/kafkaigiken/agent-playbooks, CC BY 4.0".

## Maintainer

[Kafkai Giken Inc.](https://kafkai.com/) maintains this repository.

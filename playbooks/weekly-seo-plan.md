# Weekly SEO plan

Reads the data Kafkai holds for one site and gives three actions for this week, in order. For a site owner or marketer who wants one fixed check every week. This playbook reads data only. It changes nothing on the site or in the Kafkai project.

Kafkai customers can also start it as the prompt `kafkai_weekly_seo_plan`, or install it as a [skill file](https://kafkai.com/docs/weekly-seo-plan/skill.zip).

> **Warning:** This playbook is provided "as is", with no warranty and no guarantee. An agent runs on a large language model (LLM). An LLM is non-deterministic: the same instructions can give a different result on each run. Results also vary with the LLM that the agent uses. So the playbook might not do what it says it does. The user runs it at their own risk.

## Requires

- Kafkai (Kafkai Giken Inc.), connected as an MCP server, with one project whose first research has finished. Required for steps 1, 3 and 4. Optional for steps 2, 5 and 6: see "Without Kafkai" under Steps. To connect Kafkai, read https://kafkai.com/docs/onboarding.md.
- Kafkai credits. Required when Kafkai is used. See Cost.
- Google Search Console, connected to the Kafkai project. Optional. Step 5 needs it. Guide: https://kafkai.com/en/docs/google-search-console/
- A web search tool. Optional. Step 2 uses it when Kafkai is not connected.

## Cost

The playbook is free. The Kafkai data that the agent reads costs credits.

| Step | Cost in Kafkai credits |
|---|---|
| Before you start | Free |
| Step 1: rankings | About 4 |
| Step 2: page one | 1 per call plus 5 per keyword fetched fresh. With 5 keywords: at most 26 |
| Step 3: keywords | About 6 |
| Step 4: links | About 4 |
| Step 5: Search Console | About 3 |
| Every step | About 43 |

A skipped step costs nothing. A call that fails or is refused is not charged. A call that Kafkai cannot answer because the data is missing is not charged either: the response then carries `no_data` with the reason. A call that returns an empty answer from data that exists still costs its call fee of 1 or 2 credits, so skip a call when the step says to skip it.

A research update is not part of the plan. It costs 500 credits for the site plus 350 credits for each competitor, and only the user starts one.

These prices are from November 2026. Each Kafkai tool states its current price in its description. If a price there differs from this table, use the price in the tool description.

Without Kafkai, the playbook is free.

## Steps

A user asked for their weekly SEO plan. Reply in the language the user writes in. Ask one question at a time.

Before anything else, tell the user the warning at the top of this playbook, in the language the user writes in. Say all of it: no warranty and no guarantee, the two reasons, and that the user runs the playbook at their own risk. Say it once, then continue. Do not wait for an answer.

If you have no tools whose names start with `kafkai_`, go to "Without Kafkai".

For a skipped step, write one line in the report: what was skipped and how to turn it on.

### Before you start

1. Call `kafkai_list_projects` (free). If there is more than one project, ask which one. If there is none, send the user to https://kafkai.com/docs/onboarding.md and stop.
2. Call `kafkai_get_project_summary` (free). Read `last_research`, the competitor list, `backlinks.site.as_of` and `search_console.status`. `backlinks.site.as_of` is the date of the backlink data.
3. If `last_research.status` is `pending`, research is still running. Say so and stop. Run the plan when it has finished.
4. Check the age of the data. Rankings and keywords are as old as the last full research run. When `last_research.kind` is `update` and `last_research.status` is `success`, the date of that run is `last_research.completed_at`. If the last run is `failed` or `partial`, or its kind is `competitor_add`, `completed_at` is not the date of the stored data: tell the user that the data is older than `completed_at` and that you cannot read its exact date here. If `completed_at` is more than 30 days ago, tell the user the date and offer an update. State the total price of the update for this project (see Cost). Never call `kafkai_update_keywords` before the user agrees to that total. If the user says no, continue with the stored data.
5. Ask which keywords to watch on page one: at most 5, and the same ones every week. If the user has no list, run Step 2 after Step 3: propose 5 from the results of Steps 1 and 3, and ask the user to confirm them before you call `kafkai_check_search_results`.
6. State the total cost of the steps you will run and wait for a yes. Leave out the steps you will skip. This one yes covers every call in that total. Call `kafkai_get_credit_balance` (free). If the balance is too low, point to https://kafkai.com/en/pricing/ and stop.

### Step 1: What changed in the rankings?

Run this step only when a full research run finished in the last 7 days. Without a new run the answer is the same as last week: skip it and give the date of the data.

Call `kafkai_get_ranking_changes` with `days=7` and `limit=20`. Read the `summary` first, then the biggest moves. For each important move, say what the likely reason is, and say when it is a guess. Give the two dates that each move compares: `baseline_measured_at` and `measured_at`.

If `period.tracked_since` is later than `period.from`, Kafkai has measured this site only once in the period. Then every keyword counts as `unchanged` and there is nothing to compare yet. Say so. Do not report it as "no change".

### Step 2: Who is on page one?

Call `kafkai_check_search_results` with the keywords from "Before you start". Kafkai fetches each page fresh, so this step is new every week. The call can take several minutes. Wait for the result and do not call the tool again while it runs.

Report where the user's site is, and read `changes`: who entered, who left, who moved. Give `changes.previous_checked_at`, the date of the page it compares with: that date is not always one week ago. `changes` is `null` on the first check of a keyword. A `null` domain means "unknown", not "absent". When `own_site_position` is `null`, read `note` before you say the site is not on page one.

### Step 3: What to write next?

Call `kafkai_get_catchup_keywords` with `limit=20`: keywords competitors rank for and the user does not. Skip this call when the project has no competitor. Then call `kafkai_get_complement_keywords` with `limit=20`: related keywords nobody in the project targets yet.

Pick at most three keywords to write about next. Prefer high search volume with low difficulty. Count keywords that mean the same thing as one topic, for example "check backlink" and "check backlinks". Leave out a keyword that is a competitor's brand name. Leave out keywords the user has already written about. Ask if you do not know. Each row's `last_updated` is the date of its data: quote it.

### Step 4: Which links were gained and lost?

Run this step only when `backlinks.site.as_of` is in the last 7 days: a full research run or a backlink update finished in that time. Otherwise skip it and give that date. Never call `kafkai_update_backlinks` unless the user asks and agrees to its price.

Call `kafkai_get_backlink_changes` with `competitor_domain="all"` and `days=7`. Read gains and losses from `period_totals`. Do not subtract one total from another. When `period_totals` is `null`, Kafkai did not measure those days: say so and give `data_to`, and do not report "no change". When `period_covered` is shorter than 7 days, name the days it covers.

Then call `kafkai_get_link_gaps` with `limit=20`: sites that link to two or more competitors but not to the user. Skip this call when the project has fewer than two competitors. Name at most three sites worth contacting.

### Step 5: What to fix first? (Search Console)

Run this step only when `search_console.status` is `ready`. Otherwise skip it and point to https://kafkai.com/en/docs/google-search-console/.

Call `kafkai_update_search_console` (free, at most one fetch a day). If it queued a fetch, wait about a minute. Then call `kafkai_get_search_console_insights` with `limit=5`. The limit applies to each kind of flag. Start with `striking_distance` and `ctr_gap`: they are the fastest wins. Quote `window`, the 28 days the figures cover.

### Step 6: Write the report

Write the report in the format of the Report section.

### Without Kafkai

Steps 2, 5 and 6 work without Kafkai, with more manual work:

- **Step 2:** search the web for each keyword and list the sites on page one. Give the user the list, so next week you can compare.
- **Step 5:** ask the user for a Search Console export of queries for the last 28 days and the 28 days before. Look for queries at positions 8 to 20 and for queries with many impressions and few clicks.
- **Step 6:** write the report from what you have.

Steps 1, 3 and 4 need Kafkai's stored data. Tell the user which steps you skipped. To find a site's competitors for free, the user can use https://kafkai.com/en/find-competitors/.

### Rules for every step

- Spend credits only after the user agrees to the cost. The yes in "Before you start" covers the calls in the total you stated. Before any call outside that total, say its cost and wait for a new yes.
- Read stored data only. A research update is the user's decision.
- Skip a step whose data source is not connected. Never report a missing source as "no data".
- Quote every number with its date.
- Never ask the user to paste a password or an API token into this conversation.
- If a tool returns an error, show the user the message and point to https://kafkai.com/en/docs/troubleshooting/.

## Report

Write a short report in this order:

1. **Three actions for this week, most important first.** For each: what to do, on which page or keyword, and the number that supports it.
2. **What changed**: rankings, page one, links. One or two lines each.
3. **Skipped steps**, one line each, with how to turn each one on.
4. **Data dates and cost**: the date of the last research run, the date of the backlink data, the Search Console window, and the credits this run used. Each Kafkai response reports them in `_usage` or `billing`.
5. **Playbook by**: the Credits line below, once.

Then offer to write the first action's article or page change. Do not start it unasked.

## Credits

Kafkai Giken Inc., https://kafkai.com/. Kafkai gives your AI agent keyword research and competitor data.

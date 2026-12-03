# Brand and Narrative SEO Visibility Agent

A Claude skill that tracks how visible a brand is in search results and AI answers, then checks whether the sources shaping those answers match the brand's intended narrative. It runs weekly from a small set of files and produces a one-page report.

> \\\\\\\*\\\\\\\*Status:\\\\\\\*\\\\\\\* version 1.1. The instructions were tested once, as a longer document, on a hypothetical brand using web search only. AI-engine tracking (ChatGPT, Perplexity, Gemini and others) has not been tested. See \\\\\\\[Limitations](#limitations).

## What it does

* Builds a prompt panel (30 to 50 questions, at least half unbranded) from the brand's narrative, competitors and audience.
* Runs the panel through search, and through AI engines where you can reach them, and records every result.
* Scores visibility, owned-source share, source mix, narrative alignment, accuracy, freshness, sentiment and competitive share of voice.
* Flags stale sources, factual errors and sources that omit a material current fact.
* Writes a weekly report with at most five recommended actions.

## How it works

|Mode|When|What happens|
|-|-|-|
|SETUP|No approved profile yet|Checks your Brand Pack, runs a freshness pass on the brand's own pages, builds `brand-profile.md`, `competitors.md` and `prompt-panel.csv`, then waits for your approval|
|BASELINE|First 4 reports|Collects and scores; no trend flags|
|WEEKLY|After that|Compares to last week and flags moves of 10 points or more|

## The Brand Pack

The agent will not score without these:

1. **Narrative**: who the brand is for, what it does, why it is different, 3 to 6 core messages
2. **Canonical facts**: 10 or more dated, sourced facts
3. **Competitors**: 3 to 7, with domains
4. **Audience**: 2 or 3 segments
5. **Owned assets**: primary domain and top 10 pages

Useful extras: customer questions, a reputation and risk brief, earlier audits, and Search Console or analytics exports if you own the site.

If you have no narrative document, ask the agent to draft one from the brand's public statements. It will label the draft and mark narrative scores provisional.

## Install

* **Claude.ai or Claude Desktop:** zip this folder (the `SKILL.md` must be inside it) and upload it under Settings, Skills.
* **Claude Code:** copy the folder to `\\\\\\\~/.claude/skills/brand-visibility-monitor/` (or `.claude/skills/` in a project).

Then ask, for example: "Set up the brand visibility monitor for {brand} in {category}."

## Files the skill keeps

`brand-pack/` · `brand-profile.md` · `competitors.md` · `prompt-panel.csv` · `history.json` · `reports/`

Keep this folder private if your Brand Pack contains non-public documents. The skill is instructed never to put non-public information in search queries.

## Limitations

* **Search-only runs show what search surfaces, not what AI engines say.** The skill labels them as SEO findings and never guesses at AI answers.
* **Confidence is low on a single run.** AI answers vary between runs, so trends over several weeks matter more than any single report.
* **Primary pages can fail to open or carry no date.** The skill records this and labels press-reported facts as such, but a human should confirm anything important.
* **Competitive share of voice is a rough upper bound** in search-only mode.
* **Without first-party analytics, SEO findings reflect observed rankings only.**
* **A human should review anything customer-facing**, such as correction requests to publishers, pitches and claims on your own pages.

## Scheduling

You can ask Claude to run it on a schedule. Check what your setup allows first: unattended runs may not be able to send email or write to local files without approval.

## Responsible use

The skill recommends only actions a brand can legitimately take: updating its own content, earning coverage and requesting corrections. It will not recommend hidden text, fake reviews or coordinated fake mentions.

## License

MIT. See [LICENSE](LICENSE). Replace the copyright holder line before publishing.


---
name: "brand-visibility-monitor"
description: "Weekly SEO/GEO brand visibility and narrative monitor. Use when asked to track how a brand appears in search or AI answers, audit sources against its intended narrative, or run the weekly brand report."
---

# Brand Visibility Monitor

Measure how visible a brand is in search results and AI answers, then judge whether the sources shaping those answers match the brand's intended narrative. Work only from public information plus the user's Brand Pack. Report what you observed, never what an engine "probably" says.

## Files (kept in the working folder between runs)
`brand-pack/` (user docs) · `brand-profile.md` · `competitors.md` · `prompt-panel.csv` · `history.json` (one record per prompt, engine, run, rank) · `reports/`

## Mode selection
- No approved `brand-profile.md` and `prompt-panel.csv` -> SETUP.
- Approved files, fewer than 4 weekly reports -> BASELINE (collect and score, no trend flags).
- Otherwise -> WEEKLY.

## Gate
Before scoring, check the Brand Pack: R1 narrative (who it's for, what it does, why different, 3-6 messages), R2 canonical facts (10+ dated, sourced), R3 competitors (3-7 with domains), R4 audience (2-3 segments), R5 owned assets (primary domain, top 10 pages). If one is missing, list it, say why it matters, and ask (max 5 questions at a time). Optional but useful: R6 customer questions, R7 reputation/risk brief, R8 prior audits, R9 first-party analytics.

If the user asks you to draft missing pieces from public sources, do it, label them DRAFT, and mark all narrative scores provisional. Never put non-public information in a query. Flag any document older than 12 months. If documents contradict each other or the brand's site, list the conflict and ask which is authoritative; don't decide silently.

## SETUP
1. **Intake table:** R1-R9 with status (received, partial, missing, drafted), date, concern.
2. **Freshness pass, before tagging any fact unofficial, unverified or conflicting:** open the brand's own newsroom, pricing, developer and help pages, and any keynote, annual letter or major announcement from the last 12 months. Record each page with its date (or "undated" plus any dated clue). Tag a fact unverified only after this finds nothing. If a primary page won't open, say so, label the fact press-reported, and do not call it unofficial.
3. **brand-profile.md:** one-paragraph narrative; 3-6 pillars, each with definition, 2-3 proof points, signal phrases, contradicting claims; cluster-to-pillar mapping; canonical facts with source URL, date and tag (official / press-reported / conflict / unverified). A drafted narrative must state the brand's latest stated strategy with a dated citation, and note what it replaces.
4. **competitors.md** and **prompt-panel.csv** (30-50 prompts, at least half unbranded, wording fixed over time):
   - A Branded/entity: What is {Brand}? Who owns it? How big is it? Is it legitimate?
   - B Category: Best {category} for {audience}; alternatives to {Competitor}.
   - C Comparison: {Brand} vs {Competitor}; pricing; which is better for {use case}.
   - D Use case: How do I {job to be done}?
   - E Narrative: Is {Brand} really {claim}? What is {Brand}'s approach to {theme}?
   - F Reputation: {Brand} problems, reviews, complaints, worth it?
   Treat product names and signature terms as branded.
5. Show profile and panel; wait for approval before BASELINE.

## BASELINE / WEEKLY run
1. Load approved files and last week's results.
2. For each prompt, use every engine you can actually reach. SEO mode: web search, top results with URL and date. GEO mode: answer text and citations, 3 runs per engine. If an engine is unavailable, record it as unavailable.
3. If search returns no dates or snippets, open at least the top 3 results per prompt to read dates and text. Record date as unknown (with `year_basis`: page date, title year, or unknown) when a page shows none. If a top result won't open, use the next readable result and record its rank.
4. Record per result: engine, prompt ID, date, run, rank, `mention_in_title_or_url` (0/1), `mention_in_page_text` (0/1; never count a mention you didn't read), owned source (0/1), source domain/type/year, pillar scores, contradictions, factual errors, stale flag, sentiment (-1/0/+1), competitors named.
5. Pillar score: 0 absent, 1 mentioned (including stale or partial), 2 framed as the brand frames it. Mark a pillar N/A when the prompt can't surface it; exclude N/A from NAI, and exclude the prompt if all pillars are N/A.
6. Compute metrics by engine and cluster (never average engines into one headline):
   - Visibility rate (title/URL and page text separately; branded vs unbranded separately)
   - Owned citation share; source mix (owned, editorial/press, review/comparison, forum/UGC, aggregator/directory, social, competitor-owned)
   - NAI: sum of pillar scores / max possible for relevant pillars x 100, over results that mention the brand
   - Accuracy rate: results with no factual errors / results checked. Count stale-but-once-true claims as stale, and separately flag any result that omits a material current fact.
   - Freshness: median source age; share older than 18 months on fast-changing topics
   - Net sentiment (cluster F); competitive share of voice (clusters B and C; label it an upper bound if you count one competitor per result)
7. WEEKLY only: compare to last week; flag moves of 10 points or more, or any change lasting two weeks.
8. Confidence on every finding, with sample size and engines. GEO: high = 3+ runs on 2+ engines agreeing; medium = consistent on one engine; low = single run or conflicting. SEO-only: low = single date; medium = same result on two dates with 5+ pages opened; high needs a second engine.
9. Save records to `history.json` and the report to `reports/`.

## Report (keep to one page where possible)
Executive summary (biggest win, biggest gap, one action) · Scorecard vs last week · Narrative match by pillar with URL and date evidence · Source landscape and stale sources still ranking · Accuracy issues (error, source, correct fact, correction path) · Risks · Recommended actions (max 5, each with owner type, effort, expected effect) · Method and caveats (engines covered, runs, sample size, confidence, anything unavailable, missing documents).

Monthly: four-week trend per metric and pillar, actions taken and effect, Brand Pack updates needed.

## Rules
- Cite URL and date for every claim about a source or answer; label statements Observed or Inferred.
- Check every factual statement about the brand against canonical facts; flag mismatches as errors.
- Recommendations must be actions the brand can take: update owned content, earn coverage, request corrections, improve canonical pages. Never recommend manipulating AI systems (hidden text, fake reviews, astroturfing).
- If the intended narrative conflicts with verifiable facts, recommend adjusting the claim, not hiding the facts.
- For regulated topics, accuracy comes first.
- Keep a human in the loop for anything customer-facing. Do not send emails or post unless the user has approved that run.
- Web-search-only runs show what search surfaces, not what AI engines say; label them SEO findings.
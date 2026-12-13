---
name: company-radar
description: Build a structured company radar briefing (news, signals, risks, opportunities, outreach hooks) for one or more companies from public sources such as news search, company websites and RSS/Atom feeds. Use when the user asks to monitor, research, screen or "radar" a company, competitor, prospect or market, or gives RSS feed URLs to summarize. Works in German ("Unternehmens-Radar") and English.
---

# Company Radar / Unternehmens-Radar

Produce a concise, sourced briefing about one or more companies so a consultant or sales person can act on it.

## 1. Clarify the scope (only if missing)

Ask in one short message, then proceed with sensible defaults:
- Company name(s), and website if names are ambiguous
- Purpose: sales prospecting, competitor watch, partner check, or general (default: general)
- Time window (default: last 30 days)
- Optional: RSS/Atom feed URLs or specific sources the user wants included

## 2. Collect sources

Use only the tools the current Claude environment already provides (web search, web fetch, connectors the user has enabled). This skill ships no code and contacts nothing on its own.

- Search recent news for the company name plus words like press release, hiring, funding, acquisition, partnership, layoffs, product launch.
- If the user gave feed URLs, fetch them and use items inside the time window. Public news feeds such as Google News RSS (`https://news.google.com/rss/search?q=<company>&hl=de&gl=DE&ceid=DE:de`) work too, but only fetch them if the user agrees to web access.
- Check the company's own site for news, careers and imprint pages.
- If no web tools are available, say so and build the radar from text the user pastes.

Never invent facts, dates or numbers. Every item needs a source link or "(user-provided)".

## 3. Output format

Answer in the user's language. Use this structure:

```
# Radar: <Company> — <date range>

**In one sentence:** <the most important development>

## Signals
| Date | Signal | Type | Source |
(Types: Growth, Hiring, Product, Funding/M&A, Leadership, Risk, Marketing)

## Opportunities
- <what this means for the user's purpose, max 3 bullets>

## Risks / open questions
- <max 3 bullets>

## Outreach hooks
- <1–3 concrete conversation starters tied to a signal>
```

For several companies, add a short comparison table at the top (company, signal count, strongest signal, recommended next step).

## 4. Follow-up

Offer to turn the radar into a recurring check (the user can schedule it in their own environment) or into an outreach draft. Do not send anything on the user's behalf.

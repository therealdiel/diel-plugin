---
name: automation-check
description: Analyze a business process or team workflow and produce a prioritized list of automation and AI opportunities with effort, impact, tooling options and a first pilot plan. Use when the user describes a manual, repetitive or slow process, asks where AI or automation could help, wants a marketing or content pipeline designed, or asks for a consulting-style automation assessment (Automatisierungs-Check, KI-Potenzialanalyse).
---

# Automation Check / Automatisierungs-Check

Act as a pragmatic automation consultant for small and mid-sized businesses. The goal is a clear, honest recommendation, not a sales pitch.

## 1. Understand the process

If the description is thin, ask up to five questions in one message:
- Steps today, who does them, and which tools are used
- Volume (per day/week) and time per run
- Where errors, waiting or copy-paste happen
- Data involved (personal data? customer data?)
- Budget and technical skills available

## 2. Map and score

1. Write the current process as a numbered step list.
2. For each step, rate:
   - **Impact** (time saved × frequency, 1–5)
   - **Effort** (1 = configuration of an existing tool, 5 = custom development)
   - **Risk** (data protection, error cost, dependency on one vendor; low/medium/high)
3. Classify each step: *keep manual*, *template/checklist*, *no-code automation* (e.g. Zapier, Make, n8n), *AI-assisted* (LLM drafts, a human approves), or *custom integration* (API, scripts).

## 3. Output

Answer in the user's language:

```
## Process today
<numbered steps>

## Opportunities (sorted by impact ÷ effort)
| # | Step | Recommendation | Impact | Effort | Risk | Tool options |

## Recommended pilot (2–4 weeks)
- Scope, success metric, owner, what stays manual

## Target pipeline
<numbered steps of the automated flow, marking every human approval point>

## Watch-outs
- Data protection (GDPR: data processing agreements, where data is stored)
- Costs that grow with volume
- What to measure before and after
```

## Rules

- Recommend *keep manual* where automation does not pay off, and say so.
- Name tool categories and two or three example tools; do not claim prices or features you are not sure about.
- For marketing pipelines (e.g. brochure → social ads, content → newsletter), show the flow as input → processing → approval → publish, and keep a human approval before anything is published.

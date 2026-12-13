# Daniel Diel — consulting toolkit for Claude

This is a small plugin by Daniel Diel (DIEL Digital) that adds three consulting skills to Claude. It helps freelancers, agencies and small businesses research companies, plan short AI videos, and find realistic automation opportunities. All skills answer in German or English, depending on the language you write in.

## Skills

| Skill | What it does |
|---|---|
| `company-radar` | Builds a sourced radar briefing for one or more companies: recent signals (hiring, product, funding, leadership, risk), opportunities, risks and outreach hooks. Can include RSS/Atom feeds you provide. |
| `ai-video-script` | Turns a product or topic into a short video package: hook variants, timed voiceover script, shot list with AI generation prompts, voice and music direction, captions and a pre-publish checklist. |
| `automation-check` | Maps a business process, scores each step by impact, effort and risk, and recommends what to automate, what to keep manual, and a 2–4 week pilot. Also designs marketing and content pipelines with human approval steps. |

## Example prompts

1. "Make a company radar for Siemens Energy and Nordex for the last 30 days, focus on sales opportunities."
2. "Erstelle ein Unternehmens-Radar für diese RSS-Feeds: https://example.com/feed.xml" (replace with your own feed URLs)
3. "Write a 30-second Instagram Reel script for a bakery's new breakfast menu, with AI video prompts."
4. "Wir erstellen jede Woche aus einem PDF-Prospekt manuell Social-Media-Anzeigen. Mach einen Automatisierungs-Check."
5. "Our sales team copies leads from web forms into the CRM by hand. Where can AI or automation help?"

## Installation

Install this plugin from the Claude plugin directory, or locally in Claude Code:

```
/plugin install <path-to-this-folder>
```

The skills load automatically when your request matches them. You can also call them directly, for example `/daniel-diel:company-radar`.

## Data and privacy

This plugin contains only skill instructions (Markdown). It ships no code, no MCP server, no hooks and no scripts, and it stores no data.

- `company-radar` asks Claude to use the web search and web fetch tools that your Claude environment already provides, for public sources only: news search results, company websites, and RSS/Atom feeds you name (optionally Google News RSS, only after you agree). Your search terms (company names) go to those sources through Claude's own tools. If web tools are off, it works only with text you paste.
- `ai-video-script` and `automation-check` make no web requests on their own.
- Nothing is sent anywhere else, and nothing is sent on your behalf.

Do not paste confidential customer data into prompts unless your Claude plan and policies allow it.

## Support

Questions and issues: open an issue in this repository, or contact Daniel Diel via https://diel-digital.de.

## License

MIT, see [LICENSE](LICENSE).

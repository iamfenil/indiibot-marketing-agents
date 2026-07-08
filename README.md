# Indiibot Marketing Agents

AI-powered marketing intelligence agents built by Indiibot Technology LLP. Runs as native Claude Code skills, no external API key needed.

## SEOfy

Indiibot's Marketing Intelligence Agent. Covers SEO audits, GEO/AEO (AI search visibility), Meta and Google Ads strategy, content and social strategy, CRO, and general marketing questions, all grounded in a maintained 2026 knowledge base rather than model training-cutoff guesses.

**Invoke:** `/seofy [mode] [url or question]` from any Claude Code session, once the skill is installed.

**Modes:**
| Mode | What it does |
|---|---|
| `audit` | Full SEO + GEO audit with a prioritized fix list |
| `geo` | AI search visibility deep dive (ChatGPT, Perplexity, AI Overviews, Gemini) |
| `ads` | Meta/Google Ads strategy or live account diagnosis |
| `content` | Content and social media strategy |
| `plan` | Full-stack 90-day marketing plan for a brand |
| `ask` | Any marketing question, answered with current, verified data |

**Knowledge base** (`seofy/references/`):
- `search-2026.md`: the 2026 SEO + GEO/AEO landscape (zero-click search, AI Overviews, citation tactics, llms.txt reality, E-E-A-T)
- `meta-ads-playbook.md`: full Meta Ads system (funnel design, audience construction, account structure, diagnostics, scaling, revival), updated for Meta's 2026 Andromeda creative-based targeting era
- `india-d2c-benchmarks.md`: India and D2C market numbers for calibrating advice
- `glossary.md`: every current marketing term (GEO, AEO, LLMO, Andromeda, EMQ, MER, and more) with a working definition, not a dictionary definition

**Install:** copy `seofy/` into `~/.claude/skills/seofy/` (global) or `<project>/.claude/skills/seofy/` (project-scoped).

## Sibling project

[indiibot-branding-agents](https://github.com/iamfenil/indiibot-branding-agents), Brandy, the Brand Identity Agent (names, logos, color palettes, brand voice, taglines).

## Learning loop

SEOfy maintains a run log in the operator's private Work Brain vault (not in this repo), reading the last 5 entries at the start of every run and logging feedback after each one, so it improves with use rather than starting cold every session.

# Twitter / X Skills Library — Cekura & Janhvi Nandwani

## Output Documents (Cekura-specific)

| File | Description |
|------|-------------|
| `CEKURA-TWITTER-PLAN.md` | Full Twitter strategy for @Cekura (brand) and @janhiri (Janhvi Nandwani, founding member). Includes positioning, content pillars, templates, and account coordination. |
| `EXECUTION-STEPS.md` | Step-by-step setup and execution guide — Phase 0 (setup) through Phase 3 (growth). Includes profile config, tool setup, content backlog, automation rollout, safety limits, and metrics targets. |

**About Cekura:** YC-backed AI startup. Automated QA testing & observability for voice and chat AI agents. $2.9M raised. 75+ customers. SF + India office. Competitors: Roark, Hamming, Coval, Leaping AI.
**About Janhvi:** Janhvi Nandwani — Founding member at Cekura. IIT Bombay → San Francisco Bay Area. LinkedIn: linkedin.com/in/janhvinandwani

---

# Twitter / X Skills Library

A curated collection of 35 Twitter/X skills sourced from Composio, Claude skill repos, and the broader open-source ecosystem. Organized by function for easy access.

---

## 01 — Posting & Automation (7 skills)

| File | What it does | Source |
|------|-------------|--------|
| `twitter-algorithm-optimizer--SKILL.md` | Optimize tweet content and timing to beat the X algorithm | ComposioHQ/awesome-claude-skills |
| `twitter-automation--SKILL.md` | Full end-to-end Twitter automation pipeline | diegosouzapw/awesome-omni-skills |
| `twitter-automation-v2--SKILL.md` | Upgraded v2 automation pipeline with more controls | diegosouzapw/awesome-omni-skills |
| `x-post--SKILL.md` | Post content directly to X/Twitter | diegosouzapw/awesome-omni-skill |
| `tweet--SKILL.md` | Core tweet posting skill for Claude agents | AINightCoder/claude-code-social-skills |
| `content-posting-xactions--SKILL.md` | X content posting action suite | nirholas/XActions |
| `baoyu-post-to-x--SKILL.md` | Post curated/summarized content to X | JimLiu/baoyu-skills |

---

## 02 — Thread Creation & Replies (5 skills)

| File | What it does | Source |
|------|-------------|--------|
| `tweet-thread-from-blog--SKILL.md` | Convert any blog URL → structured tweet thread | strmt7/ai_skills_collection_benchmarked |
| `threadwriter--SKILL.md` | AI thread composer — write long-form threads | majiayu000/claude-skill-registry |
| `tweet-writer-sprut--SKILL.md` | Tweet writer with memory and persona | AlekseiUL/sprut-agent-kit |
| `run-twitter-threads.sh` | Shell script to auto-post scheduled thread sequences | m13v/social-autoposter |
| `reply-maker--SKILL.md` | Craft intelligent, context-aware tweet replies | aaronjmars/aeon |

---

## 03 — Research & Scraping (8 skills)

| File | What it does | Source |
|------|-------------|--------|
| `x-skill-composio--SKILL.md` | CLI — advanced X search, thread monitoring, profile analysis via Composio | karthikraghu/X-skill-composio |
| `x-research-skill-davidkimai--SKILL.md` | X/Twitter research skill fixed for Composio v3 API | davidkimai/x-research-skill |
| `x-research-skill-rohun--SKILL.md` | X research agent skill | rohunvora/x-research-skill |
| `x-research-skill-neokahu--SKILL.md` | Zero-cost X research via Composio API for Claude Code | neokahu/x-research-skill |
| `x-twitter-scraper-davila7--SKILL.md` | Marketing-focused X/Twitter scraper | davila7/claude-code-templates |
| `x-twitter-scraper-davepoon--SKILL.md` | Same scraper packaged as a Claude plugin | davepoon/buildwithclaude |
| `xurl-hermes--SKILL.md` | X URL social media skill from NousResearch Hermes agent | NousResearch/hermes-agent |
| `x-research-pattern-rueclaw.md` | Research pattern templates and best practices for X | RueClaw/public-data |

---

## 04 — Analytics & Community (3 skills)

| File | What it does | Source |
|------|-------------|--------|
| `x-community-skill.md` | X community data analysis and engagement metrics | tools-only/X-Skills |
| `x-daily-analytics.md` | Daily X analytics assistant — data and reporting | tools-only/X-Skills |
| `x-development-skill.md` | X dev/web integration analytics skill | tools-only/X-Skills |

---

## 05 — Scheduling & Auto-posting (4 skills)

| File | What it does | Source |
|------|-------------|--------|
| `social-autoposter--SKILL.md` | Bundled social auto-poster skill (fazm desktop app) | mediar-ai/fazm |
| `social-autoposter-setup--SKILL.md` | Setup companion for the social auto-poster | mediar-ai/fazm |
| `typefully--SKILL.md` | Typefully integration — draft, schedule, publish | freekmurze/dotfiles |
| `typefully-cli--SKILL.md` | CLI for Typefully draft + schedule via terminal | ahmadawais/typefully-cli |

---

## 06 — API & Developer Tools (5 skills)

| File | What it does | Source |
|------|-------------|--------|
| `x-api-affaan--SKILL.md` | X API agent skill — full API wrapper | affaan-m/everything-claude-code |
| `x-api-langalpha--SKILL.md` | LangAlpha X API integration skill | ginlix-ai/LangAlpha |
| `xurl-understudy--SKILL.md` | X URL fetching and parsing skill | understudy-ai/understudy |
| `browser-x--SKILL.md` | Browser-based X interaction (no API key needed) | xoeaza/xoe-tool |
| `twitter-agent-composio--README.md` | Fetch.ai uAgents + Composio tweet generator and poster | gautammanak1/twitter-agent |

---

## 07 — Safety & Account Protection (3 skills)

| File | What it does | Source |
|------|-------------|--------|
| `shadowban-scanner--README.md` | Browser extension that detects X shadowbans in real time | Robot-Inventor/shadowban-scanner |
| `shadowban-alerts--README.md` | Discord alerts when your account gets shadowbanned or cleared | tsukumijima/ShadowbanAlerts |
| `safe-mass-unfollow--README.md` | Safe mass unfollow — random 15–40s delays, follow-back detection, no API | Shayanthn/Twitter-X-Mass-Unfollow |

---

## Quick Usage

Each `SKILL.md` file can be dropped into Claude Code directly:

```bash
# Load a skill into current Claude session
cat 01-posting-automation/twitter-algorithm-optimizer--SKILL.md

# Or reference from CLAUDE.md / project config
```

## Key Rules (from 07-safety-protection)
- Never post > 50 tweets/day from automation
- Always use random delays (15–40s min) between actions
- Check shadowban status before and after automation runs
- Warm up new accounts for 2–4 weeks before automating
- Never reuse identical tweet text

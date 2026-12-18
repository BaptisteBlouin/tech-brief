# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-18
<sub>updated 18 December 2026 at 12:01</sub>

## Models and AI research

- Anthropic announced Claude Conjectures, an 11-week campaign applying Claude agents to public genomic and protein data: about 2.3 million estimated research leads were generated, 60,000 were posted for human review, and 270 were manually curated for the study <sup>[1](<https://latent.space/p/ainews-claude-conjectures/>)</sup>.

## Developer tools and coding agents

- GitHub fixed a Copilot usage-metrics bug that counted VS Code agent edits twice; from reports dated December 11, 2026 each edit counts once under agent_edit, so overall loc_added_sum, loc_deleted_sum and user_initiated_interaction_count totals will drop <sup>[2](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>)</sup>.
- GitHub's usage metrics API now exposes the last known Copilot app version per user (totals_by_copilot_app.last_known_app_version), useful for tracking rollouts and finding users on older versions; there is no backfill <sup>[3](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>)</sup>.
- GitHub Copilot Fusion selects the model or combination of models per task at the effort level the user chooses, and GitHub reports 58% lower cost than Opus 5.5 Max with Claude Code and 41% lower energy <sup>[4](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub also announced the Copilot SDK with decision models and programmatic tool calling, both in public preview, for building software factories that run agent workflows around the clock <sup>[4](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- Simon Willison released llm-openai-via-codex 0.1a1, a fixed plugin that uses an existing Codex/ChatGPT session to access OpenAI models billed to that subscription <sup>[5](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>)</sup>.
- A designer's observation on AI design tools: they generate broad, complex features first, so designers increasingly remove features rather than build from an MVP <sup>[6](<https://simonwillison.net/2026/Dec/18/hang-xu/>)</sup>.

## Data engineering

- Data Engineering Weekly's 2027 predictions argue that data architecture must shift from manually orchestrated pipelines to continuously maintained systems, as AI agents become the primary consumers of enterprise data <sup>[7](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>)</sup>.

## AI in the wider industry

- A German podcast forecast that AI will become noticeably more expensive for end customers rather than cheaper as providers must operate more economically <sup>[8](<https://ai-first.ai/podcast/ki-prognosen-2027>)</sup>.
- Gilad Edelman argues that undisclosed AI-generated submissions in literary publishing undermine the credibility of journals and publishers and disadvantage writers who do the work themselves <sup>[9](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>)</sup>.

## Sources

1. [\[AINews\] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads](<https://latent.space/p/ainews-claude-conjectures/>) — _latent.space_
2. [Corrected VS Code agent counts in Copilot usage metrics](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>) — _github.blog_
3. [GitHub Copilot app versions now available in the usage metrics API](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>) — _github.blog_
4. [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>) — _github.blog_
5. [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) — _simonwillison.net_
6. [Quoting Hang Xu](<https://simonwillison.net/2026/Dec/18/hang-xu/>) — _simonwillison.net_
7. [DEW 2027 Predictions — The Year the Data Architecture Changes](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>) — _dataengineeringweekly.com_
8. [KI Prognosen 2027](<https://ai-first.ai/podcast/ki-prognosen-2027>) — _ai first podcast_
9. [Quoting Gilad Edelman](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>) — _simonwillison.net_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2026-12-17` | Thursday | [Read →](news/en/2026-12-17.md) |
| `2026-12-16` | Wednesday | [Read →](news/en/2026-12-16.md) |
| `2026-12-15` | Tuesday | [Read →](news/en/2026-12-15.md) |
| `2026-12-13` | 🗓️ Weekly recap | [Read →](news/en/2026-12-13.md) |
| `2026-12-12` | Saturday | [Read →](news/en/2026-12-12.md) |
| `2026-12-11` | Friday | [Read →](news/en/2026-12-11.md) |
| `2026-12-10` | Thursday | [Read →](news/en/2026-12-10.md) |
| `2026-12-08` | Tuesday | [Read →](news/en/2026-12-08.md) |
| `2026-12-07` | Monday | [Read →](news/en/2026-12-07.md) |
| `2026-12-06` | 🗓️ Weekly recap | [Read →](news/en/2026-12-06.md) |
| `2026-12-05` | Saturday | [Read →](news/en/2026-12-05.md) |
| `2026-12-04` | Friday | [Read →](news/en/2026-12-04.md) |
| `2026-12-03` | Thursday | [Read →](news/en/2026-12-03.md) |
| `2026-12-02` | Wednesday | [Read →](news/en/2026-12-02.md) |

<sub>[Browse the full archive (182) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-02
<sub>updated 2 December 2026 at 12:01</sub>

## AI models and LLM tooling

- Amazon released Ergo, a 1.1T-parameter open-weights model using 55B parameters per token with up to 1M tokens of context <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>. Artificial Analysis scored it 38 on its Intelligence Index, the highest among US open-weights models in its comparison and just behind Kimi K3.1 Pro <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- Ergo matches GPT-6.1 Terra at medium reasoning on the overall index, but produces about 139K output tokens per task versus about 11K for Terra <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- AWS advertises more than 400 output tokens per second on Trainium3 for Ergo, priced at $1 per million input tokens and $3 per million output tokens on Bedrock <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- A limited Turbo preview advertises 2,200 output tokens per second on Trainium3SR, a disaggregated inference setup with an SRAM-based chip <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- FrontierCS 2 is a benchmark of 48 open-ended R&D tasks across 13 CS domains, each built from a published paper with its key contribution removed <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>. Agents get five hours and one shot to beat the authors' code on held-out workloads <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>.
- On FrontierCS 2, Claude Opus 5.5 leads with 28 of 48 tasks passed (58%), with Gemini 4 Carbon and Gemini 4 Argon at 26 <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>.

## Developer tools and software engineering

- Windsurf 3.16.11 lets administrators restrict the in-app browser and Preview tab to approved sites via a "Browser tab" team setting <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.
- Devin Local can now request approval to add another folder to a session, such as a git worktree created outside the workspace <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.
- Devin Local now loads system-level skills, rules and hooks from the Devin system directory first, falling back to the legacy Windsurf directory <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.

## Data tooling

- Datasette 1.0a46 adds large CSV and TSV imports through the browser, with files streamed, parsed client-side and sent to the insert API in batches <sup>[4](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>), [5](<https://simonwillison.net/2026/Dec/1/datasette-2/>)</sup>.
- In a demo, 26,000 rows of iNaturalist data were imported in a few seconds <sup>[4](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>)</sup>.
- The same release lists incoming many-to-one foreign key rows on row pages <sup>[5](<https://simonwillison.net/2026/Dec/1/datasette-2/>)</sup>.

## Sources

1. [\[AINews\] Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky?](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>) — _latent.space_
2. [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>) — _bair.berkeley.edu_
3. [Windsurf 3.16.11](<https://docs.devin.ai/desktop/changelog#v3-16-11>) — _windsurf changelog_
4. [Large CSV imports in Datasette (Datasette Advent Day 1)](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>) — _simonwillison.net_
5. [datasette 1.0a46](<https://simonwillison.net/2026/Dec/1/datasette-2/>) — _simonwillison.net_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2026-12-02` | Wednesday | [Read →](news/en/2026-12-02.md) |
| `2026-12-01` | Tuesday | [Read →](news/en/2026-12-01.md) |
| `2026-11-29` | 🗓️ Weekly recap | [Read →](news/en/2026-11-29.md) |
| `2026-11-28` | Saturday | [Read →](news/en/2026-11-28.md) |
| `2026-11-27` | Friday | [Read →](news/en/2026-11-27.md) |
| `2026-11-26` | Thursday | [Read →](news/en/2026-11-26.md) |
| `2026-11-25` | Wednesday | [Read →](news/en/2026-11-25.md) |
| `2026-11-24` | Tuesday | [Read →](news/en/2026-11-24.md) |
| `2026-11-23` | Monday | [Read →](news/en/2026-11-23.md) |
| `2026-11-22` | 🗓️ Weekly recap | [Read →](news/en/2026-11-22.md) |
| `2026-11-21` | Saturday | [Read →](news/en/2026-11-21.md) |
| `2026-11-20` | Friday | [Read →](news/en/2026-11-20.md) |
| `2026-11-19` | Thursday | [Read →](news/en/2026-11-19.md) |
| `2026-11-18` | Wednesday | [Read →](news/en/2026-11-18.md) |

<sub>[Browse the full archive (169) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

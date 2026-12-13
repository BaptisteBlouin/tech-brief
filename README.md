# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-12
<sub>updated 13 December 2026 at 00:00</sub>

## AI models and LLM tooling

- OpenAI released GPT-6.3 Astra, which its launch coverage describes as smarter, about 3x cheaper per task, with native audio and video understanding and a new Persistent Mode <sup>[1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>. On OpenAI's KernelGen 1P benchmark, switching from max effort to persistent mode raised the score from 60.8% to 76.5% <sup>[1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>.
- GPT-6.3 Astra is now generally available in GitHub Copilot for Pro+, Max, Business and Enterprise users, aimed at agentic coding, long-running tasks and terminal work <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>. In early testing it matched or beat GPT-6.2 Astra on terminal tasks with fewer tokens and steps, and it caught nearly twice as many real issues in code review as GPT-6.1 Sol <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>. It is billed at provider list pricing under usage-based billing <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>.
- Decision models are in public preview across the Copilot SDK and all clients, answering structured yes/no, multiple-choice and scoring questions with per-answer probabilities in a single pass, without a full chat turn <sup>[3](<https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/>)</sup>. The decisions.ask RPC asks up to 32 questions over shared context, and models such as gpt-6-luna-decisions are discoverable via models.list <sup>[3](<https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/>)</sup>.
- Sebastian Raschka analyses how US and Chinese LLM labs build on each other's architectural ideas, covering open-weight and proprietary models and European models, while leaving out training techniques <sup>[4](<https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on>)</sup>.
- The datasette-graphql plugin adds a GraphQL endpoint to Datasette and, through Datasette Agent, AI assistance for building GraphQL queries, demonstrated with GPT-6.3 Astra <sup>[5](<https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/>), [1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>.

## Policy affecting open-weight models

- The TRACE Act, introduced in Congress, would require uploaders of covered models to show government ID and would require downloaders to give their name, country, affiliation, verified email and phone number, including when pulling weights from the command line <sup>[6](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>)</sup>.
- Coverage of the bill notes that the foundation-model threshold is based on total parameters, so quantization and mixture-of-experts routing would not reduce the count <sup>[6](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>)</sup>.

## Agents, evaluations and MCP

- ByteByteGo's roundup covers nine popular MCP servers for engineers, alongside notes on evaluating AI agents, where its author argues writing evals is becoming a core skill for engineers and PMs <sup>[7](<https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every>)</sup>.

## Developer tooling and engineering practice

- GitHub fixed a bug that counted Copilot code review as cloud agent activity and now counts each review once in session_count, so cloud agent and code review counts may drop starting with reports for December 10, 2026, while actual usage is unchanged <sup>[8](<https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/>)</sup>.
- ByteByteGo's same roundup also covers blue-green vs canary vs rolling deployments and distributed systems patterns <sup>[7](<https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every>)</sup>.

## Sources

1. [\[AINews\] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>) — _latent.space_
2. [GPT-6.3 Astra in GitHub Copilot](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>) — _github.blog_
3. [Decision models in GitHub Copilot](<https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/>) — _github.blog_
4. [How US and Chinese LLMs Build on Each Other](<https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on>) — _magazine.sebastianraschka.com_
5. [Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11)](<https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/>) — _simonwillison.net_
6. [\[AINews\] TRACE Act tracks Open Weights Downloads](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>) — _latent.space_
7. [EP236: 9 Popular MCP Servers Every Engineer Should Know](<https://blog.bytebytego.com/p/ep236-9-popular-mcp-servers-every>) — _blog.bytebytego.com_
8. [Improvements to GitHub Copilot usage reporting](<https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/>) — _github.blog_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-12-01` | Tuesday | [Read →](news/en/2026-12-01.md) |
| `2026-11-29` | 🗓️ Weekly recap | [Read →](news/en/2026-11-29.md) |
| `2026-11-28` | Saturday | [Read →](news/en/2026-11-28.md) |
| `2026-11-27` | Friday | [Read →](news/en/2026-11-27.md) |

<sub>[Browse the full archive (178) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

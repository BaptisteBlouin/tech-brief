# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-16
<sub>updated 16 December 2026 at 12:01</sub>

## AI models and agents

- OpenAI describes how Deutsche Telekom uses its models and Codex to build the Magenta AI Assistant, which offers live translation so people can understand each other, not just hear each other <sup>[1](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>)</sup>.
- A Latent Space roundup reports that a user fed four shredded documents (a W-9, a Social Security card, an invoice and a dog photo) through a P-4 cross-cut shredder and says GPT-6.3 Astra reassembled them from an overhead scan in about 20 minutes, without being told what the pages were <sup>[2](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>)</sup>.

## Security and secret scanning

- GitHub secret scanning now detects Datadog v2 application keys and Siemens code tokens, with partner alerts sent to the issuer for public repositories and user alerts for the repository owner <sup>[3](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>)</sup>.
- Secret scanning is expanding to VS Code Chat: in the VS Code 1.149 public preview, /security-review can use GitHub's secret detection model to find credentials without a recognizable format, such as passwords <sup>[4](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- GitHub states that from January 29, 2027, secret scanning in security-review becomes generally available and runs by default in Copilot CLI, the Copilot app and VS Code Chat <sup>[4](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- Cohere explains what an air-gapped AI deployment requires: the whole system, not just the model server, must be cut off from external networks, since a firewall restricts traffic while an air gap removes the connection entirely <sup>[5](<https://cohere.com/blog/air-gapped-ai>)</sup>.

## Data tooling and developer infrastructure

- Datasette 1.0a49 adds an API explorer and a debugging system for permission checks, which tracks the 200 most recent checks and marks those that gate a real action such as updating or deleting a row <sup>[6](<https://simonwillison.net/2026/Dec/16/datasette/>)</sup>.
- Simon Willison demonstrates a new datasette-agent-sandbox-sprites plugin that uses Fly.io Sprites 2.0 as a sandboxed code execution environment for Datasette Agent, to run data cleanup that SQL alone can't express <sup>[7](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>)</sup>.

## Sources

1. [How Deutsche Telekom turns conversation into connection](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>) — _openai.com_
2. [\[AINews\] GPT-6.3 Unshreds Paper and Shreds Minds](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>) — _latent.space_
3. [Secret scanning adds detectors for Datadog and Siemens](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>) — _github.blog_
4. [On-demand secret scanning expands to VS Code Chat](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>) — _github.blog_
5. [Air-gapped AI: How it works, security benefits, and limitations](<https://cohere.com/blog/air-gapped-ai>) — _cohere_
6. [datasette 1.0a49](<https://simonwillison.net/2026/Dec/16/datasette/>) — _simonwillison.net_
7. [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>) — _simonwillison.net_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-12-01` | Tuesday | [Read →](news/en/2026-12-01.md) |
| `2026-11-29` | 🗓️ Weekly recap | [Read →](news/en/2026-11-29.md) |

<sub>[Browse the full archive (180) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

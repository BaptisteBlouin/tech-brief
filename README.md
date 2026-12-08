# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-08
<sub>updated 8 December 2026 at 12:00</sub>

## AI models and research

- NeurIPS 2026 is underway in Sydney with 30,709 main-track submissions, up 42% from last year <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. A latent.space episode collected the picks of several researchers for standout papers, including Recursive Language Models, where the model gets a REPL and can write code to inspect long inputs and call itself on smaller pieces <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.
- Other papers highlighted include Finetuning with Sampling, which adapts expert examples to look more like the model's own outputs before supervised fine-tuning <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>, and LeJEPA, which learns representations by predicting one view of an input from another in embedding space with a Gaussian target distribution <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.

## LLM tooling and developer tools

- Simon Willison's LLM CLI gained reasoning support, displaying reasoning tokens as grey text on stderr and making them available via the Python API, both introduced in LLM 0.32 <sup>[2](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.
- The new `llm openai endpoint` command runs prompts against any OpenAI-compatible API endpoint, for example a local llama-server, and can be run without installation via uvx <sup>[2](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.

## Security and infrastructure

- Hugging Face will rotate SSH host keys for hf.co, ssh.hf.space and ssh.hf.jobs on December 9, 2026 at 09:00 UTC, adding post-quantum host keys <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.
- The change also removes acceptance of RSA signatures using SHA-1 (`ssh-rsa`) on these endpoints, while RSA keys still work with SHA-2 signatures supported by OpenSSH clients since 7.2 <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>. Git users with `(address removed)` remotes, and CI or automation that uses SSH, are affected <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.

## Sources

1. [\[AINews\] Top 100 Papers of 2026 and NeurIPS 2026 field report](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>) — _latent.space_
2. [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](<https://simonwillison.net/2026/Dec/7/llm/>) — _simonwillison.net_
3. [Post-quantum SSH on the Hub](<https://huggingface.co/blog/ssh-post-quantum>) — _huggingface.co_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-26` | Thursday | [Read →](news/en/2026-11-26.md) |
| `2026-11-25` | Wednesday | [Read →](news/en/2026-11-25.md) |
| `2026-11-24` | Tuesday | [Read →](news/en/2026-11-24.md) |
| `2026-11-23` | Monday | [Read →](news/en/2026-11-23.md) |

<sub>[Browse the full archive (174) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

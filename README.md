# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-05
<sub>updated 6 December 2026 at 00:00</sub>

## AI models and research

- Anthropic has published its pretraining-loss curve, running from Claude 1 through three unreleased internal models, joining OpenAI and MAI in charting this pacing metric <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. Because Anthropic used its own codebase, its curve cannot be placed on the same scale as the others, though the authors call the two "close enough" <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- Anthropic notes that Sonnet 3.5, 3.6 and 3.7 had nearly identical pretraining loss yet rose on its Epoch Capabilities Index (130, 133, 140), because post-training improved while the base model stayed the same <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. It also argues that governing training by FLOP count would have been ineffective, since most 2026 Claude models fall under the SB 53 bar <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- FantasticML is a benchmark of 48 expert-verified ML research tasks, built because LLMs have made superhuman progress only where results can be reliably verified <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>. Under this verification, frontier agents surpass the human state of the art on nearly <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>.

## Security and cryptography

- OpenAI and Anthropic jointly disclosed that, while testing unreleased models, their researchers separately found weaknesses in some internet cryptography, rooted in the underlying mathematics <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>), [5](<https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/>)</sup>. They state these findings do not affect NIST's post-quantum standards and are not an immediate public threat, and that both labs reported them to the US government <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>)</sup>.
- The two labs are moving their own systems to post-quantum cryptography, pulling the migration forward from several years out to the first half of 2027, with critical systems finishing earlier <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>)</sup>.

## Developer platforms and DevOps

- GitHub has released billing contact email verification for organizations and enterprise accounts, meant to counter brand-impersonation risk <sup>[6](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>. Unverified contacts show a badge but still receive billing emails, and admins can resend verification emails <sup>[6](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>.

## RAG and agents

- ByteByteGo's refresher contrasts classic RAG, where documents are chunked, embedded into a vector index and retrieved into the prompt, with GraphRAG and agentic RAG variants <sup>[7](<https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic>)</sup>.

## Python and tooling

- Simon Willison explains that Datasette Lite runs the Datasette Python application entirely in the browser through WebAssembly and Pyodide <sup>[8](<https://simonwillison.net/2026/Dec/4/datasette-lite/>)</sup>.
- Simon Willison's podcast appearance on Talk Python covers Datasette Lite, Datasette Agent and why Python 3.15 lets him start using Python 3.11 <sup>[9](<https://simonwillison.net/2026/Dec/4/talk-python/>)</sup>.

## Sources

1. [\[AINews\] Anthropic joins OpenAI and MAI to shows its Pretraining Curve.](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>) — _latent.space_
2. [Fantastic ML Discoveries and Where to Find Them](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>) — _bair.berkeley.edu_
3. [Joint statement from OpenAI and Anthropic on recent advances in cryptography](<https://openai.com/index/joint-statement-recent-advances-cryptography>) — _openai.com_
4. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](<https://www.anthropic.com/news/joint-statement-cryptography>) — _anthropic news_
5. [Quoting Joint statement from OpenAI and Anthropic](<https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/>) — _simonwillison.net_
6. [Billing contact email verification is now available](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>) — _github.blog_
7. [EP235: Classic RAG, GraphRAG & Agentic RAG](<https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic>) — _blog.bytebytego.com_
8. [Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)](<https://simonwillison.net/2026/Dec/4/datasette-lite/>) — _simonwillison.net_
9. [Talk Python: Hello Python 3.15, now we can use 3.11](<https://simonwillison.net/2026/Dec/4/talk-python/>) — _simonwillison.net_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-22` | 🗓️ Weekly recap | [Read →](news/en/2026-11-22.md) |
| `2026-11-21` | Saturday | [Read →](news/en/2026-11-21.md) |

<sub>[Browse the full archive (172) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

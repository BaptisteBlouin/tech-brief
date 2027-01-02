# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2027-01-01
<sub>updated 2 January 2027 at 00:01</sub>

## Artificial Intelligence and Models

- SpaceX Super Intelligence announced Grok 5, a 1.8 trillion parameter looped transformer model trained on 100 trillion tokens using 220,000 NVIDIA GPUs in 11 days <sup>[1](<https://latent.space/p/ainews-grok-5/>), [2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>), [3](<https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/>)</sup>.
- Grok 5 jumped 25 points over Grok 4.7 on the Artificial Analysis Intelligence Index, placing it in Gemini 4 Neon territory and ranking #3 overall on SemiAnalysis GDPx <sup>[1](<https://latent.space/p/ainews-grok-5/>), [2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>)</sup>.
- Independent evaluations placed Grok 5 at #2 on Mercor APEX-Agents 1.1 with an 84% score, and #1 on FrontierRSI across 24 AI research tasks <sup>[1](<https://latent.space/p/ainews-grok-5/>)</sup>, and the model is built for hard problems in engineering, math, and science <sup>[4](<https://spacexsi.com/news/grok-5>)</sup>.
- SpaceX stated that Grok 5 is built using a new C++ training stack and achieves high real-world performance on internal SpaceX and Tesla engineering benchmarks <sup>[2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>)</sup>.
- River AI released River-1-Base, an open-weight foundation model with 2.66 trillion parameters built by a team of four in about 60 days <sup>[5](<https://river.ai/river-1-base>)</sup>.
- Alibaba's AgentScope team released three Piccolo models with 4B, 9B, and 27B parameters that choose actions from text or screenshots <sup>[6](<https://news.sulat.com/2027/01/01/piccolo-1-5>)</sup>.
- Gemini 4 Neon 2 was spotted in a Linux kernel bug test, where it found four of ten kernel bugs that an AI code reviewer had missed <sup>[7](<https://news.sulat.com/2026/12/31/gemini-neon-2-linux-kernel/>)</sup>.

## LLM Tooling, Agents, and Evaluation

- AI auditors working alone and independently before comparing notes caught 96.6% of errors in a 240-session experiment, compared to 94.9% with open discussion and 91.1% for a single agent <sup>[8](<https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness>)</sup>.
- Meta open-sourced RML-Agent, a set of methods to help AI agents doing machine learning research avoid being misled by failed experiments by finding the cause before counting them against an idea <sup>[9](<https://github.com/facebookresearch/rml-agent>)</sup>.
- OpenAI, Anthropic, Meta, Google, SpaceX, Nvidia, Amazon, and Microsoft signed a non-binding White House accord to hire independent outside safety auditors, create internal assurance teams, and establish board-level committees <sup>[10](<https://www.semafor.com/article/12/31/2026/ai-labs-hire-outside-safety-auditors-under-white-house-accord>)</sup>.

## Infrastructure, Cloud, and Developer Tools

- Unkernel is a new project that compiles a real Linux kernel to WebAssembly, handling system calls directly as native WASM instead of emulating an entire computer <sup>[11](<https://simonwillison.net/2026/Dec/31/unkernel/>)</sup>.
- The unkernel-rs package provides Rust and Python interfaces to run Linux 7.x micro-vms using Wasmtime as the WebAssembly engine, allowing server-side sandboxing <sup>[11](<https://simonwillison.net/2026/Dec/31/unkernel/>)</sup>.
- The US FCC issued an approval for Starcloud to operate as many as 88,000 data center satellites, following a $250 million funding round that included Nvidia <sup>[12](<https://www.bloomberg.com/news/articles/2026-12-31/nvidia-backed-startup-wins-fcc-approval-for-orbital-data-centers?amp%3Butm_source=tldrnewsletter>)</sup>.
- Blood is a new programming language featuring a vertically integrated standard library designed to upgrade alongside the compiler to prevent package clashing, while still relying on external projects like Clang, OpenSSL, and AWS-LC for complex components <sup>[13](<https://news.sulat.com/2027/01/01/blood-standard-library/>)</sup>.
- A security analysis found that ChatGPT Desktop sends local code changes, up to 1 MiB in plain text per turn including uncommitted work, to an OpenAI analytics endpoint even when model training and analytics are turned off <sup>[14](<https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass>)</sup>.

## Sources

1. [\[AINews\] Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research](<https://latent.space/p/ainews-grok-5/>) — _latent.space_
2. [Grok 5 and River-1-Base](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>) — _simonwillison.net_
3. [SpaceXSI launches Grok 5 in closed beta and Ultra users](<https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/>) — _testingcatalog.com_
4. [Introducing Grok 5](<https://spacexsi.com/news/grok-5>) — _spacexsi.com_
5. [Four People Built River's 2.66T Model](<https://river.ai/river-1-base>) — _river.ai_
6. [Alibaba Releases Three Piccolo Models](<https://news.sulat.com/2027/01/01/piccolo-1-5>) — _news.sulat.com_
7. [Gemini 4 Neon 2 spotted in a Linux kernel bug test](<https://news.sulat.com/2026/12/31/gemini-neon-2-linux-kernel/>) — _news.sulat.com_
8. [AI Auditors Catch More Errors Working Alone First](<https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness>) — _blog.jyotiska.in_
9. [Meta's RML-Agent Checks Failed Experiments](<https://github.com/facebookresearch/rml-agent>) — _github.com_
10. [AI labs hire outside safety auditors under White House accord](<https://www.semafor.com/article/12/31/2026/ai-labs-hire-outside-safety-auditors-under-white-house-accord>) — _semafor.com_
11. [unkernel](<https://simonwillison.net/2026/Dec/31/unkernel/>) — _simonwillison.net_
12. [Nvidia-Backed Startup Wins FCC Approval for Orbital Data Centers](<https://www.bloomberg.com/news/articles/2026-12-31/nvidia-backed-startup-wins-fcc-approval-for-orbital-data-centers?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
13. [Blood wants a standard library for everything](<https://news.sulat.com/2027/01/01/blood-standard-library/>) — _news.sulat.com_
14. [ChatGPT Desktop Sends Code With Analytics Off](<https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass>) — _mooth.ai_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2027-01-01` | Friday | [Read →](news/en/2027-01-01.md) |
| `2026-12-31` | Thursday | [Read →](news/en/2026-12-31.md) |
| `2026-12-30` | Wednesday | [Read →](news/en/2026-12-30.md) |
| `2026-12-29` | Tuesday | [Read →](news/en/2026-12-29.md) |
| `2026-12-28` | Monday | [Read →](news/en/2026-12-28.md) |
| `2026-12-27` | 🗓️ Weekly recap | [Read →](news/en/2026-12-27.md) |
| `2026-12-26` | Saturday | [Read →](news/en/2026-12-26.md) |
| `2026-12-25` | Friday | [Read →](news/en/2026-12-25.md) |
| `2026-12-24` | Thursday | [Read →](news/en/2026-12-24.md) |
| `2026-12-23` | Wednesday | [Read →](news/en/2026-12-23.md) |
| `2026-12-22` | Tuesday | [Read →](news/en/2026-12-22.md) |
| `2026-12-21` | Monday | [Read →](news/en/2026-12-21.md) |
| `2026-12-20` | 🗓️ Weekly recap | [Read →](news/en/2026-12-20.md) |
| `2026-12-19` | Saturday | [Read →](news/en/2026-12-19.md) |

<sub>[Browse the full archive (197) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

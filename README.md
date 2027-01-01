# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-31
<sub>updated 1 January 2027 at 00:01</sub>

## AI Models, Capabilities, and Benchmarks

- Alibaba ships Qwen Image 3.5, which ranks as the third-best image model behind OpenAI and MAI, alongside Qwen Audio 4, which ranks as the top text-to-speech model globally ahead of Mistral Voxtral, Fish Audio, and ElevenLabs v4 <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- Alibaba releases Qwen Image 3.5 and Qwen Audio 4 without open weights by default, and provides no training details <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- Alibaba's new image model can combine people, products, backgrounds, and styles from up to 10 reference images in a single request, and allows users to edit an image over 100 times while keeping untouched areas consistent <sup>[2](<https://www.qwencloud.com/models/qwen-image-3.5>)</sup>.
- Alibaba's Qwen Audio 4 Live voice model lets users interrupt a reply to change a request or add instructions, using pauses, intonation, and conversational context to distinguish an interruption from a hesitation or a quick acknowledgment <sup>[3](<https://www.qwencloud.com/models/qwen-audio-4-live>)</sup>.
- Grok 5 exceeds all publicly released frontier models on select real-world Tesla and SpaceX benchmarks, with a beta now open to select users for feedback <sup>[4](<https://threadreaderapp.com/thread/2138440381725319215.html>)</sup>.
- Anthropic, OpenAI, and Google sit on the Intelligence versus Time per Task Pareto frontier, with GPT-6 Luna noted as the fastest <sup>[5](<https://threadreaderapp.com/thread/2138440325429616781.html>)</sup>.

## AI Infrastructure, Hardware, and Enterprise Security

- OpenAI's chip guru is considering going full vertical with in-house Jalapeño chips designed around high-bandwidth memory to reduce inference costs and increase margins, supported by faster and more energy-efficient optical connections in new data center builds <sup>[6](<https://www.semafor.com/article/12/30/2026/openais-chip-guru-considers-going-full-vertical>)</sup>.
- SpaceX and Anthropic resolved a dispute over AI model access after Anthropic complained that SpaceX engineers covertly used Claude to improve Grok for more than a year <sup>[7](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>), [8](<https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation>)</sup>. Elon Musk stated that the number of coding examples used for training was microscopic and irrelevant, and confirmed that SpaceX's access has been restored <sup>[7](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>)</sup>.
- Anthropic reallocated capabilities staff to make security its top priority in January, and supports legislation tying AI R&D compute to clear security standards <sup>[9](<https://threadreaderapp.com/thread/2138418069097906601.html>)</sup>.
- The NSA confirmed mathematical weaknesses in DSA, deprecated Diffie-Hellman groups, Elliptic Curve Pairing-based cryptography, and prime field elliptic curves other than P-384 and P-521, recommending immediate mitigation for the most vulnerable algorithms <sup>[10](<https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/>)</sup>.

## RAG, Agents, and Robotics

- Ant Group's open vision-language model LLaDA3.0-Air-Preview drafts several tokens in parallel and checks them in a single pass without a separate draft model, running 3.27 times as fast on general tasks as generating one token at a time <sup>[11](<https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview>)</sup>.
- Heuristic learning evaluation uses a fixed loop where a model writes a program, runs it, reads the result, and revises it, ranking models by the programs they produce under fixed tasks and budgets <sup>[12](<https://www.wangxisen.com/blogs/hl-for-llm-eval>)</sup>.
- A robotics team deployed a robot that folded 850 napkins in a day with a 99.4 percent success rate and no human intervention, operating at roughly 60 percent of human speed <sup>[13](<https://itcanthink.substack.com/p/is-robot-learning-over>)</sup>.
- Xiaomi reported that robots running its XR-2 model autonomously folded 3,294 boxes in a 20-hour factory run, and followed natural language instructions for over 200 tasks in unfamiliar settings without additional training <sup>[14](<https://github.com/XiaomiRobotics/Xiaomi-Robotics-2>)</sup>.

## Software Engineering and Developer Tools

- Developers inspecting recent macOS builds of Claude Desktop (versions 20.3155.2 and 20.10192.1) identified additional device fingerprinting following the prior removal of Umber Finch <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- Running multiple coding agents in parallel across 132 Git worktrees consumed 82 GB of disk space and left just 115 MB free in a test repository <sup>[15](<https://discuss.huggingface.co/t/ten-coding-agents-one-repo-what-breaks-first/194935>)</sup>.
- The Wet Pixels AI skill enables agents to generate pixel-art games in Godot or other engines <sup>[16](<https://github.com/DeadInternetStudios/wet-pixels>)</sup>.
- Ladybird released a native Windows build that utilizes the same engine as the macOS and Linux versions while integrating with Windows services like spell checking and media controls <sup>[17](<https://ladybird.org/posts/windows-alpha/>)</sup>.
- The Terminal Graphics Kit (tgk) provides high-performance interactive and animated graphics directly inside the terminal <sup>[18](<https://github.com/terminal-graphics/tgk>)</sup>.

## Sources

1. [\[AINews\] Alibaba ships the #3 Image model (and the #1 TTS model): Qwen Image 3.5 and Qwen Audio 4... but no longer open](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>) — _latent.space_
2. [Qwen-Image-3.5 Takes 10 Reference Images](<https://www.qwencloud.com/models/qwen-image-3.5>) — _qwencloud.com_
3. [Qwen-Audio-4-Live Listens While It Speaks](<https://www.qwencloud.com/models/qwen-audio-4-live>) — _qwencloud.com_
4. [Grok 5](<https://threadreaderapp.com/thread/2138440381725319215.html>) — _threadreaderapp.com_
5. [Almost every model on the Intelligence vs Time per Task frontier was released in the last month](<https://threadreaderapp.com/thread/2138440325429616781.html>) — _threadreaderapp.com_
6. [OpenAI's chip guru considers going ‘full vertical'](<https://www.semafor.com/article/12/30/2026/openais-chip-guru-considers-going-full-vertical>) — _semafor.com_
7. [Musk Says SpaceX's Anthropic Access Restored After Dispute](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
8. [Musk Disputes Report on Grok's Use of Claude](<https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation>) — _thenextweb.com_
9. [Anthropic is making security its top priority in the new year](<https://threadreaderapp.com/thread/2138418069097906601.html>) — _threadreaderapp.com_
10. [NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography](<https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/>) — _bleepingcomputer.com_
11. [Ant's LLaDA Drafts Tokens in Parallel](<https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview>) — _huggingface.co_
12. [Heuristic Learning as LLM Evaluation](<https://www.wangxisen.com/blogs/hl-for-llm-eval>) — _wangxisen.com_
13. [What's Left for Robot Learning?](<https://itcanthink.substack.com/p/is-robot-learning-over>) — _itcanthink.substack.com_
14. [Xiaomi's Robots Fold 3,294 Boxes](<https://github.com/XiaomiRobotics/Xiaomi-Robotics-2>) — _github.com_
15. [Ten Coding Agents, One Repo](<https://discuss.huggingface.co/t/ten-coding-agents-one-repo-what-breaks-first/194935>) — _discuss.huggingface.co_
16. [Wet Pixels](<https://github.com/DeadInternetStudios/wet-pixels>) — _github.com_
17. [Ladybird is now available for Windows](<https://ladybird.org/posts/windows-alpha/>) — _ladybird.org_
18. [tgk: Terminal Graphics Kit](<https://github.com/terminal-graphics/tgk>) — _github.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-12-18` | Friday | [Read →](news/en/2026-12-18.md) |

<sub>[Browse the full archive (196) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

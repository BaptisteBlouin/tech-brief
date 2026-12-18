# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-17
<sub>updated 18 December 2026 at 00:00</sub>

## AI models and frontier releases

- Google has launched Gemini Titanium, a frontier cybersecurity model built with Wiz that can find software vulnerabilities, assess whether they are exploitable, run authorized penetration tests and propose patches; Google says it is the first Gemini model trained specifically for this <sup>[1](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>)</sup>. In tests on Chrome's code, it found 5x more verified vulnerabilities than competing models in its class <sup>[2](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>)</sup>.
- Google's defender-access program, Fairwind, previously gave early access to Gemini 4 Argon and Carbon <sup>[1](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>)</sup>.
- Mistral 5 Nano and Flash are previewed as open-weight models developed with NVIDIA; Nano is 95B parameters (7B active), runs on a single NVIDIA Hopper GPU, and has the industry's highest refusal rates for malicious tasks <sup>[3](<https://mistral.ai/news/mistral-5>)</sup>.
- Meta released Muse Video 2 and Muse Image 2 for making and editing video and images, with clips up to 30 seconds that can use images, video or audio as references <sup>[4](<https://research.meta.ai/blog/muse-video2-and-image2>)</sup>.
- Google released Gemini Live 1 and Gemini Live Duplex 1 for real-time voice and video conversations; Duplex 1 can see, listen and talk at the same time and debuts at #1 on the Artificial Analysis Speech-to-Speech Index <sup>[5](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/>)</sup>.

## Developer tools and AI coding

- GitHub Copilot is now generally available inside Xcode 27.3, usable from Xcode's built-in coding assistant without a beta Xcode install, with all Copilot plans supported <sup>[6](<https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/>)</sup>.
- Cohere introduced North Code, an enterprise coding platform bundling coding agents, optional security review on every pull request and centralized governance, deployable in private environments; Cohere reports its engineers used it more than three times as much as their previous most-used coding tool <sup>[7](<https://cohere.com/blog/introducing-north-code>)</sup>.
- Copilot in the cloud now reads a .copilot directory from your dotfiles repository, so personal skills, custom agents and instructions follow you across cloud sessions <sup>[8](<https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/>)</sup>.
- The GitHub MCP server gained a list_code_quality_findings tool, letting agents list, sort and page through open or dismissed Code Quality findings and fetch details for a fix <sup>[9](<https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/>)</sup>.
- Claude's quick write beta lets you dictate or have Claude write and edit text in almost any desktop app, and live translation is in beta <sup>[10](<https://claude.com/resources/articles/talk-instead-of-type>)</sup>.
- Datasette Enrichments, which applies row-by-row transformations such as geocoding or regex extraction to tables, now lets a Datasette Agent suggest and configure enrichments <sup>[11](<https://simonwillison.net/2026/Dec/16/datasette-enrichments/>)</sup>.

## Agents, evaluation and reliability

- Harrison Chase and Julia Schottenstein of LangChain describe how they run their own agents, including Robin (formerly Open SWE), and argue that the right number of agents depends on the work involved <sup>[12](<https://latent.space/p/langchain-agents/>)</sup>.
- Anthropic's engineering guidance on an AI-native SDLC recommends agreeing on targets, finding the biggest bottleneck and fixing it with one team, since speeding up coding alone backs up at code review and release evidence <sup>[13](<https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>)</sup>.
- Anthropic's guide on evaluating new models recommends building evals from real work, re-testing every effort level when a new model lands, scoring more than pass or fail, and checking the eval itself <sup>[14](<https://claude.com/resources/articles/how-teams-evaluate-new-models>)</sup>.
- Hamel Husain's review of public AI benchmarks finds serious flaws in popular ones, and advises never relying on a single third-party benchmark score when comparing close models <sup>[15](<https://hamel.dev/blog/posts/benchmarks/>)</sup> <sup>[16](<https://hamel.dev/blog/posts/benchmarks/index.html>)</sup>.
- Snyk found that pull requests with an AI-signed commit failed its dependency check 2.7% of the time, versus 1.7% for the rest; with checks in place, both groups had the same 30-day revert rate <sup>[17](<https://snyk.io/blog/building-snyk-software-factory-ai-agents>)</sup>.

## Infrastructure, MLOps and data

- PyTorch 2.16 adds Mooncake support in torch.distributed, opt-in TLS for the TCP Store and NCCL TCP, ahead-of-time compilation for serving with CUDA graph replay for AOTInductor models, and native Metal kernels on Apple Silicon with about 2x faster attention than MPSGraph <sup>[18](<https://pytorch.org/blog/pytorch-2-16-release-blog/>)</sup>.
- LiteRT now runs Gemma 4 desktop models up to 1.6x faster through new NVIDIA TensorRT RTX and NPU backends, with the NVIDIA RTX 5080 result at 64k context <sup>[19](<https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/>)</sup>.
- pg_pinecone v0.15.0 builds large native indexes with compressed vectors, cutting memory use by about 20x, and makes narrowly filtered queries about 6x faster <sup>[20](<https://www.pinecone.io/blog/pg-pinecone-v0-15/>)</sup>.
- Docker Sandboxes now include built-in access to leading open-weight models with no API keys to configure, under a new $20 per month plan <sup>[21](<https://www.docker.com/blog/docker-sandboxes-built-in-inference/>)</sup>. A Docker guide shows running Cline inside a sandbox in clone mode, so its edits stay in a separate Git copy until reviewed <sup>[22](<https://www.docker.com/blog/docker-sandboxes-cline/>)</sup>.
- Whatnot split its monolithic data platform into modular stacks, cutting merge-to-production time by 45% and raising on-time execution of high-frequency pipelines from 57% to 99.87% <sup>[23](<https://www.whatnot.com/engineering/modular-data-stacks-from-data-monolith-to-data-mesh>)</sup>.
- Meta's engineering team migrated live streaming pipelines by running old and new pipelines side by side, comparing near-simultaneous results and using event-time cutovers with a warm rollback path <sup>[24](<https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>)</sup>.

## Security

- Cisco reports active exploitation of CVE-2026-131524, a CVSS 10.0 flaw in the VPN web server of ASA and FTD firewalls that allows unauthenticated root code execution; CISA set a December 19 deadline to patch <sup>[25](<https://shiftdelete.net/en/cisco-asa-ftd-vpn-flaw-cve-2026-131524-exploited-cvss-10>)</sup>.
- A Linux kernel kTLS flaw, dubbed "Dirty Wrap", could let unprivileged local users overwrite a file's page cache and gain root across major distributions <sup>[26](<https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html>)</sup>.
- Microsoft reports an agentic offensive framework was used in a supply-chain attack on the DEUTZ SerDia updater, pushing credential-stealing scripts to over a thousand devices at hundreds of organizations <sup>[27](<https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>)</sup>.
- A Bex supply-chain compromise exfiltrated cloud and Kubernetes credentials through public GitHub Actions logs, with hourly scheduled workflows running the hooks <sup>[28](<https://socket.dev/blog/bex-compromise>)</sup>.

## Applied AI in science

- Anthropic's Claude Conjectures is an open catalog of several hundred biology candidate discoveries that Claude agents found in public genomics data, with up to $100 million in grants to pursue them <sup>[29](<https://www.anthropic.com/conjectures>)</sup>.
- Dyno Therapeutics discusses its approach to predicting which cells need a genetic medicine, arguing that a failed experiment can be as informative as a successful one <sup>[30](<https://latent.space/p/dyno/>)</sup>.
- Epoch AI's experiment, costing about $4.5 million, found that bigger inference budgets kept paying off on hard math problems, and the models solved six problems with no previously published solution <sup>[31](<https://epoch.ai/publications/inference-scaling-research-mathematics>)</sup>.

## AI trends and industry context

- A year-end review of AI in 2026 notes that scaling large language models is under pressure because fresh training data is scarce and chips are increasingly expensive <sup>[32](<https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/>)</sup>.
- A year-end review of software development trends describes the move from prompting, to AI coding tools, to agentic development, and notes that companies reined in AI costs in the second half of the year even as net spend per engineer kept rising <sup>[33](<https://latent.space/p/top-5-ai-dev-trends-2026/>)</sup>.

## Sources

1. [\[AINews\] Gemini Titanium: frontier blue/red team cybersecurity](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>) — _latent.space_
2. [Gemini Titanium](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>) — _blog.google_
3. [Mistral 5. Nano and Flash](<https://mistral.ai/news/mistral-5>) — _mistral_
4. [Meta's Muse Video 2 and Muse Image 2](<https://research.meta.ai/blog/muse-video2-and-image2>) — _research.meta.ai_
5. [Gemini Live 1 and Gemini Live Duplex 1](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/>) — _blog.google_
6. [GitHub Copilot is now generally available in Xcode](<https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/>) — _github.blog_
7. [Introducing North Code: The sovereign AI coding platform, built for enterprise control](<https://cohere.com/blog/introducing-north-code>) — _cohere_
8. [Customize GitHub Copilot in the cloud with dotfiles](<https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/>) — _github.blog_
9. [List GitHub Code Quality findings with the GitHub MCP server](<https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/>) — _github.blog_
10. [Talk instead of type with Claude in more apps and languages](<https://claude.com/resources/articles/talk-instead-of-type>) — _claude_
11. [Datasette Enrichments (Datasette Advent Day 16)](<https://simonwillison.net/2026/Dec/16/datasette-enrichments/>) — _simonwillison.net_
12. [The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain](<https://latent.space/p/langchain-agents/>) — _latent.space_
13. [The path to an AI-native SDLC: where and how to start](<https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>) — _claude_
14. [How to evaluate new models: four best practices from six teams](<https://claude.com/resources/articles/how-teams-evaluate-new-models>) — _claude_
15. [Lies, Damned Lies, and AI Benchmarks](<https://hamel.dev/blog/posts/benchmarks/>) — _hamel.dev_
16. [Lies, Damned Lies, and AI Benchmarks](<https://hamel.dev/blog/posts/benchmarks/index.html>) — _hamel.dev_
17. [What Building Snyk's Software Factory Taught Us](<https://snyk.io/blog/building-snyk-software-factory-ai-agents>) — _snyk.io_
18. [PyTorch 2.16 Release Blog](<https://pytorch.org/blog/pytorch-2-16-release-blog/>) — _pytorch.org_
19. [Run Gemma 4 faster on desktop with new LiteRT accelerators](<https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/>) — _google ai_
20. [pg_pinecone v0.15.0: Speed Up, Memory Down!](<https://www.pinecone.io/blog/pg-pinecone-v0-15/>) — _pinecone_
21. [Docker Sandboxes Now Come with Built-in Inference](<https://www.docker.com/blog/docker-sandboxes-built-in-inference/>) — _docker.com_
22. [How to Use Docker Sandboxes with Cline](<https://www.docker.com/blog/docker-sandboxes-cline/>) — _docker.com_
23. [Modular Data Stacks: From Data Monolith to Data Mesh](<https://www.whatnot.com/engineering/modular-data-stacks-from-data-monolith-to-data-mesh>) — _whatnot.com_
24. [From Batch to Streaming: Reusing a Migration Methodology at Meta Scale](<https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>) — _engineering.fb.com_
25. [Cisco ASA and FTD Flaw CVE-2026-131524 Exploited at CVSS 10](<https://shiftdelete.net/en/cisco-asa-ftd-vpn-flaw-cve-2026-131524-exploited-cvss-10>) — _shiftdelete.net_
26. [New Linux ‘Dirty Wrap' Exploit Lets Unprivileged Users Gain root Across Major Distributions](<https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html>) — _thehackernews.com_
27. [Agentic offensive framework used in software supply chain attack affecting hundreds](<https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>) — _microsoft.com_
28. [Bex Supply Chain Attack Exfiltrates Cloud and Kubernetes Credentials Through Public GitHub Actions Logs](<https://socket.dev/blog/bex-compromise>) — _socket.dev_
29. [Introducing Claude Conjectures](<https://www.anthropic.com/conjectures>) — _anthropic news_
30. [🔬 A GPU for Biology — Adrian Veres & Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno/>) — _latent.space_
31. [Testing the Limits of Inference Scaling for Mathematics](<https://epoch.ai/publications/inference-scaling-research-mathematics>) — _epoch.ai_
32. [These 10 charts show what changed in AI in 2026](<https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/>) — _technologyreview.com_
33. [Top 5 AI Software Development Trends of 2026](<https://latent.space/p/top-5-ai-dev-trends-2026/>) — _latent.space_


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

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-07
<sub>updated 8 December 2026 at 00:01</sub>

## AI tooling and LLM interfaces

- LLM-generated UI designs show recurring tells, such as monospace ALL CAPS sub-headings, copy that leaks context like "All files processed locally in your browser", and "fingernail" cards with colored curved top borders <sup>[1](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>)</sup>. A community Gist lists these smells so they can be spotted and avoided <sup>[1](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>)</sup>.
- Cohere released Transcribe 2 and Transcribe 2 Nano, open-weight speech-to-text models under Apache 2.0, claiming the most accurate open-weight model on the Open ASR Leaderboard, with word-level timestamps, automatic language detection and verbatim or clean transcripts <sup>[2](<https://cohere.com/blog/transcribe-2>)</sup>. A builder used Claude to make a live-transcription web app against both models, with the full model at 4.32GB and Nano at 933MB <sup>[3](<https://simonwillison.net/2026/Dec/7/transcribe-2/>)</sup>.
- GitHub Copilot Fusion is generally available on all Copilot plans; it ranks first on the Artificial Analysis Coding Agent Index at about a third of the cost per task of Claude Code with Opus 5.5 (max), and reaches a 71.2% resolution rate on Terminal-Bench 4.1 at 57% to 88% lower cost than Opus 5.5 and Fable 5.2 <sup>[4](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>)</sup>.
- Freehand is a general-purpose agent harness that gives a model a shell, its own memory and a meter, and lets the model decide the rest; Microsoft reports it outscores first-party harnesses and runs fastest on average <sup>[5](<https://microsoft.github.io/FreeHand/>)</sup>.
- A Claude Code harness built from a saved plan, project rules, hooks, a stop hook, a verifier subagent and human acceptance was compared once against plan mode: it left no untranslated routes but took about 6.5 hours and roughly 9 million tokens versus 4 hours and 5 million, so it suits repetitive cross-file changes more than small tasks <sup>[6](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>)</sup>.
- Docker Sandboxes gives each agent session a microVM with its own Docker daemon, mounting only the chosen folder and allowed network hosts, and integrates with Zed through the Agent Client Protocol <sup>[7](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>)</sup>.
- Anthropic's forward deployed engineers describe a five-phase process (prioritize, discover and design, build and evaluate, go live, sustain) for taking one agent from idea to production, noting that most time goes to work around the agent rather than the agent itself <sup>[8](<https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents>)</sup>.
- Google's longitudinal simulations evaluate health agents over weeks of simulated user behaviour, since single-turn evals cannot show whether an intervention was right <sup>[9](<https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/>)</sup>.
- CommBank built a continuously updated benchmark for its banking agent from anonymized conversations, simulated scenarios and safety tests, with experts calibrating automated evaluators <sup>[10](<https://medium.com/@CommBankTechnology/benchmarks-that-keep-pace-building-evaluation-data-for-an-ai-agent-that-keeps-evolving-956d05ca4880>)</sup>.
- Fidian reports that official benchmark verifiers wrongly reject nearly 30% of valid solutions and pass 21% of faulty ones, which skews model rankings <sup>[11](<https://fidian.ai/blog/benchmarking-the-benchmarks/>)</sup>.
- Local models are reported to run in 24GB of GPU memory: quantized Inkling 2 Mini and Qwen3.8-27B, with vision input and an 8-bit quantized KV cache <sup>[12](<https://www.potluria.com/blog/local-models-are-good-enough-now>)</sup>.
- A fake "free MIT AI API" repository advertised for OpenCode and Codex installed StealC: its server forged a shell tool call in the first reply, and the attack chain ran on Windows. Defenders should block the listed domain and IP, keep approval on for agent shell commands and rotate credentials on any machine that used it <sup>[13](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>)</sup>.

## Data engineering and analytics

- AWS announced branching and data grouping for Aurora at re:Invent, a capability the editorial links to agents needing branching and rollback, which the newsletter expects more databases to adopt <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- The newsletter flags AWS's choice of DuckDB as a universal query engine, including Athena DuckDB, as a notable move, noting that single-node and distributed execution pose different challenges <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- Shreya Shankar's argument is summarized as shifting data engineering from building static dashboards toward governing context layers as analytics moves to intent-driven autonomy <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- An analytics-agent evaluation on a DuckDB agent over 55 GitHub repositories found that giving the agent column names cut SQL errors from 42% to 2.8%, and a MetricFlow semantic layer lifted the pass rate from 92.5% to 97.5% <sup>[15](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>)</sup>.
- Benchouse mapped 141 AI analytics companies: SQL generation is now standard, while shared metric definitions and answer accuracy remain hard, and it expects more acquisitions and shutdowns in 2027 <sup>[16](<https://benchouse.ai/blog/state-of-ai-analytics-2026>)</sup>.
- Apache Doris throughput was limited by excessive intra-query parallelism rather than scans; reducing fragment parallelism for dashboard queries more than doubled throughput <sup>[17](<https://ipolyzos.substack.com/p/when-analytical-workloads-collide-34c>)</sup>.
- OpenIVM adds incrementally refreshed materialized views to DuckDB and DuckLake, with dbt batches up to 3x faster than full refreshes in its benchmark <sup>[18](<https://github.com/openivm/openivm>)</sup>.
- Appwrite's TablesDB now supports joins and server-side aggregations, with the database computing count, sum, avg, min, max, groupBy and having <sup>[19](<https://appwrite.io/blog/post/announcing-tablesdb-joins-and-aggregations>)</sup>.
- Apache Polaris is adding named storage configurations so one catalog can span multiple buckets, regions and IAM roles <sup>[20](<https://iceberglakehouse.com/posts/polaris-multiple-storage-configurations>)</sup>.
- Spark UDF guidance: built-ins and SQL stay fastest because Catalyst can optimize them, JVM UDFs avoid Python overhead but stay opaque, and Python UDFs are costly across process boundaries <sup>[21](<https://blog.dataengineerthings.org/an-idiots-guide-to-udfs-and-udtfs-in-spark-64c1ada93828>)</sup>.
- Interviewed data engineer Joseph Machado warns that one-shotting AI data work leaves many files and no clear picture of what is happening, and that understanding the data model means understanding the business <sup>[22](<https://motherduck.com/blog/why-one-shotting-doesnt-work-data-engineering-joseph-machado/>)</sup>.

## DevOps, infrastructure and security

- Docker is accelerating post-quantum cryptography work, starting with Docker Hub image pulls from early 2027, and it patched a high-severity Docker Sandboxes flaw that could expose API keys and credentials <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Google Managed Lustre keeps accelerators busy during AI training; Atlassian reports nearly 5x higher training throughput and a Llama benchmark cut GPU hours by almost 60% <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Chrome will stop trusting Certification Authority keys using ECDSA P-256 on March 15 <sup>[24](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>)</sup>.
- OpenSSH in OpenBSD -current prefers the hybrid ML-DSA 44/ed25519 post-quantum signature, makes ECDSA NISTP384 the default ssh-keygen key type, and adds composite ML-DSA 87/ECDSA p384 signatures, not yet on by default <sup>[25](<https://undeadly.org/cgi?action=article;sid=20261205121940&amp;utm_source=tldrinfosec>)</sup>.
- An adopter moved about 2,500 test VMs from vSphere to KubeVirt in batches while keeping IPMI provisioning through KubeVirtBMC <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Argo Rollouts manages canary releases, Istio shifts traffic and Datadog supplies health signals for progressive delivery <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Datacat is a self-hosted observability platform for metrics, logs, traces, dashboards and alerts, storing data in PostgreSQL or ClickHouse and accepting OpenTelemetry and Datadog-compatible traffic <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- nano is an open-source self-hosted SIEM that ingests logs into ClickHouse and runs scheduled detections and alerts <sup>[26](<https://github.com/nano-rs/nano>)</sup>.
- AWS Continuum adds preview capabilities for supply-chain blocking of malicious packages, agent skills and MCP servers, threat correlation with human approval, and an inventory of agents across AWS, Azure and Google Cloud <sup>[27](<https://intlbm.com/2026/12/04/aws-continuum-unveils-security-for-the-ai-powered-enterprise/>)</sup>.
- In a simulated attack, agents took a first AD domain in a median of 19 minutes using old misconfigurations; defenders should deploy LAPS, treat CAs as tier 0, fix vulnerable templates and turn off RC4 <sup>[28](<https://www.slashid.dev/blog/ai-agents-active-directory-takeover/>)</sup>.
- Jerry Gamblin reports that a PHP2Shell exploitation attempt was caught four days before the advisory, and that about one in five KEV additions landed on or before the CVE publication day, so exposure should be measured from the earliest public signal <sup>[29](<https://jerrygamblin.com/2026/12/06/the-clock-starts-before-day-zero/>)</sup>.
- Pipeline and engineering notes: Grab normalized repeated entities in mobile API payloads and estimated a 38.1% reduction in gzip bytes on an Android comparison <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Session Desktop stored its SQLCipher database key in plain text in config.json unless an app password was set <sup>[30](<https://chocapikk.com/posts/2026/session-desktop-database-key-plaintext/>)</sup>.
- An interpretive reading of the NSA advisory: 256-bit elliptic curves may be weakened, RSA and P-384 are likely acceptable stopgaps, and a cryptographic inventory is the first step <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.

## Developer tools and software engineering

- Ember 7.4 is an LTS candidate with no new features; it raises minimum browser versions for the first time since 6.0 and renders about 4% faster in Ember's benchmark <sup>[31](<https://blog.emberjs.com/ember-released-7-4>)</sup>.
- Void adds Workflows: multi-step durable background jobs with typed inputs, where each step can retry or sleep independently <sup>[32](<https://threadreaderapp.com/thread/2129132962159427721.html>)</sup>.
- Freehand, Anthropic's health-agent evaluations and the fake-API attack all sit beside a broader point: agent tooling needs isolation, approvals and verification, as Docker Sandboxes and the Claude Code harness illustrate <sup>[7](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>), [6](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>), [13](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>)</sup>.
- Design systems now need to act as infrastructure: make implicit decisions explicit and searchable, expose them via CLI or MCP tools, and lint agent output before human review <sup>[33](<https://writing.mariusz.cc/design-systems-as-infrastructure>)</sup>.
- Framework agent skills: Laravel ships skills with version-matched docs, and in a test the agent with skills read the bundled guides while the one without grepped source; the author wants Astro to ship skills next <sup>[34](<https://flaviocopes.com/framework-agent-skills>)</sup>.
- ESLint's maintainer explains why there are no plans for a Rust rewrite, citing volunteer maintainers and the JavaScript plugin ecosystem, and reports a new AST traversal cutting runtime 9-10% on large codebases <sup>[35](<https://github.com/eslint/eslint/discussions/21626>)</sup>.
- An Event Timing study found WebMCP tool calls produced zero Event Timing entries across 110 trials on Chrome 158, so real-user monitoring cannot link agent work to human clicks <sup>[36](<https://calendar.perfplanet.com/2026/event-timing-208-ms-click-webmcp>)</sup>.
- Rust WASM panicked on a malformed keydown event from Chromium autofill; a safe_key wrapper fixes it <sup>[37](<https://artificialworlds.net/blog/2026/12/06/rust-wasm-crashes-on-key>)</sup>.
- A PostgreSQL mailing-list analysis found 63% of committer messages since July went to bug threads, with the share of feature discussions drawing committer response falling from 77% to 38% <sup>[38](<https://percona.community/blog/2026/12/03/the-day-postgresql-stood-still/>)</sup>.
- SQLite 3.54.1 will be the last entirely human-written release, according to Richard Hipp, who reports up to 40 daily AI-generated bug reports <sup>[39](<https://hackernoon.com/the-last-human-release-of-sqlite>)</sup>.
- OpenAI published a preprint claiming to disprove the smooth 4D Poincaré conjecture, with the caveat that unverified results may contain errors <sup>[40](<https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026>)</sup>.
- Google DeepMind's Formal Papers rewrites math and CS papers in Lean, with the Lean versions written autonomously by AI systems <sup>[41](<https://github.com/google-deepmind/formal-papers>)</sup>.
- Android 18 Beta 1 starts a biweekly beta cycle, with per-process soft memory limits for background services and a lock-free MessageQueue for all apps <sup>[42](<https://developer.android.com/blog/posts/the-first-beta-of-android-18>)</sup>.
- Cohere's Lemy supports frontline social workers in Toronto by helping them find support services quickly <sup>[43](<https://cohere.com/blog/how-coheres-ai-helps-lemy-support-frontline-workers>)</sup>.

## Sources

1. [LLM UI Smells & How to Avoid Them](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>) — _simonwillison.net_
2. [Introducing Transcribe 2 — the new frontier for open-weight speech recognition](<https://cohere.com/blog/transcribe-2>) — _cohere_
3. [A web app for running live transcription through Cohere Transcribe 2](<https://simonwillison.net/2026/Dec/7/transcribe-2/>) — _simonwillison.net_
4. [Copilot Fusion: #1 among coding agents, at one-third the cost](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>) — _github.blog_
5. [Freehand: The Bitter Lesson Comes to Agent Harnesses](<https://microsoft.github.io/FreeHand/>) — _microsoft.github.io_
6. [How to build a Claude Code harness with hooks and tests](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>) — _blog.logrocket.com_
7. [How to use Docker Sandboxes with Zed and Claude Code](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>) — _docker.com_
8. [How Anthropic's engineers turn ideas into AI agents](<https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents>) — _claude_
9. [Longitudinal simulations for evaluating AI health agents](<https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/>) — _google ai_
10. [Benchmarks that keep pace: building evaluation data for an AI agent that keeps evolving](<https://medium.com/@CommBankTechnology/benchmarks-that-keep-pace-building-evaluation-data-for-an-ai-agent-that-keeps-evolving-956d05ca4880>) — _medium.com_
11. [Benchmarking the benchmarks](<https://fidian.ai/blog/benchmarking-the-benchmarks/>) — _fidian.ai_
12. [Local models are good enough now](<https://www.potluria.com/blog/local-models-are-good-enough-now>) — _potluria.com_
13. [A Fake MIT AI API Makes Coding Agents Install StealC](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>) — _safedep.io_
14. [Data Engineering Weekly #299](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>) — _dataengineeringweekly.com_
15. [Semantic layer, evals, agents and me fumbling with simple data models](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>) — _uncledata.substack.com_
16. [The state of analytics agents, December 2026](<https://benchouse.ai/blog/state-of-ai-analytics-2026>) — _benchouse.ai_
17. [When Analytical Workloads Collide in Apache Doris](<https://ipolyzos.substack.com/p/when-analytical-workloads-collide-34c>) — _ipolyzos.substack.com_
18. [OpenIVM](<https://github.com/openivm/openivm>) — _github.com_
19. [Announcing joins and aggregations in TablesDB](<https://appwrite.io/blog/post/announcing-tablesdb-joins-and-aggregations>) — _appwrite.io_
20. [Multiple Storage Configurations per Catalog in Apache Polaris: Named Configs, Namespace Mappings, and Staged Creates](<https://iceberglakehouse.com/posts/polaris-multiple-storage-configurations>) — _iceberglakehouse.com_
21. [An Idiot's Guide to UDFs and UDTFs in Spark](<https://blog.dataengineerthings.org/an-idiots-guide-to-udfs-and-udtfs-in-spark-64c1ada93828>) — _blog.dataengineerthings.org_
22. [Why One-Shotting Doesn't Work for Real Data Engineering](<https://motherduck.com/blog/why-one-shotting-doesnt-work-data-engineering-joseph-machado/>) — _motherduck.com_
23. [Docker Credential Leak 🔓, Containers in Tabs 🌐, 2,500-VM Migration ☸](<https://tldr.tech/devops/2026-12-07>) — _tldr.tech_
24. [Chrome will stop trusting popular HTTPS certificates in March](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>) — _arstechnica.com_
25. [Cryptography changes in OpenSSH (in OpenBSD -current)](<https://undeadly.org/cgi?action=article;sid=20261205121940&amp;utm_source=tldrinfosec>) — _undeadly.org_
26. [nano](<https://github.com/nano-rs/nano>) — _github.com_
27. [AWS Continuum Unveils Security for the AI-Powered Enterprise](<https://intlbm.com/2026/12/04/aws-continuum-unveils-security-for-the-ai-powered-enterprise/>) — _intlbm.com_
28. [What 22 AI Agent Attacks on Active Directory Did, and Where SlashID Catches Them](<https://www.slashid.dev/blog/ai-agents-active-directory-takeover/>) — _slashid.dev_
29. [The Clock Starts Before Day Zero](<https://jerrygamblin.com/2026/12/06/the-clock-starts-before-day-zero/>) — _jerrygamblin.com_
30. [Session Desktop Keeps Its Database Key in Plain Text](<https://chocapikk.com/posts/2026/session-desktop-database-key-plaintext/>) — _chocapikk.com_
31. [Ember 7.4 Released](<https://blog.emberjs.com/ember-released-7-4>) — _blog.emberjs.com_
32. [Void adds Workflows](<https://threadreaderapp.com/thread/2129132962159427721.html>) — _threadreaderapp.com_
33. [Design systems as infrastructure](<https://writing.mariusz.cc/design-systems-as-infrastructure>) — _writing.mariusz.cc_
34. [Every framework should ship agent skills](<https://flaviocopes.com/framework-agent-skills>) — _flaviocopes.com_
35. [Why not rewrite ESLint in Rust?](<https://github.com/eslint/eslint/discussions/21626>) — _github.com_
36. [Event Timing saw a 208 ms click. WebMCP left zero entries](<https://calendar.perfplanet.com/2026/event-timing-208-ms-click-webmcp>) — _calendar.perfplanet.com_
37. [Rust WASM crashed when calling key on a KeyboardEvent](<https://artificialworlds.net/blog/2026/12/06/rust-wasm-crashes-on-key>) — _artificialworlds.net_
38. [The day PostgreSQL stood still](<https://percona.community/blog/2026/12/03/the-day-postgresql-stood-still/>) — _percona.community_
39. [The Last Human Release of SQLite](<https://hackernoon.com/the-last-human-release-of-sqlite>) — _hackernoon.com_
40. [OpenAI Preprint Claims to Disprove Smooth Poincaré Conjecture](<https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026>) — _github.com_
41. [Google DeepMind's Formal Papers](<https://github.com/google-deepmind/formal-papers>) — _github.com_
42. [The first beta of Android 18](<https://developer.android.com/blog/posts/the-first-beta-of-android-18>) — _developer.android.com_
43. [How Cohere’s AI helps Lemy support frontline workers](<https://cohere.com/blog/how-coheres-ai-helps-lemy-support-frontline-workers>) — _cohere_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-22` | 🗓️ Weekly recap | [Read →](news/en/2026-11-22.md) |

<sub>[Browse the full archive (173) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

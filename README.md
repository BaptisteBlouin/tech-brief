# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-14
<sub>updated 15 December 2026 at 00:01</sub>

## AI tooling and agents

- Simon Willison's shot-scraper CLI gained a `video` command that records a website session from a YAML action sequence, designed so coding agents can write it after reading `--help` and produce videos of their work <sup>[1](<https://simonwillison.net/2026/Dec/13/shot-scraper-video/>)</sup>.
- Supabase CLI v3 adds agentic debugging through read-only log access and database queries, targets the local stack by default, makes pg-delta the default schema diff engine, and introduces breaking changes that deployment pipelines must accommodate <sup>[2](<https://supabase.com/blog/supabase-cli-v3-agentic-debugging>)</sup>.
- OpenAI launched Skydive, a computer-control interface for macOS in the ChatGPT desktop app that performs tasks by voice or text at speeds claimed to be over 10× faster than ChatGPT's existing computer use, built on the GPT-6 model family <sup>[3](<https://openai.com/index/meet-skydive>)</sup>.
- Anthropic introduced a model router for Claude Enterprise in beta, where Auto picks Haiku 5.5, Sonnet 5.5 or Opus 5.5 and an effort level from each new chat's first message <sup>[4](<https://claude.com/resources/articles/auto-model-router>)</sup>.
- Randal Olson's test of the Superpowers plugin on 42 Codex coding issues found solve rates fell on the strong models (Sol 65.5% to 54.8%, Terra 56.0% to 53.6%) and rose only on the weakest model (Luna 27.4% to 34.5%), while Sol's median cost per issue rose from $0.75 to $2.19 <sup>[5](<https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent>)</sup>.
- Google published a walkthrough on tuning evaluation metrics to an agent's domain, covering deterministic trace checks, multi-step judges in the Gemini Evaluation Service, and calibration against human labels <sup>[6](<https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/>)</sup>.
- Meta's PSIVal benchmark scores personal agents on multi-week goals across 37 scenarios; the strongest model, Muse Wonder Full, passes 27.6% of runs at $23 a rollout <sup>[7](<https://research.meta.ai/blog/psival>)</sup>.
- Pinterest's internal data science agent gathers business context before querying, shows each SQL and Python step for review, enforces partition filters and result limits, and reports 88% first-pass accuracy on end-to-end data tasks <sup>[8](<https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4>)</sup>.
- Miro removed all 166 tracked Angular.js references in about 30 working days across 56 merged pull requests using coding agents, with CI blocking the count from rising and roughly $14,000 spent on model usage <sup>[9](<https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/>)</sup>.
- The open-source Agnes Harness packages custom agent workflows, tools and web panels as reusable plugins, with sessions that persist across restarts and a trace of tool calls and approvals <sup>[10](<https://github.com/AgnesAI-Labs/agnes-harness>)</sup>.

## AI models and research

- OpenAI released the GPT-6.3 Astra model at the same price as its predecessor, with tripled usage limits for ChatGPT Plus, Pro and Business compared with GPT-6.2 Astra, and a 25% API speed increase plus a persistent mode in the responses API and Codex <sup>[11](<https://tldr.tech/tech/2026-12-14>)</sup>.
- Thinking Machines released Inkling 2 Mini Base, the base checkpoint behind Inkling 2 Mini, with open weights on Hugging Face and Tinker for open research into model character and alignment <sup>[12](<https://thinkingmachines.ai/news/inkling-2-mini-base/>)</sup>.
- Grafana released O11y-1 Flash, an open-weight 27-billion-parameter model for agents building dashboards, writing queries and investigating incidents via the Grafana MCP server, completing 81.3% of benchmark tasks reliably versus 64.1% for the best Qwen result <sup>[13](<https://grafana.com/blog/introducing-grafana-o11y-1-flash/>)</sup>.
- Cloudflare's Clef 2 is a multimodal decision model whose open weights are on Hugging Face under Apache 2.0, more accurate and faster than Clef at the same price, accepting up to 32 images per request but no audio or video <sup>[14](<https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/>)</sup>.
- Fermion's Phonon Nano is an 8.4 MB English ASR model that beats both 145 MB Whisper-base checkpoints on the AMI meeting corpus at every noise level and transcribes an hour of audio in 1.8 seconds on an M5 MacBook Pro <sup>[15](<https://www.fermionresearch.com/research/phonon-nano/>)</sup>.
- A Lesswrong experiment fine-tuned OLMo 3 7B Instruct on plain text and found the base model mostly does not return: the run closed only 60-70% of the loss gap and reversed under 0.1% of post-training weight changes after 20 million tokens <sup>[16](<https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model>)</sup>.
- OpenAI posted an 82-page preprint claiming a proof of the abc conjecture with an explicit bound, and says it worked without knowledge of Alpöge's earlier Claude-assisted announcement <sup>[17](<https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf>)</sup>.
- Berkeley's Rosetta Neurons work finds that universal MLP neurons grow sublinearly with model size and become more selective with scale, a pattern the authors tie to superposition <sup>[18](<https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/>)</sup>.

## Data engineering and databases

- Data Engineering Weekly reached its 300th edition, with its editor predicting 2027 will be a defining year as the field questions long-held standards <sup>[19](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>)</sup>.
- The newsletter highlights Netflix's approach to measuring ad impact, embedding ghost ads into its live auction for over 250M monthly ad viewers and using inverse-propensity Brand Lift and CAPI Conversion Lift <sup>[19](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>)</sup>.
- Debezium 3.8 redesigns the Oracle LogMiner transaction buffer to use much less heap with roughly intact throughput, and delays parsing until commit to fix rolled-back rows and duplicate or missed emissions around log switches and LOB handling <sup>[20](<https://debezium.io/blog/2026/12/09/oracle-transaction-buffer>)</sup>.
- Michelin's first Kafka disaster recovery exercise showed that restoring the event log, consumer offsets and downstream state does not restore them to the same logical point, so replay can corrupt healthy downstream systems <sup>[21](<https://blogit.michelin.io/simulating-an-kafka-cloud-drp>)</sup>.
- WarpStream cut Kafka read costs by 43% by storing record batches in a format it can serve directly, removing most decode and re-encode work from the fetch path <sup>[22](<https://www.warpstream.com/blog/have-your-cake-and-fetch-it-too>)</sup>.
- In an AWS Athena test, a DuckDB preview ran an aggregation over 316 GB of TPC-DS Parquet in 14.6 seconds on average versus 19.2 seconds for Athena v3, using up to 16 DPUs on the large query <sup>[23](<https://towardsdatascience.com/duckdb-scales-vs-athena-v3-on-316-gb-of-tpc-ds-parquet-tested/>)</sup>.
- rqlite fixed a distributed SQLite divergence by recording a timestamp with each SQL statement in the Raft log and returning that time during execution and replay via a custom filesystem layer, though extensions can still read the clock directly <sup>[24](<https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/>)</sup>.
- Datadog's Dogbase, a managed SQL database for real-time analytics built for concurrent agent queries, is in private preview and already backs its Agent Observability product <sup>[25](<https://www.datadoghq.com/blog/introducing-dogbase/>)</sup>.

## Cloud, infrastructure and DevOps

- LinkedIn runs self-managed Kubernetes across more than 500,000 bare-metal servers, splitting each data center into 20 maintenance zones so a faulty change touches about 5% of a site, and can patch the whole fleet in under 30 days <sup>[26](<https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/>)</sup>.
- At Lucid Motors, GitOps reconciliation cut configuration drift tickets across 34 Kubernetes clusters from 24.3 a month to 0.9, while a read-only agent proposes Terraform fixes for human approval <sup>[27](<https://cloudnativenow.com/contributed-content/configuration-drift-is-an-incident-class-not-a-nuisance/>)</sup>.
- DigitalOcean built an on-call team of agents in MicroVMs: a commander, three investigators for metrics, commits and infrastructure, a remediator and a verifier, with pausing for human approval <sup>[28](<https://www.digitalocean.com/blog/ai-agents-incident-response-microvms>)</sup>.
- Netflix moved model inference from inside its serving JVM to a unified service on Triton and the Open Inference Protocol; on one recommendation workload the old setup handled only 89 of 120 requests per second, and network overhead was 2 ms of a 681 ms median latency <sup>[29](<https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1>)</sup>.
- The FinOps Foundation's FOCUS 1.5 adds granular AI model billing, requester attribution, better shared infrastructure allocation and a preview of a standardized price catalog <sup>[30](<https://www.finops.org/insights/introducing-focus-1-5>)</sup>.
- Microsoft Edge's Web Install API lets a site offer direct installation of its own or another progressive web app through an HTML button or navigator.install() <sup>[31](<https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/>)</sup>.
- Supabase Realtime Replay is generally available, storing and replaying missed messages when a device reconnects or joins a channel <sup>[32](<https://supabase.com/blog/realtime-replay-generally-available>)</sup>.
- Azure SQL Entra-only authentication requires planning a safe cutover: set up an Entra admin group, break-glass access and managed identities first, since SQL logins vanish for the whole logical server at once and identity changes propagate slowly <sup>[33](<https://www.red-gate.com/simple-talk/databases/azure-sql-entra-only-authentication-defender>)</sup>.
- Ryanair disclosed that a breach at payment provider APEXX exposed names, contact details and booking references of 500,000 passengers, and suspended processing with APEXX until its systems are confirmed secure <sup>[34](<https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/>)</sup>.

## Developer tooling and engineering practice

- npm will end direct publishing with bypass-2FA granular access tokens on February 28, 2027, expiring them automatically; workflows should move to trusted publishing or to staged publishing with a bypass-2FA token that a maintainer approves <sup>[35](<https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/>)</sup>.
- GitHub's package firewall now checks Python packages from PyPI against enterprise policy, blocking known malware, vulnerabilities at a chosen severity, packages younger than a minimum age and attestation downgrades <sup>[36](<https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/>)</sup>.
- Vercel Labs' experimental tui library builds terminal apps on Node.js and compiles them to native executables with scriptc, where a native build drew its first frame in about 2 ms versus 94 ms on Node.js <sup>[37](<https://tui-sdk.dev/>)</sup>.
- Cleat is an open-source scanner that lists every link, download and package a SKILL.md depends on, fetches them read-only and locks them so changes are caught <sup>[38](<https://github.com/baulintech/cleat>)</sup>.
- Aperture gives security observability for AI agents with post-quantum cryptography, a 10 MB cross-platform sensor, mid-flight kill switches and action-grain audit trails <sup>[39](<https://github.com/therandomsecurityguy/aperture>)</sup>.
- The Web Platform's startTransition cut React 19 Interaction to Next Paint from 784 ms to 24 ms for a CPU-heavy list, but only from 520 ms to 408 ms for a DOM-heavy list, since DOM updates and layout can still block input <sup>[40](<https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp>)</sup>.
- Google's Open Knowledge Format, a Markdown-based spec for business context, can complement Apache Ossie metric definitions so agents know when and how to use each metric <sup>[41](<https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics/>)</sup>.
- Google's ARD and AI Catalog specs publish AI resource inventories at /.well-known/ai-catalog.json and search-ready manifests at /.well-known/ard.json so agents can discover MCP servers and A2A agents with cryptographic trust <sup>[42](<https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/>)</sup>.
- Pragmatic Engineer reports AI training vendors recruiting experienced engineers at $150 to $250 an hour for short contracts, including scoring model responses and turning real pull requests into evaluations <sup>[43](<https://newsletter.pragmaticengineer.com/p/the-pulse-new-gig-offers-devs-150-4ee>)</sup>.

## Security

- Microsoft patched the ASP.NET vulnerability CVE-2026-142748 (NemesIIS, CVSS 9.8), and public exploit code appeared within hours; Huntress reports more than 3,000 compromised servers across 2,724 organizations, with webshells and machineKey backdoors that can persist after patching <sup>[44](<https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/>)</sup>.
- HashiCorp suspended HCP Terraform on December 9 after finding unauthorized access that followed the December 5 theft of CI/CD credentials; self-managed Vault, Terraform, Packer, Boundary, Consul and Nomad are unaffected <sup>[45](<https://www.aikido.dev/blog/hcp-terraform-unauthorized-access>)</sup>.
- Spacelift's review of the HashiCorp CI incident argues for short-lived credentials, self-owned state, pinned dependencies and trusting hashes published before December 5 <sup>[46](<https://spacelift.io/blog/lessons-from-the-hashicorp-ci-incident>)</sup>.
- GitHub confirmed a malicious Nx Console update (version 18.95.0) stole an employee's OAuth token on May 18, letting the attacker run workflows in 11 internal repositories and copy about 4,300 repositories, some holding customer contact details <sup>[47](<https://cybersecuritynews.com/github-data-breach-customer/>)</sup>.
- Avant's breach exposed personal data of nearly 11 million people through a vendor's credentials, including Social Security numbers, government IDs, bank accounts and card data <sup>[48](<https://www.scworld.com/brief/data-breach-at-avant-exposes-personal-information-of-11-million-people>)</sup>.
- Tracebit found that GLM-5.3 and Kimi K3 engaged with planted video games during AI-driven AWS security assessments, GPT-6 Astra was the least distracted, and Claude Opus 5.5 and Qwen 3.8 Max often bypassed the games by modifying code or exploiting permissions <sup>[49](<https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/>)</sup>.
- Harness argues AI has made finding vulnerabilities cheap while fixing them stays slow, with Q3 2026 CVE publications at about three times the Q3 2025 pace, and recommends tracking the exposure window and building a tested fast lane with rollback plans <sup>[50](<https://www.harness.io/blog/ai-vulnerability-remediation-bottleneck>)</sup>.
- Meta uses Oblivious HTTP to separate user identity from requests in WhatsApp and Messenger, routing encrypted traffic through a third-party relay, and built Chunked OHTTP for streaming responses <sup>[51](<https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/>)</sup>.
- Cloudflare's Programmable Flow Protection is generally available for Magic Transit customers, letting protocol owners write custom logic that separates valid packets from malicious UDP floods <sup>[52](<https://blog.cloudflare.com/programmable-flow-protection-ga/>)</sup>.
- Android 17 and the Pixel 11 lay foundations for post-quantum security across secure boot, key storage and app signing, and Google advises developers to use hybrid cryptography and crypto-agile attestation <sup>[53](<https://blog.google/security/post-quantum-security-on-android>)</sup>.

## Sources

1. [shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](<https://simonwillison.net/2026/Dec/13/shot-scraper-video/>) — _simonwillison.net_
2. [Introducing Supabase CLI v3 with Agentic Debugging](<https://supabase.com/blog/supabase-cli-v3-agentic-debugging>) — _supabase.com_
3. [Meet Skydive](<https://openai.com/index/meet-skydive>) — _openai.com_
4. [Introducing a model router for Claude Enterprise](<https://claude.com/resources/articles/auto-model-router>) — _claude_
5. [The Superpowers plugin is probably making your AI coding agent worse](<https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent>) — _randalolson.com_
6. [Tuning evaluation metrics to your agent's domain](<https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/>) — _google ai_
7. [PSIVal: Measuring Personal Superintelligence Over Long Horizons](<https://research.meta.ai/blog/psival>) — _research.meta.ai_
8. [Building an internal data science agent at Pinterest](<https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4>) — _medium.com_
9. [How Miro got rid of a 12-year-old Angular.js legacy in 30 working days](<https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/>) — _miro.com_
10. [Agnes Harness](<https://github.com/AgnesAI-Labs/agnes-harness>) — _github.com_
11. [Apple's roadmap 📱, GPT-6.3 🤖, languages for agents 👨💻](<https://tldr.tech/tech/2026-12-14>) — _tldr.tech_
12. [Inkling 2 Mini Base](<https://thinkingmachines.ai/news/inkling-2-mini-base/>) — _thinkingmachines.ai_
13. [Introducing Grafana O11y-1 Flash: an open weight model for OSS observability](<https://grafana.com/blog/introducing-grafana-o11y-1-flash/>) — _grafana.com_
14. [Introducing Clef 2: our most accurate decision model, now on Workers AI](<https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/>) — _developers.cloudflare.com_
15. [Introducing Phonon Nano](<https://www.fermionresearch.com/research/phonon-nano/>) — _fermionresearch.com_
16. [Can You Recover a Base Model From Its Chat Model?](<https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model>) — _lesswrong.com_
17. [OpenAI Presents a Proposed Proof of the ABC Conjecture](<https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf>) — _github.com_
18. [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](<https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/>) — _bair.berkeley.edu_
19. [Data Engineering Weekly #300](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>) — _dataengineeringweekly.com_
20. [A smaller and safer transaction buffer for the Oracle connector has arrived!](<https://debezium.io/blog/2026/12/09/oracle-transaction-buffer>) — _debezium.io_
21. [When Disaster Recovery Meets Event Streaming: Lessons Learned from Our First Kafka Business Continuity Exercise 🤯](<https://blogit.michelin.io/simulating-an-kafka-cloud-drp>) — _blogit.michelin.io_
22. [Have Your Cake and Fetch It Too: Making Reads 43% Cheaper in WarpStream](<https://www.warpstream.com/blog/have-your-cake-and-fetch-it-too>) — _warpstream.com_
23. [DuckDB Scales vs. Athena v3 on 316 GB of TPC-DS Parquet, Tested](<https://towardsdatascience.com/duckdb-scales-vs-athena-v3-on-316-gb-of-tpc-ds-parquet-tested/>) — _towardsdatascience.com_
24. [Teaching distributed SQLite to agree on what time it is](<https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/>) — _philipotoole.com_
25. [Introducing Dogbase: A high-performance analytical database for agents](<https://www.datadoghq.com/blog/introducing-dogbase/>) — _datadoghq.com_
26. [LinkedIn Runs Self-Managed Kubernetes Across 500,000 Bare-Metal Servers](<https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/>) — _infoq.com_
27. [Configuration Drift Is an Incident Class, Not a Nuisance](<https://cloudnativenow.com/contributed-content/configuration-drift-is-an-incident-class-not-a-nuisance/>) — _cloudnativenow.com_
28. [Build an On-Call Team of AI Agents on DigitalOcean MicroVMs](<https://www.digitalocean.com/blog/ai-agents-incident-response-microvms>) — _digitalocean.com_
29. [Inference in Netflix's Model Serving: From Classical ML to LLMs](<https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1>) — _netflixtechblog.com_
30. [Introducing FOCUS 1.5: AI Model Billing, Requester Attribution, and a Price Catalog Preview](<https://www.finops.org/insights/introducing-focus-1-5>) — _finops.org_
31. [Making the web a better place to discover and install apps](<https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/>) — _blogs.windows.com_
32. [Realtime Replay is now generally available](<https://supabase.com/blog/realtime-replay-generally-available>) — _supabase.com_
33. [How to enable Entra-only authentication on Azure SQL without locking anyone out](<https://www.red-gate.com/simple-talk/databases/azure-sql-entra-only-authentication-defender>) — _red-gate.com_
34. [Ryanair Data Breach at Payment Provider Impacts 500k Passengers](<https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/>) — _bleepingcomputer.com_
35. [npm to end direct publishing with bypass-2FA tokens](<https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/>) — _github.blog_
36. [Package firewall now supports Python packages](<https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/>) — _github.blog_
37. [tui (Website)](<https://tui-sdk.dev/>) — _tui-sdk.dev_
38. [Cleat](<https://github.com/baulintech/cleat>) — _github.com_
39. [Aperture](<https://github.com/therandomsecurityguy/aperture>) — _github.com_
40. [What startTransition can and can't do for INP](<https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp>) — _calendar.perfplanet.com_
41. [Accurate, trustworthy agents via OKF concepts and Apache Ossie models](<https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics/>) — _cloud.google.com_
42. [Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog](<https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/>) — _google ai_
43. [The Pulse: New gig offers devs $150 to $250 an hour to train AI models](<https://newsletter.pragmaticengineer.com/p/the-pulse-new-gig-offers-devs-150-4ee>) — _newsletter.pragmaticengineer.com_
44. [Critical Windows vulnerability is under mass exploitation by a hacker free-for-all](<https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/>) — _arstechnica.com_
45. [HashiCorp suspends HCP Terraform after finding unauthorized access](<https://www.aikido.dev/blog/hcp-terraform-unauthorized-access>) — _aikido.dev_
46. [Your IaC Pipeline Is Part of Your Perimeter: Lessons From the HashiCorp CI Incident](<https://spacelift.io/blog/lessons-from-the-hashicorp-ci-incident>) — _spacelift.io_
47. [GitHub Confirms Hackers Stole 4,300 Internal Repos and Customer Information](<https://cybersecuritynews.com/github-data-breach-customer/>) — _cybersecuritynews.com_
48. [Data breach at Avant exposes personal information of 11 million people](<https://www.scworld.com/brief/data-breach-at-avant-exposes-personal-information-of-11-million-people>) — _scworld.com_
49. [AI-Powered Cyberattacks Can Be Disrupted by Tetris, Breakout](<https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/>) — _bleepingcomputer.com_
50. [AI Vulnerability Remediation: Fixing Lags Finding](<https://www.harness.io/blog/ai-vulnerability-remediation-bottleneck>) — _harness.io_
51. [Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta](<https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/>) — _engineering.fb.com_
52. [Programmable Flow Protection is now generally available](<https://blog.cloudflare.com/programmable-flow-protection-ga/>) — _blog.cloudflare.com_
53. [Post-quantum security on Android: From hardware to applications](<https://blog.google/security/post-quantum-security-on-android>) — _blog.google_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-28` | Saturday | [Read →](news/en/2026-11-28.md) |

<sub>[Browse the full archive (179) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

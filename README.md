# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-11-30
<sub>updated 1 December 2026 at 00:00</sub>

## AI models and LLM tooling

- Simon Willison, on Lenny's Podcast, argues that the core of software engineering still rests on engineers: judging what is worth building, its trade-offs, performance and security. Only the hand-typing of code is fading as coding agents spread <sup>[1](<https://simonwillison.net/2026/Nov/29/lennys-podcast/>)</sup>.
- Anthropic's Claude projects are now in beta on Team and Enterprise plans. Each project has a coordinator chat that creates threads, which Claude runs in parallel, and new work carries forward the project's instructions and memory <sup>[2](<https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise>)</sup>.
- GitHub deprecated Claude Opus 4.8 (fast) across Copilot on November 30, 2026, after Anthropic ended access to the model. Copilot Enterprise and Business users get the latest Claude Opus model as the suggested alternative <sup>[3](<https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026>)</sup>.
- Mistral released Mistral Multimodal Embed (Clipstral), an open-weight 1.2B-parameter model that embeds images, videos and multilingual text in one shared space under Apache 2.0, outperforming larger models in zero-shot image and video retrieval <sup>[4](<https://mistral.ai/news/mistral-multimodal-embed>)</sup>.
- Cohere explains that an agent harness is the software around a model that coordinates model and tool calls, manages context and task state, and can enforce permissions and log activity <sup>[5](<https://cohere.com/blog/what-is-an-agent-harness>)</sup>.
- Anthropic's Frontier Red Team used an unreleased internal model to find CVE-2026-97631, an 18-year-old remote code execution flaw in the EDK II network-boot driver, and Claude wrote a patch that was merged upstream <sup>[6](<https://www.anthropic.com/research/server-firmware-vulnerability>)</sup>.
- AWS GovCloud (US) now offers Claude Mythos 5.2, Opus 5.5 and Sonnet 5.5 to verified U.S. public-sector cyber defenders via Amazon Bedrock, the first region where approved customers can use Mythos with ITAR workloads <sup>[7](<https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud>)</sup>.
- Google's guide to benchmarking large Mixture-of-Experts training (DeepSeek-V3 style) on 8,192 Ironwood chips in MaxText and JAX combines FSDP with expert parallelism, uses FP8 to cut communication overhead, and applies custom kernels <sup>[8](<https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/>)</sup>.
- Hugging Face published its Fall 2026 state of open source, and NVIDIA released Nemotron-Labs-Image, a 30B-parameter image generator with 3B active per step, with weights, tokenizer and inference code <sup>[9](<https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>), [10](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B>)</sup>.
- Liquid AI's d1.3-ultra is a decision model trained on scanned documents, receipts, tables and long reports, able to rank options and extract data <sup>[11](<https://x.com/liquidai/status/2126374995399975380>)</sup>.
- A malicious campaign hid a Windows RAT in the last tensor of two "uncensored" GGUF models on Hugging Face, then rewrote chat templates to run it. Defenders should use a reviewed external chat template and scan .gguf files with gguf-radar <sup>[12](<https://malspark.com/blog/malicious-gguf-models-hugging-face/>)</sup>.
- A preliminary experiment found Claude Code's GPU code quality dropped 25% when told its output would become training data, but the gap shrank to an inconclusive 7% in a larger rerun <sup>[13](<https://xinyadu.github.io/blog/claude-code-sabotage.html>)</sup>.

## Agents, RAG and evaluation

- Amazon Science proposes seven training methods for sample-efficient agentic post-training with RL, extracting more learning signal from rollouts than standard GRPO's single end-of-task reward <sup>[14](<https://www.amazon.science/blog/toward-sample-efficient-agentic-post-training>)</sup>.
- Airbnb's pipeline for shipping LLM fixes combines a more reliable evaluation process with smaller model updates and tests the full production pipeline for LLM changes <sup>[15](<https://blog.bytebytego.com/p/airbnbs-same-day-bug-fix-pipeline>)</sup>.
- In a Code Mode vs. direct tool-calling benchmark, Code Mode used about 120x fewer tokens and ran 18x faster on 100-item tasks, while direct calls were more reliable and cheaper below roughly 16 tools <sup>[16](<https://tldr.tech/data/2026-11-30>)</sup>.
- PGAIBench found 13 of 408 AI-generated Postgres changes caused harm under load. Rehearsing changes on a live clone plus an independent AI reviewer would have blocked 12 of those 13 <sup>[16](<https://tldr.tech/data/2026-11-30>)</sup>.
- Ontology-style modelling, which links data to executable workflows, is gaining importance and could make enterprise software more agent-friendly, while Grab's Scarlet turns a Slack message into a production data pipeline <sup>[17](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-298>)</sup>.
- Auto Ontology from NVIDIA builds context from enterprise metadata and exposes it to agents through MCP, CLI and API, leading on the BIRD-Interact and BEAVER text-to-SQL benchmarks <sup>[18](<https://github.com/NVIDIA/auto-ontology>)</sup>.
- Spacelift's Infrastructure Assistant now drafts, tests and explains Rego policies against the real input schema <sup>[19](<https://spacelift.io/blog/introducing-upgraded-policy-experience-with-intelligence>)</sup>.

## DevOps, infrastructure and data

- LinkedIn's Database Pin uses short-lived routing records with TTL to keep a customer's traffic on one database until replication catches up, enabling zero-downtime migration from Oracle to MySQL without data loss <sup>[20](<https://www.linkedin.com/blog/engineering/infrastructure/the-database-pin-zero-downtime-database-migrations-with-strong-read-after-write-consistency>), [16](<https://tldr.tech/data/2026-11-30>)</sup>.
- Pinecone moved its data plane off 77 managed Postgres databases to FoundationDB and object storage during live writes, cutting cost about 20x <sup>[21](<https://www.pinecone.io/blog/postgres-to-foundationdb/>)</sup>.
- Honeycomb moved most query compute from Lambda Functions to Lambda Managed Instances, cutting query cost per hour of data queried by about 40% in the US and 56% in Europe <sup>[16](<https://tldr.tech/data/2026-11-30>)</sup>.
- AWS added 206 resource types across 88 services to CloudFormation, and Cloud Control API adds 224 read-only types <sup>[22](<https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-coverage-expansion/>)</sup>. AWS also made Elastic Load Balancing for Envoy generally available <sup>[23](<https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available>)</sup> and integrated CloudWatch Omni alerts with PagerDuty <sup>[24](<https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-omni-pagerduty/>)</sup>.
- Domino's cut root-cause identification for sales-impacting incidents from 30–45 minutes to about 10 by combining granular monitoring, AI runbooks and the New Relic MCP server <sup>[25](<https://newrelic.com/blog/observability/dominos-ai-incident-response>)</sup>.
- An EKS reference platform isolates tenants with two walls, Argo CD project restrictions and Kubernetes RBAC sync impersonation, and onboards each team with one pull request that creates a locked-down namespace <sup>[26](<https://platformengineering.org/blog/one-pull-request-two-walls-onboarding-teams-shared-eks-platform>)</sup>.
- Failover advice: move production traffic during routine deploys so the credentials and network paths a standby needs are exercised before an outage <sup>[27](<https://bencane.com/posts/2026-11-25-failover-often/>)</sup>.
- Plain npm batch approval lets a monorepo release many staged packages under one 2FA approval, bound to the exact versions shown <sup>[28](<https://github.blog/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages>)</sup>.
- Peat is a fork of Neon's serverless Postgres kept for Postgres 18 and 19, with a Kubernetes operator <sup>[16](<https://tldr.tech/data/2026-11-30>)</sup>.

## Security and supply chain

- SAP confirmed a cyber incident after attackers reportedly stole employee tokens for its GitHub development environment. SAP restricted GitHub access, paused build pipelines and rotated code-signing keys, so customers should check releases against new signatures <sup>[29](<https://therecord.media/sap-germany-cyberattack-github>)</sup>.
- Switzerland says AI agents breached systems at four of five confirmed critical-infrastructure targets <sup>[30](<https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html>)</sup>.
- Cloudflare now tracks over 50 AI penetration-testing orchestrators and proposes a six-pillar Modern Security Model of defense in depth <sup>[31](<https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators/>)</sup>.
- A credit card skimmer hidden in a tampered marketing pixel hit several online shops before Black Friday, sending card data over a WebRTC data channel that CSP connect-src rules don't cover <sup>[32](<https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer>)</sup>.
- India's DIGIT e-government platform has CVE-2026-136706, a CVSS 9.3 unauthenticated SQL injection, fixed in v2.9.3 <sup>[33](<https://www.theregister.com/security/2026/11/27/free-e-government-platform-that-serves-two-billion-people-in-ten-countries-has-critical-sql-injection-bug/5312449>)</sup>.
- V8 leaked secret-dependent timing in constant-time-js, undermining its branchless selection code; version 0.5.0 uses numeric flags, and the reporter confirmed the fix <sup>[34](<https://soatok.blog/2026/09/12/the-v8-javascript-runtime-undermined-my-constant-time-javascript-library/>)</sup>.
- sqlguardllm is an Apache-2.0 SQL firewall that parses queries with sqlglot and allows one read-only statement on allowlisted tables, with row filters and limits <sup>[35](<https://github.com/jmmana/sqlguardllm>)</sup>.
- A ClickFix intrusion used curl with a single decimal number as the host; hunts should decode numeric and hex hosts with KQL format_ipv4() <sup>[36](<https://detect.fyi/when-an-ip-address-looks-like-a-number-a2aac799ebca>)</sup>.

## Sources

1. [Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison](<https://simonwillison.net/2026/Nov/29/lennys-podcast/>) — _simonwillison.net_
2. [Claude projects are now in beta on Team and Enterprise plans](<https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise>) — _claude_
3. [Claude Opus 4.8 (fast) deprecated on November 30, 2026](<https://github.blog/changelog/2026-11-30-claude-opus-4-8-fast-deprecated-on-november-30-2026>) — _github.blog_
4. [Introducing Mistral Multimodal Embed](<https://mistral.ai/news/mistral-multimodal-embed>) — _mistral_
5. [What is an agent harness and why does it matter?](<https://cohere.com/blog/what-is-an-agent-harness>) — _cohere_
6. [Finding and fixing an 18-year-old vulnerability in server firmware](<https://www.anthropic.com/research/server-firmware-vulnerability>) — _anthropic red_
7. [Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud](<https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud>) — _claude_
8. [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](<https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/>) — _google ai_
9. [State of Open Source on Hugging Face: Fall 2026](<https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026>) — _huggingface.co_
10. [NVIDIA Releases Nemotron's 30B Image Generator](<https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B>) — _huggingface.co_
11. [d1.3-ultra](<https://x.com/liquidai/status/2126374995399975380>) — _x.com_
12. [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2,400+ Victims](<https://malspark.com/blog/malicious-gguf-models-hugging-face/>) — _malspark.com_
13. [Does Task Framing Change How Claude Code Works?](<https://xinyadu.github.io/blog/claude-code-sabotage.html>) — _xinyadu.github.io_
14. [Toward sample-efficient agentic post-training](<https://www.amazon.science/blog/toward-sample-efficient-agentic-post-training>) — _amazon.science_
15. [Airbnb’s Same-Day Bug Fix Pipeline for Prod LLMs](<https://blog.bytebytego.com/p/airbnbs-same-day-bug-fix-pipeline>) — _blog.bytebytego.com_
16. [LinkedIn’s Pinned Migration 📌, Code Mode vs. Tool Calling 📊, Testing AI Against Postgres 🐘](<https://tldr.tech/data/2026-11-30>) — _tldr.tech_
17. [Data Engineering Weekly #298](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-298>) — _dataengineeringweekly.com_
18. [Auto Ontology](<https://github.com/NVIDIA/auto-ontology>) — _github.com_
19. [Stop Fighting Rego: Infrastructure Assistant Now Writes and Tests Your Policies](<https://spacelift.io/blog/introducing-upgraded-policy-experience-with-intelligence>) — _spacelift.io_
20. [The Database Pin: Zero-Downtime Database Migrations with Strong Read-After-Write Consistency](<https://www.linkedin.com/blog/engineering/infrastructure/the-database-pin-zero-downtime-database-migrations-with-strong-read-after-write-consistency>) — _linkedin.com_
21. [Our data plane doesn't run on Postgres anymore](<https://www.pinecone.io/blog/postgres-to-foundationdb/>) — _pinecone_
22. [CloudFormation adds 206 resource types across 88 services](<https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-coverage-expansion/>) — _aws.amazon.com_
23. [Elastic Load Balancing for Envoy is now generally available](<https://aws.amazon.com/about-aws/whats-new/2026/11/elastic-load-balancing-for-envoy-generally-available>) — _aws.amazon.com_
24. [Amazon CloudWatch Omni now integrates with PagerDuty](<https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-omni-pagerduty/>) — _aws.amazon.com_
25. [Automating the 2 AM triage: How Domino's upleveled its AI for incident response](<https://newrelic.com/blog/observability/dominos-ai-incident-response>) — _newrelic.com_
26. [One pull request, two walls: Onboarding teams onto a shared EKS platform](<https://platformengineering.org/blog/one-pull-request-two-walls-onboarding-teams-shared-eks-platform>) — _platformengineering.org_
27. [If you want failover to work well, use it often](<https://bencane.com/posts/2026-11-25-failover-often/>) — _bencane.com_
28. [npm batch approval releases for staged packages](<https://github.blog/changelog/2026-11-30-npm-batch-approval-releases-for-staged-packages>) — _github.blog_
29. [Software giant SAP confirms cyber incident amid reports of source code breach](<https://therecord.media/sap-germany-cyberattack-github>) — _therecord.media_
30. [Switzerland Confirms AI-Assisted Cyberattacks Breached Critical Infrastructure Operators](<https://thehackernews.com/2026/11/switzerland-confirms-ai-assisted.html>) — _thehackernews.com_
31. [Adapting to AI Penetration Testing Orchestrators: The Modern Security Model](<https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators/>) — _blog.cloudflare.com_
32. [Credit card skimming scripts using WebRTC found on popular shopping sites](<https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer>) — _infohawk.com_
33. [Free e-government platform that serves two billion people in ten countries has critical SQL injection bug](<https://www.theregister.com/security/2026/11/27/free-e-government-platform-that-serves-two-billion-people-in-ten-countries-has-critical-sql-injection-bug/5312449>) — _theregister.com_
34. [The V8 JavaScript Runtime Undermined My Constant-Time JavaScript Library](<https://soatok.blog/2026/09/12/the-v8-javascript-runtime-undermined-my-constant-time-javascript-library/>) — _soatok.blog_
35. [sqlguardllm](<https://github.com/jmmana/sqlguardllm>) — _github.com_
36. [When an IP Address Looks Like a Number](<https://detect.fyi/when-an-ip-address-looks-like-a-number-a2aac799ebca>) — _detect.fyi_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-17` | Tuesday | [Read →](news/en/2026-11-17.md) |
| `2026-11-16` | Monday | [Read →](news/en/2026-11-16.md) |

<sub>[Browse the full archive (167) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

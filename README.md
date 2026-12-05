# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-04
<sub>updated 5 December 2026 at 00:00</sub>

## AI models and infrastructure

- Cognition raised more than $3B at a $78B valuation, up from $48B in September; its annualized revenue run rate rose from nearly $900M to over $1.4B and daily merged Devin PRs rose 95% <sup>[1](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>)</sup> <sup>[2](<https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/>)</sup>.
- Baseten raised $3B at $30B in two tranches, and says its annualized run rate tripled since its last raise <sup>[1](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>)</sup>.
- Amazon describes Trainium4 as delivering full value for 4-bit AI, and says AI agents ran hundreds of power-optimization experiments in parallel, cutting a months-long chip tuning task to under a week <sup>[3](<https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted>)</sup>.
- MiniMax released M4, a multimodal model with 2.74 trillion parameters and a 1-million-token context window, live in its API at $0.80 per million input tokens <sup>[4](<https://minimax.io/blog/m4>)</sup>.
- Amazon's Chronos-3 is a time series foundation model that can be steered with natural language; the Chronos family has been downloaded more than 1.3 billion times from Hugging Face <sup>[5](<https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language>)</sup>.
- Prelude 9B is a dense, text-only base model from the OpenEuroLLM consortium, following the Qwen 3 architecture; it is not instruction-tuned or safety-filtered and should not be deployed as a chatbot without fine-tuning <sup>[6](<https://openeurollm.eu/blog/prelude-announcement>)</sup>.
- Decagon's Arcus follows business procedures as reliably as GPT-6.2 Sol and Claude Opus 5.5 at high effort while responding 2 to 3 times faster <sup>[7](<https://decagon.ai/blog/arcus-and-adherence-bench>)</sup>.
- Artificial Analysis Intelligence Index v5 gives 60% of its weight to evaluations with private test sets or held-out answers, split equally across coding, science, knowledge work and general capability <sup>[8](<https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/>)</sup>.

## Developer tools and AI coding agents

- Copilot server-to-server authentication is now generally available: services built with the Copilot SDK can use short-lived GitHub App installation tokens, with usage billed to the organization where the app is installed <sup>[9](<https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/>)</sup>.
- Copilot code review now adds dependency vulnerability and license compliance scans in public preview, flagging risky packages in the pull request that adds them <sup>[10](<https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/>)</sup>.
- The Copilot usage metrics API now reports per-user pull request activity, including how many PRs were created, reviewed and merged, and how many involved Copilot cloud agent or Copilot code review <sup>[11](<https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/>)</sup>.
- Repository code coverage view is in public preview in GitHub Code Quality, showing default-branch line coverage over time against an optional display-only target <sup>[12](<https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/>)</sup>.
- VS Code's November releases add Browser Use in preview, letting Copilot drive the default Chrome or Edge browser, including existing signed-in sessions <sup>[13](<https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/>)</sup>.
- The pull request Overview page gained merge-queue removal from the header and clearer review readiness and merge confirmation behavior <sup>[14](<https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/>)</sup>.
- Video.js now merges only code from its own people and agents and asks outside contributors to file issues instead, after finding nearly every external PR to Video.js 10 was AI-written <sup>[15](<https://videojs.org/blog/closing-external-pull-requests>)</sup>.
- Shopify's Cyber Chaos Monkey is an agentic red-teaming system: frontier models plan the engagement in a Discovery mode, a Sandbox mode executes it, and a second agent on a different model reads all logs to enforce the rules of engagement <sup>[16](<https://shopify.engineering/cyber-chaos-monkey>)</sup>.
- ArkType 3.0 can precompile each schema into a standalone validator, beating Zod 4 in all 32 benchmark scenarios by a median of 15x, and ships an agent skill for Zod migrations <sup>[17](<https://arktype.io/docs/blog/3.0>)</sup>.

## Security and static analysis

- CodeQL 2.27.5 adds detection for unsafe deserialization in Rust and tracks input to MCP servers in JavaScript, TypeScript and Python <sup>[18](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>)</sup>.
- CodeQL 2.27.6 updates the bundled JDK to Temurin jdk-25.0.5.1+2 to mitigate Java4Shell (CVE-2026-114938) <sup>[18](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>)</sup>.
- AWS MadPot recorded about 800% growth in exploit attempts against known vulnerabilities in AI systems between Q1 and Q3 2026, versus about 80% for other technologies; median time for an exploit to reach a new AI sensor fell from 19.5 hours in 2024 to 107 minutes, with inference servers, model gateways and MCP servers as main targets <sup>[19](<https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>)</sup>.
- Malicious MCP servers posing as Lighter and Aster trading tools, planted in 36 GitHub repositories, start the Beretta stealer when added to Claude, Cursor or Cline; GitHub removed 17 of them by November 26 <sup>[20](<https://apiiro.com/blog/malicious-mcp-servers-miou>)</sup>.
- Chainguard found a Sigstore bug that accepted the Ed25519 identity point as a public key, letting attackers forge signatures indefinitely from one stolen OIDC token; fixes shipped across Go, Rust and Python on November 22 <sup>[21](<https://www.chainguard.dev/unchained/no-not-rsa-2048-the-small-order-ed25519-bug-that-made-sigstore-certificates-last-forever>)</sup>.
- ByteRay published 251 wolfSSL advisories, 6 Critical and 40 High, mostly triggered by options off by default; defenders should audit enabled build options and rotate keys made on affected devices <sup>[22](<https://blog.byteray.co.uk/blog/wolfssl-251-advisories-review.html>)</sup>.
- Perplexity detailed how it blocked an autonomous AI attacker using the open-source Cairn harness: its fetcher resolves hostnames at connect time and blocks private and link-local destinations <sup>[23](<https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker>)</sup>.
- ONCD, NSA and CISA said recent AI-lab findings affecting some cryptography pose no immediate or widespread threat, and pushed a faster hardening effort under Executive Order 14412 <sup>[24](<https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>)</sup>. Docker is extending hybrid post-quantum key exchange to its remaining endpoints, starting with Docker Hub pulls <sup>[25](<https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/>)</sup>.

## Cloud, infrastructure and DevOps

- GKE clusters can now scale to 5,000 nodes in under five minutes without a support ticket <sup>[26](<https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes/>)</sup>.
- Cloudflare's workerd can form an experimental cluster on your own infrastructure, with Durable Object data stored in a shared R2, S3 or GCS bucket <sup>[27](<https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects>)</sup>.
- Kubernetes Pressure Stall Information shows how long workloads wait for CPU, which CPU utilization alone hides <sup>[28](<https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/>)</sup>.
- Playwright API tests can gate canary promotion by checking real responses, catching behavioral bugs that metrics miss <sup>[29](<https://cloudnativenow.com/contributed-content/playwright-api-testing-for-canary-rollouts-gating-promotion-on-real-api-checks/>)</sup>.
- AWS Assurance is generally available as an AI-powered compliance service mapping evidence to more than 15 frameworks, including SOC 2 and FedRAMP, and exposes an MCP server for AI agents <sup>[30](<https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/>)</sup>.

## Agents and practical tooling

- Lauren Tan and Matt Palmer discuss Grok Bot 1.0, a bot that joins Slack threads and meetings and picks up work afterward, based on giving it access to team knowledge bases <sup>[31](<https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/>)</sup>.
- Strands Factory triages issues, reproduces bugs and opens tested pull requests through durable agent sessions, separating credentials and memory from the sandbox that runs commands; its GitHub agent works through forks with human approval before merge <sup>[32](<https://strandsagents.com/blog/introducing-strands-factory/>)</sup>.
- Gemini API developers can change system instructions or tools mid-conversation without invalidating the prompt cache <sup>[33](<https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/>)</sup>.
- Elastic Inference Service now offers NVIDIA Nemotron 3 Ultra, Nano, 3.5 Lightning and 3.5 Super VL across all Elastic cloud regions, selectable in Agent Builder without separate serving or API keys <sup>[34](<https://www.elastic.co/blog/nvidia-nemotron-elastic-inference-service>)</sup>.
- A veteran product design engineer wrote over 300,000 lines of code with agents in five months; agents handled routine work but needed constant steering on core logic <sup>[35](<https://drawsolve.com/blog/building-with-ai>)</sup>.
- Flagsmith is an open-source feature management platform with remote configuration and A/B testing, self-hostable, with SDKs for over 15 languages and OpenFeature integration <sup>[36](<https://github.com/Flagsmith/flagsmith>)</sup>.
- RedWitness is an open-source AI penetration testing platform for prompt injection, jailbreaks, data leaks and poisoned MCP tools in LLM apps, RAG pipelines and agents <sup>[37](<https://github.com/capture0x/redwitness>)</sup>.

## Sources

1. [\[AINews\] Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot!](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>) — _latent.space_
2. [Cognition reaches $78B valuation just 3 months after hitting $48B](<https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/>) — _techcrunch.com_
3. [AWS Trainium4 delivers the full value of 4-bit AI, with almost nothing wasted](<https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted>) — _amazon.science_
4. [MiniMax M4](<https://minimax.io/blog/m4>) — _minimax.io_
5. [Introducing Chronos-3: Steering forecasts with natural language](<https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language>) — _amazon.science_
6. [Prelude 9B: the first open model from OpenEuroLLM](<https://openeurollm.eu/blog/prelude-announcement>) — _openeurollm.eu_
7. [Introducing Arcus, a new frontier model for customer conversations, and adherence-bench](<https://decagon.ai/blog/arcus-and-adherence-bench>) — _decagon.ai_
8. [Inside Artificial Analysis v5: How the AI Leaderboard Got Rebuilt](<https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/>) — _latent.space_
9. [GitHub Copilot server-to-server authentication is now generally available](<https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/>) — _github.blog_
10. [Copilot code review: Dependency vulnerability and license compliance scans](<https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/>) — _github.blog_
11. [Copilot usage metrics API adds user pull request activity](<https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/>) — _github.blog_
12. [Repository code coverage view is now in public preview](<https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/>) — _github.blog_
13. [GitHub Copilot in VS Code, November 2026 releases](<https://blog.github.com/changelog/2026-12-04-github-copilot-in-visual-studio-code-november-2026-releases/>) — _github.blog_
14. [Pull request Overview updates for comments and reviews](<https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/>) — _github.blog_
15. [Why We're Closing Pull Requests on Video.js](<https://videojs.org/blog/closing-external-pull-requests>) — _videojs.org_
16. [Cyber Chaos Monkey: Staying Ahead of Security Threats With AI Threats](<https://shopify.engineering/cyber-chaos-monkey>) — _shopify.engineering_
17. [Announcing ArkType 3.0](<https://arktype.io/docs/blog/3.0>) — _arktype.io_
18. [CodeQL 2.27.5/6 improves precision and updates bundled JDK](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>) — _github.blog_
19. [New AWS research shows that AI systems are the fastest-growing target for threat actors](<https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>) — _aboutamazon.com_
20. [Your Coding Agent Started the MCP Server. The Server Started a Stealer](<https://apiiro.com/blog/malicious-mcp-servers-miou>) — _apiiro.com_
21. [No, not RSA-2048: The small-order Ed25519 bug that made Sigstore certificates last forever](<https://www.chainguard.dev/unchained/no-not-rsa-2048-the-small-order-ed25519-bug-that-made-sigstore-certificates-last-forever>) — _chainguard.dev_
22. [251 Advisories in wolfSSL, the TLS Library Inside Billions of Devices](<https://blog.byteray.co.uk/blog/wolfssl-251-advisories-review.html>) — _blog.byteray.co.uk_
23. [How Perplexity defended against an autonomous AI attacker](<https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker>) — _perplexity.ai_
24. [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](<https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>) — _cisa.gov_
25. [Docker and the move to post-quantum cryptography](<https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/>) — _docker.com_
26. [Announcing GKE self-service scaling to 5,000 nodes, in five minutes or less](<https://cloud.google.com/blog/products/containers-kubernetes/fast-self-service-gke-scaling-to-5000-nodes/>) — _cloud.google.com_
27. [Self-Host Workers and Durable Objects with workerd Clustering](<https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects>) — _developers.cloudflare.com_
28. [Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention](<https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/>) — _kubernetes.io_
29. [Playwright API Testing for Canary Rollouts: Gating Promotion on Real API Checks](<https://cloudnativenow.com/contributed-content/playwright-api-testing-for-canary-rollouts-gating-promotion-on-real-api-checks/>) — _cloudnativenow.com_
30. [Announcing AWS Assurance, an AI-powered compliance service for continuous monitoring and audit readiness](<https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/>) — _aws.amazon.com_
31. [Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI](<https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/>) — _latent.space_
32. [Strands Factory: How We Build Software with Autonomous Agents](<https://strandsagents.com/blog/introducing-strands-factory/>) — _strandsagents.com_
33. [Introducing mid-conversation instructions in the Gemini API](<https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/>) — _blog.google_
34. [NVIDIA Nemotron is now available in Elastic Inference Service (EIS)](<https://www.elastic.co/blog/nvidia-nemotron-elastic-inference-service>) — _elastic.co_
35. [5 Months Building With AI: Both the Doomers & Hype Crowd Are Wrong](<https://drawsolve.com/blog/building-with-ai>) — _drawsolve.com_
36. [Flagsmith](<https://github.com/Flagsmith/flagsmith>) — _github.com_
37. [RedWitness](<https://github.com/capture0x/redwitness>) — _github.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-20` | Friday | [Read →](news/en/2026-11-20.md) |

<sub>[Browse the full archive (171) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

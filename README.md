# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-18
<sub>updated 19 December 2026 at 00:00</sub>

## Models and AI research

- Anthropic announced Claude Conjectures, an 11-week campaign applying Claude agents to public genomic and protein data: about 2.3 million estimated research leads were generated, 60,000 were posted for human review, and 270 were manually curated for the study <sup>[1](<https://latent.space/p/ainews-claude-conjectures/>)</sup>.
- OpenAI reports that, excluding bulk workflows, the number of research design decisions made by Codex rose 16× from April to November, and it studies how human researchers oversee those agent-made decisions <sup>[2](<https://openai.com/index/human-oversight-of-ai-research>)</sup>.
- OpenAI and Etched report that its models wrote a numerically accurate Kimi-K3 Gated MLA kernel for Etched hardware, reaching 97% of roofline in 28 hours, and improved prefill and decode performance of already optimized models on that hardware <sup>[3](<https://openai.com/index/faster-inference-with-etched>)</sup>.
- OpenAI released GPT-Live-1.2, a full-duplex voice model that can listen, speak and see at once with native live video and screen sharing; it is now the default voice model for Plus, Pro, Business and Enterprise users in ChatGPT <sup>[4](<https://openai.com/index/introducing-gpt-live-1-2>)</sup>.
- Meta released Muse Realtime Voice, a speech-to-speech model for voice agents that keeps the conversation going while a Muse text model or the developer's own agent handles work in the background <sup>[5](<https://research.meta.ai/blog/muse-realtime-voice>)</sup>.
- Thinking Machines described Inkling Interaction, a real-time model that follows what a user sees, says and does, can interject or stay quiet, and runs background tasks while it keeps listening and speaking <sup>[6](<https://thinkingmachines.ai/news/inkling-interaction/>)</sup>.
- Google's Gemini Helium is generally available in GitHub Copilot on paid plans with usage-based billing, aimed at tool-assisted, multistep agentic coding <sup>[7](<https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/>)</sup>.
- Google's Tunix fine-tuning of Gemma 4 31B with GRPO on TPUs cut mean thinking tokens by 44.4% and multi-turn latency by 26.4% for BigQuery conversational analytics while improving execution accuracy <sup>[8](<https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/>)</sup>.

## Developer tools and coding agents

- GitHub fixed a Copilot usage-metrics bug that counted VS Code agent edits twice; from reports dated December 11, 2026 each edit counts once under agent_edit, so overall loc_added_sum, loc_deleted_sum and user_initiated_interaction_count totals will drop <sup>[9](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>)</sup>.
- GitHub's usage metrics API now exposes the last known Copilot app version per user (totals_by_copilot_app.last_known_app_version), useful for tracking rollouts and finding users on older versions; there is no backfill <sup>[10](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>)</sup>.
- GitHub Copilot Fusion selects the model or combination of models per task at the effort level the user chooses, and GitHub reports 58% lower cost than Opus 5.5 Max with Claude Code and 41% lower energy <sup>[11](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub also announced the Copilot SDK with decision models and programmatic tool calling, both in public preview, for building software factories that run agent workflows around the clock <sup>[11](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub AI Scan now flags selected weak and classical cryptography uses in code scanning alerts to help plan a post-quantum migration; in public preview and on by default on GitHub.com <sup>[12](<https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/>)</sup>.
- GitHub Apps added workload federation for Actions workflows (public preview): a workflow's OIDC token can authenticate as an app, removing the need to store and rotate app private keys in secrets <sup>[13](<https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/>)</sup>.
- Simon Willison released llm-openai-via-codex 0.1a1, a fixed plugin that uses an existing Codex/ChatGPT session to access OpenAI models billed to that subscription <sup>[14](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>)</sup>.
- Devin reports that, on its harness, Gemini 4 Neon scored similarly to Opus 5.5 on coding benchmarks but had better task completion and fewer scope-overreach complaints in asynchronous sessions, while Opus stayed stronger on verification and UI work <sup>[15](<https://devin.ai/blog/neon-vs-opus>)</sup>.
- OpenAI describes how Intelligent UI in ChatGPT compiles each response into a program on the server and renders it with a client runtime, moving beyond Markdown <sup>[16](<https://openai.com/index/how-we-built-intelligent-ui>)</sup>.
- A designer's observation on AI design tools: they generate broad, complex features first, so designers increasingly remove features rather than build from an MVP <sup>[17](<https://simonwillison.net/2026/Dec/18/hang-xu/>)</sup>.

## Infrastructure, DevOps and security

- Cilium 1.20.6 fixes DNS policy stalls when many hostnames resolve to few IPs, a brief startup disruption to service traffic, stale Hubble flow log fields, and BGP advertisements on multi-interface hosts <sup>[18](<https://github.com/cilium/cilium/releases/tag/v1.20.6>)</sup>.
- Redis confirmed a breach: an attacker used stolen GitHub tokens to push malicious workflows into nine repositories and took 8.4 MB of backups from 26 entry-level databases; Redis revoked tokens, disabled Actions in affected repos and replaced its Open Source package signing key, with no confirmed package tampering so far <sup>[19](<https://www.scworld.com/brief/redis-reports-security-breach-involving-github-repositories-and-backup-data>), [20](<https://redis.io/blog/security-incident-redis-development-systems-122026/>)</sup>.
- A 1Password November incident started with a fake recruiter's coding challenge that led to a stolen GitHub token and an unreviewed release deployed to production; 1Password now blocks inbound remote access to corporate devices and limits release tags to approved automation behind PR review <sup>[21](<https://1password.com/blog/security-incident-root-cause-remediation-nov-2026>)</sup>.
- Citizen Lab reconstructed BADFRIEND, a zero-click Candiru exploit chain on Android WeChat built from six logic bugs; users should update to WeChat 8.0.80 or later, and developers bundling SQLCipher should upgrade to 4.15.0 (CVE-2026-51936) <sup>[22](<https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/>)</sup>.
- Eclypsium documents Linux PAM backdoors on network-edge and jump hosts and how to find them: grep /etc/pam.d for pam_exec/expose_authtok, check /etc/ld.so.preload, verify modules with rpm -V pam or dpkg --verify, and remove backdoors before resetting passwords <sup>[23](<https://eclypsium.com/blog/linux-pam-backdoors-network-edge/>)</sup>.
- CERT Polska used kosa, a Codex CLI plugin, to find 44 CVEs in CSIRT tools, with fixes in RT 5.0.11/6.0.4, MISP 2.5.52, nginx 1.30.7/1.31.9 and MWDB Core 2.19.0 <sup>[24](<https://cert.pl/en/posts/2026/12/csirt-bughunting>)</sup>.
- PgBouncer 1.26.2 fixes 10 CVEs, including a flaw that allowed login as roles with expired or no passwords via md5 when auth_query returned NULL <sup>[25](<https://www.pgbouncer.org/changelog.html#pgbouncer-126x>)</sup>.
- Go 1.26.12 and 1.27.5 check Ed25519 plus ML-DSA-44 signatures in the Checksum Database and send X25519MLKEM768 and P-384 key shares by default; the Go team measured a 110% to 175% client CPU increase per handshake against servers without post-quantum support <sup>[26](<https://go.dev/blog/go-256ecc-pqc>)</sup>.
- Unit 42 tied 16 typosquatted Open VSX Solidity extensions to one campaign that used an Ethereum smart contract transaction to publish its C2 URL on Windows <sup>[27](<https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/>)</sup>.
- The Hacker News reported that attackers copied files from a US Justice Department emergency alert system via the NemesIIS IIS/ASP.NET flaw (CVE-2026-142748, patched December 8); Microsoft recommends patching, rebooting and replacing stolen machine keys <sup>[28](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>)</sup>.

## Data engineering and platforms

- Databricks open-sourced Unity Ontology, a context layer for data previously known as Genie Ontology, as it goes further into enterprise agents <sup>[29](<https://latent.space/p/databricks-unity-ontology/>)</sup>.
- Data Engineering Weekly's 2027 predictions argue that data architecture must shift from manually orchestrated pipelines to continuously maintained systems, as AI agents become the primary consumers of enterprise data <sup>[30](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>)</sup>.
- New Relic Federated Logs reached general availability and keeps log data in the customer's own cloud account and region while remaining queryable; AWS is supported at launch, with GCP and Azure to follow <sup>[31](<https://newrelic.com/blog/news/federated-logs-data-residency>)</sup>.
- Docker described its 2026 Docker Hub work, aimed at helping developers and agents find trustworthy software and get it running quickly <sup>[32](<https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/>)</sup>.

## AI in the wider industry

- Nvidia proposed revenue-sharing terms to cloud providers for Vera Rubin 200 chips, taking roughly the first $5 per hour of price under multi-year commitments, currently for non-US shipments only <sup>[33](<https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?amp%3Butm_source=tldrnewsletter>)</sup>.
- A German podcast forecast that AI will become noticeably more expensive for end customers rather than cheaper as providers must operate more economically <sup>[34](<https://ai-first.ai/podcast/ki-prognosen-2027>)</sup>.
- Gilad Edelman argues that undisclosed AI-generated submissions in literary publishing undermine the credibility of journals and publishers and disadvantage writers who do the work themselves <sup>[35](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>)</sup>.
- Anthropic and Microsoft have reportedly begun advocating for regulations that would make it harder to access open models, while open models are increasingly viable substitutes for frontier models in many use cases <sup>[36](<https://blog.pragmaticengineer.com/the-pulse-anthropic-microsoft-teaming-up-to-stop-capable-open-models/>)</sup>.

## Sources

1. [\[AINews\] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads](<https://latent.space/p/ainews-claude-conjectures/>) — _latent.space_
2. [Staying in the loop: Measuring human oversight of agent-mediated AI research](<https://openai.com/index/human-oversight-of-ai-research>) — _openai.com_
3. [From better models to faster inference with Etched](<https://openai.com/index/faster-inference-with-etched>) — _openai.com_
4. [Introducing GPT-Live-1.2 with full-duplex video](<https://openai.com/index/introducing-gpt-live-1-2>) — _openai.com_
5. [Meta's Muse Realtime Voice](<https://research.meta.ai/blog/muse-realtime-voice>) — _research.meta.ai_
6. [Inkling Interaction](<https://thinkingmachines.ai/news/inkling-interaction/>) — _thinkingmachines.ai_
7. [Gemini Helium in GitHub Copilot](<https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/>) — _github.blog_
8. [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](<https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/>) — _google ai_
9. [Corrected VS Code agent counts in Copilot usage metrics](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>) — _github.blog_
10. [GitHub Copilot app versions now available in the usage metrics API](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>) — _github.blog_
11. [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>) — _github.blog_
12. [AI Scan adds alerts for weak and classical cryptography](<https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/>) — _github.blog_
13. [GitHub Apps now trust Actions workflows as credentials](<https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/>) — _github.blog_
14. [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) — _simonwillison.net_
15. [Neon vs Opus: we measured what benchmarks can't tell you](<https://devin.ai/blog/neon-vs-opus>) — _devin.ai_
16. [How we built Intelligent UI in ChatGPT](<https://openai.com/index/how-we-built-intelligent-ui>) — _openai.com_
17. [Quoting Hang Xu](<https://simonwillison.net/2026/Dec/18/hang-xu/>) — _simonwillison.net_
18. [Cilium 1.20.6 (GitHub Release)](<https://github.com/cilium/cilium/releases/tag/v1.20.6>) — _github.com_
19. [Redis reports security breach involving GitHub repositories and backup data](<https://www.scworld.com/brief/redis-reports-security-breach-involving-github-repositories-and-backup-data>) — _scworld.com_
20. [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](<https://redis.io/blog/security-incident-redis-development-systems-122026/>) — _redis.io_
21. [November 2026 security incident: Root cause and remediation](<https://1password.com/blog/security-incident-root-cause-remediation-nov-2026>) — _1password.com_
22. [BADFRIEND: A Look at Candiru's In-the-Wild Zero-Click Exploit Against Android WeChat Users](<https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/>) — _citizenlab.ca_
23. [Linux PAM Backdoors at the Network Edge and How to Find Them](<https://eclypsium.com/blog/linux-pam-backdoors-network-edge/>) — _eclypsium.com_
24. [Finding vulnerabilities in CSIRT tools with kosa](<https://cert.pl/en/posts/2026/12/csirt-bughunting>) — _cert.pl_
25. [PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'](<https://www.pgbouncer.org/changelog.html#pgbouncer-126x>) — _pgbouncer.org_
26. [Go, 256-bit ECC, and Post-Quantum Cryptography](<https://go.dev/blog/go-256ecc-pqc>) — _go.dev_
27. [Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2](<https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/>) — _unit42.paloaltonetworks.com_
28. [Hackers Breach US Justice Department Emergency Alert System Using AI-Assisted Attack Tools](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>) — _thehackernews.com_
29. [The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology](<https://latent.space/p/databricks-unity-ontology/>) — _latent.space_
30. [DEW 2027 Predictions — The Year the Data Architecture Changes](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>) — _dataengineeringweekly.com_
31. [New Relic Federated Logs: Data Residency](<https://newrelic.com/blog/news/federated-logs-data-residency>) — _newrelic.com_
32. [What we shipped on Docker Hub in 2026](<https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/>) — _docker.com_
33. [Nvidia Proposes New Revenue-Sharing Terms to Cloud Providers](<https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
34. [KI Prognosen 2027](<https://ai-first.ai/podcast/ki-prognosen-2027>) — _ai first podcast_
35. [Quoting Gilad Edelman](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>) — _simonwillison.net_
36. [Anthropic & Microsoft teaming up to stop capable open models?](<https://blog.pragmaticengineer.com/the-pulse-anthropic-microsoft-teaming-up-to-stop-capable-open-models/>) — _blog.pragmaticengineer.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2026-12-18` | Friday | [Read →](news/en/2026-12-18.md) |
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

<sub>[Browse the full archive (183) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

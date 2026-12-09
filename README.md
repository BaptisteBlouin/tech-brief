# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-08
<sub>updated 9 December 2026 at 00:01</sub>

## AI models and research

- NeurIPS 2026 is underway in Sydney with 30,709 main-track submissions, up 42% from last year <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. A latent.space episode collected the picks of several researchers for standout papers, including Recursive Language Models, where the model gets a REPL and can write code to inspect long inputs and call itself on smaller pieces <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. Other highlighted papers include Finetuning with Sampling, which adapts expert examples to look more like the model's own outputs before supervised fine-tuning <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>, and LeJEPA, which learns representations by predicting one view of an input from another in embedding space with a Gaussian target distribution <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.
- Anthropic's Usage Policy will now prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on <sup>[2](<https://simonwillison.net/2026/Dec/8/anthropic/>)</sup>.
- Vega, from Niantic Spatial (a Niantic spinout), turns photos and sensor data into an accurate 3D map of the real world much faster than before, aimed at helping machines navigate physical space <sup>[3](<https://www.technologyreview.com/2026/12/08/1151617/creator-pokemon-go-ai-model-real-world/>)</sup>.
- Nano Banana 3 from Google DeepMind isolates individual objects for editing while the rest of the scene stays intact, adds transparent backgrounds, more consistent characters, and edits that hold over many turns <sup>[4](<https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/>)</sup>.
- Meta's Mini-Frontier-Lab is a benchmark of 29 tasks testing whether AI agents can do the work of training language models, from training to serving <sup>[5](<https://github.com/facebookresearch/Mini-Frontier-Lab>)</sup>.
- Reports that OpenAI is routing some Codex users to an unannounced "Astra Next" model, reportedly 30-50% faster than GPT-6.2 Astra on tasks, mainly through token efficiency <sup>[6](<https://www.testingcatalog.com/openai-routes-some-codex-users-to-gpt-6-3-astra/>)</sup>.
- A post on writing evaluation by time-travel: agents answer time-bound questions by searching archived web pages under a date cutoff, with a grader scoring answers against what happened, to post-train forecasting models <sup>[7](<https://latent.space/p/time-travel/>)</sup>.
- Benjamin Todd argues rapid progress is happening even on tasks people call unverifiable, since verifiability is a matter of degree and standard techniques still work, only more slowly <sup>[8](<https://benjamintodd.org/p/verifiable-tasks>)</sup>.
- Vitalik Buterin examines an AI-discovered sub-n-log-n multiplication algorithm, discussing what makes such results "galactic" and their cryptographic implications <sup>[9](<https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>)</sup>.

## Agents, tooling and developer workflows

- Anthropic's Workload Authorization Grant (WAG), an open standard built on OAuth co-authored by Anthropic, gives each agent its own short-lived, traceable credential with scoped access; it is supported in Claude Tag and Claude Managed Agents in beta <sup>[10](<https://claude.com/resources/articles/workload-authorization-grant>)</sup>.
- Claude Tag is generally available in Slack, where you can tag @Claude in a thread or have it monitor a channel; more than 20,000 organizations use it weekly, and Enterprise admins get delegated administration and a beta Claude Tag API <sup>[11](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>)</sup>.
- Claude's QuickBooks plugin lets business owners categorize transactions, reconcile accounts and draft invoice reminders, with changes reviewed before they're saved; it is the first time Intuit lets customers work directly in their general ledger through an AI partner <sup>[12](<https://claude.com/resources/articles/intuit-quickbooks-in-claude>)</sup>.
- Grok Build (formerly Cursor) made its Cloud Agents multiplayer by default: teammates can mention @Build in Slack, GitHub or Jira to add context or steer the agent mid-task <sup>[13](<https://cursor.com/changelog/multiplayer-slack>)</sup>.
- Simon Willison's LLM CLI gained reasoning support, displaying reasoning tokens as grey text on stderr and exposing them via the Python API, both introduced in LLM 0.32 <sup>[14](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>. The new `llm openai endpoint` command runs prompts against any OpenAI-compatible endpoint, such as a local llama-server, and can run without installation via uvx <sup>[14](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.
- NightFalcon, an open-source harness from Intuit built with OpenAI's cybersecurity team, runs a nine-phase adversarial code review inside Claude Code, Codex or Cursor, with blind debate and generated proofs-of-concept for each finding; the authors suggest three or four runs to weed out false positives <sup>[15](<https://github.com/intuit/NightFalcon>)</sup>.
- A method for running Aider in Docker Sandboxes: use `--clone` so writes made inside the sandbox don't reach the host repo (a post-commit hook written in direct mode ran on the host at the next commit), with the API key stored via `sbx secret set` and never entering the sandbox <sup>[16](<https://www.docker.com/blog/docker-sandboxes-aider/>)</sup>.
- Coding agents can push coverage to 90-95%, but mutation testing shows surviving mutants fell from 566 to 110 while the extra Go tests grew to 11,938 lines <sup>[17](<https://varoa.net/2026/12/07/are-your-tests-slop.html>)</sup>.

## LLM inference, data and infrastructure

- vLLM sleep mode now leaves the trainer the whole GPU: retained memory during sleep drops from 16,730 MiB to 3 MiB, avoiding restarts and speeding wake times, in partnership with NVIDIA and Alibaba Cloud <sup>[18](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>)</sup>.
- Pinecone's pg_pinecone deploys on Render in one click with Postgres 18 preloaded; its index is about 15 times smaller than a pgvector HNSW index (halfvec) on a 1-million-vector benchmark, with faster results at the same recall; the extension is Apache 2.0 <sup>[19](<https://www.pinecone.io/blog/pg-pinecone-render/>)</sup>.
- Google's Splash Attention optimization on Ironwood (TPU v7x) uses standard JAX primitives and XLA co-design instead of custom kernels, reaching up to 1.10x over specialized kernels on MHA benchmarks and a 1.15x geomean across 20 attention workloads <sup>[20](<https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/>)</sup>.
- Google AI Edge brings on-device structured decisions (Boolean, Choice, Score) via single-pass scoring: ML Kit GenAI Decisions API (Alpha) via Gemini Nano on Android, and MediaPipe Decision Maker with .litertlm models across iOS, macOS, Windows, Linux and Web <sup>[21](<https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/>)</sup>. MedGemma 2 E4B runs offline on Google AI Edge with INT4 quantization at about 4-5 GB active RAM <sup>[22](<https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/>)</sup>.
- A test on Qwen4 found non-deterministic outputs at temperature 0: sparse attention and block-order changes from token 2,052 produce floating-point differences that alter expert paths, and determinism fixes only partly worked with prefix caching <sup>[23](<https://siddhantkhare.com/writing/nine-strange-things-qwen4-did>)</sup>.
- A proposed fix for multi-lookalike RAG and search: DuckDB 2.0 added custom third-party extension repositories via CREATE EXTENSION REPOSITORY, verified by cryptographic signatures, letting publishers control versions and releases <sup>[24](<https://duckdb.org/2026/12/08/create-extension-repository.html>)</sup>.
- Cloudflare will share site and page insights with search and AI services on every site from January 15, 2027, via an opt-out dashboard switch, after a pilot in which OpenAI indexed hundreds of millions of previously unseen pages <sup>[25](<https://blog.cloudflare.com/ai-discovery/>)</sup>.
- Apify paid developers over $2 million in October, four times the amount a year earlier; the episode covers agent payments via x402 and the Machine Payments Protocol <sup>[26](<https://latent.space/p/apify/>)</sup>.

## Security and infrastructure

- Hugging Face will rotate SSH host keys for hf.co, ssh.hf.space and ssh.hf.jobs on December 9, 2026 at 09:00 UTC, adding post-quantum host keys <sup>[27](<https://huggingface.co/blog/ssh-post-quantum>)</sup>. The change also removes acceptance of RSA signatures using SHA-1 (`ssh-rsa`); RSA keys still work with SHA-2 signatures supported by OpenSSH clients since 7.2. Git remotes over SSH and CI or automation using SSH are affected <sup>[27](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.
- HashiCorp's release keys were stolen: two bot accounts pushed malicious branches to 12 repositories including Vault, Packer and the AWS, Google and Azure Terraform providers, where workflows and Go tests stole CI/CD secrets and cloud tokens; no malicious code reached default branches or releases <sup>[28](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>)</sup>.
- CVE-2026-145693, a CVSS 9.3 XSS flaw in on-premises Exchange Outlook Web Access, is under active attack with no patch; re-enabling a May mitigation is the only option, and Exchange 2016 and 2019 won't get fixes <sup>[29](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>)</sup>.
- Mixpanel suffered a breach through a media-upload flaw in third-party open-source software, starting November 26; it rotated internal credentials, revoked OAuth access and signed out all users, and a subset of customers is affected <sup>[30](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>)</sup>.
- An RCE in Google Formbox via server-side template injection let the researcher reach a cloud service account; Google fixed it and paid a $75,000 bounty <sup>[31](<https://simonkoeck.com/writeups/google-formbox-django-template-rce>)</sup>.
- A critical TeamViewer RCE chain affects TeamViewer Remote, Tensor and ONE; the vendor has no evidence of exploitation, and users who can't update immediately should disable the software <sup>[32](<https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/>)</sup>. CISA reports exploitation of two critical PingIDM flaws, CVE-2026-80325 and CVE-2026-80326 <sup>[33](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>)</sup>.
- Lenovo ThinkPad USB-C dock firmware is unsigned and has an unauthenticated manufacturing mode that can turn the dock into a rogue HID keyboard; no fix had shipped as of the December 5 disclosure <sup>[34](<https://labs.infoguard.ch/posts/lenovo_docking_station_persistence/>)</sup>.
- Check Point found infostealers hidden in browser extensions installed through Chrome Developer mode, targeting Roblox players and stealing sessions for AI services including platform.openai.com and console.anthropic.com; admins should block unpacked extension installs and rotate AI API keys for affected users <sup>[35](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>)</sup>.
- GitHub's Dependabot alerts now pause on repositories with no activity in the past year; alerts are archived, not deleted, and return on any push <sup>[36](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>)</sup>. Dependabot self-hosted runners will require Docker Engine 23.0.0 or higher from February 1, 2027 <sup>[37](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>)</sup>.
- Secret scanning alerts now cover GitHub Actions workflow logs (GA), flagging supported secrets, though they don't remove them from logs, so credentials must be rotated <sup>[38](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>)</sup>. The `gh secure` CLI extension checks and configures five baseline protections on public repos: branch protection, private vulnerability reporting, secret scanning with push protection, Dependabot, and CodeQL <sup>[39](<https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/>)</sup>.
- Secret scanning adds a Lightfield detector and reduces Google false positives by excluding non-secret API keys published in Google Cloud SDK tooling <sup>[40](<https://blog.github.com/changelog/2026-12-08-secret-scanning-adds-lightfield-cuts-google-false-positives-ga/>)</sup>.
- Secret scanning custom pattern dry runs are now generally available via REST API, letting you test up to 100 unpublished patterns against selected repositories <sup>[41](<https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/>)</sup>.
- A Magecart kit on Magento stores edits the Content Security Policy instead of removing it, adding its own hosts; Report URI advises keeping a known-good CSP copy and alerting on changes <sup>[42](<https://blog.report-uri.com/attackers-arent-removing-your-csp-theyre-editing-it>)</sup>.
- Intuit's NightFalcon review harness and a Meta-style benchmark aside, PerspectiveGraph maps attacker routes from the internet through over-broad permissions to sensitive data, and fails a pull request only when a change opens or eases a route <sup>[43](<https://github.com/luiacuaniello/perspectivegraph>)</sup>.

## Sources

1. [\[AINews\] Top 100 Papers of 2026 and NeurIPS 2026 field report](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>) — _latent.space_
2. [Quoting Anthropic](<https://simonwillison.net/2026/Dec/8/anthropic/>) — _simonwillison.net_
3. [The creator of Pokémon Go has built an AI model that mirrors the real world](<https://www.technologyreview.com/2026/12/08/1151617/creator-pokemon-go-ai-model-real-world/>) — _technologyreview.com_
4. [Nano Banana 3 brings precise creative control to your images](<https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/>) — _deepmind.google_
5. [Meta's Mini-Frontier-Lab](<https://github.com/facebookresearch/Mini-Frontier-Lab>) — _github.com_
6. [OpenAI routes some Codex users to GPT 6.3 Astra](<https://www.testingcatalog.com/openai-routes-some-codex-users-to-gpt-6-3-astra/>) — _testingcatalog.com_
7. [How Web Time Travel Helps Post-Train Models in Forecasting](<https://latent.space/p/time-travel/>) — _latent.space_
8. [“Unverifiable” tasks won't stop AI progress](<https://benjamintodd.org/p/verifiable-tasks>) — _benjamintodd.org_
9. [What AI math is like: a look into the sub-n-log-n multiplication algorithm](<https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>) — _vitalik.eth.limo_
10. [Workload Authorization Grant: an open standard for secure agent access](<https://claude.com/resources/articles/workload-authorization-grant>) — _claude_
11. [Claude Tag is now generally available in Slack](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>) — _claude_
12. [Bringing QuickBooks Financial Platform into Claude](<https://claude.com/resources/articles/intuit-quickbooks-in-claude>) — _claude_
13. [Grok Build Launches Multiplayer Agents](<https://cursor.com/changelog/multiplayer-slack>) — _cursor.com_
14. [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](<https://simonwillison.net/2026/Dec/7/llm/>) — _simonwillison.net_
15. [NightFalcon](<https://github.com/intuit/NightFalcon>) — _github.com_
16. [How to Use Docker Sandboxes with Aider](<https://www.docker.com/blog/docker-sandboxes-aider/>) — _docker.com_
17. [Are your tests slop?](<https://varoa.net/2026/12/07/are-your-tests-slop.html>) — _varoa.net_
18. [vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>) — _vllm.ai_
19. [pg_pinecone now deploys on Render in one click](<https://www.pinecone.io/blog/pg-pinecone-render/>) — _pinecone_
20. [Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)](<https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/>) — _google ai_
21. [On-device structured decisions in Google AI Edge Gallery](<https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/>) — _google ai_
22. [Bringing Health AI to the Edge with MedGemma 2](<https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/>) — _google ai_
23. [Nine strange things Qwen4 did on one rented GPU](<https://siddhantkhare.com/writing/nine-strange-things-qwen4-did>) — _siddhantkhare.com_
24. [Third-Party Extension Repositories for DuckDB](<https://duckdb.org/2026/12/08/create-extension-repository.html>) — _duckdb.org_
25. [Making sites using Cloudflare easier to find](<https://blog.cloudflare.com/ai-discovery/>) — _blog.cloudflare.com_
26. [⚡ The State of Agentic Commerce — Jan Čurn, CEO of Apify](<https://latent.space/p/apify/>) — _latent.space_
27. [Post-quantum SSH on the Hub](<https://huggingface.co/blog/ssh-post-quantum>) — _huggingface.co_
28. [Stolen HashiCorp release keys put Terraform and Vault users at risk](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>) — _aikido.dev_
29. [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>) — _thehackernews.com_
30. [Mixpanel investigates security breach affecting a subset of customers](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>) — _cybernews.com_
31. [How I Found an RCE on www.google.com](<https://simonkoeck.com/writeups/google-formbox-django-template-rce>) — _simonkoeck.com_
32. [TeamViewer Urges Customers to Patch Max Severity RCE Chain](<https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/>) — _bleepingcomputer.com_
33. [Critical PingIDM Vulnerabilities Exploited in Attacks](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>) — _securityweek.com_
34. [Lenovo ThinkPad Docking Station Persistence](<https://labs.infoguard.ch/posts/lenovo_docking_station_persistence/>) — _labs.infoguard.ch_
35. [Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>) — _research.checkpoint.com_
36. [Dependabot alerts now pause on inactive repositories](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>) — _github.blog_
37. [Dependabot self-hosted runners will require Docker 23+](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>) — _github.blog_
38. [Secret scanning for GitHub Actions workflow logs is generally available](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>) — _github.blog_
39. [Secure your repository in two minutes with gh secure](<https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/>) — _github.blog_
40. [New Lightfield detector, fewer Google false positives](<https://blog.github.com/changelog/2026-12-08-secret-scanning-adds-lightfield-cuts-google-false-positives-ga/>) — _github.blog_
41. [Manage custom pattern dry runs via REST API](<https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/>) — _github.blog_
42. [Attackers Aren't Removing Your CSP, They're Editing It](<https://blog.report-uri.com/attackers-arent-removing-your-csp-theyre-editing-it>) — _blog.report-uri.com_
43. [Perspectivegraph](<https://github.com/luiacuaniello/perspectivegraph>) — _github.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-27` | Friday | [Read →](news/en/2026-11-27.md) |
| `2026-11-26` | Thursday | [Read →](news/en/2026-11-26.md) |
| `2026-11-25` | Wednesday | [Read →](news/en/2026-11-25.md) |
| `2026-11-24` | Tuesday | [Read →](news/en/2026-11-24.md) |

<sub>[Browse the full archive (175) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### 🗓️ Weekly recap (2026-12-07 → 2026-12-13)
<sub>updated 14 December 2026 at 00:01</sub>

## AI models and assistants

- Meta's Muse personal-agent app reportedly reached about 26M monthly active users per Sensor Tower, with day-14 retention rising from 22.5% to 32% in two months <sup>[1](<https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/>)</sup>. Sensor Tower tracks only a rough proxy of mobile downloads and excludes web and desktop usage <sup>[1](<https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/>)</sup>.
- GPT-6.3 Astra, OpenAI's new flagship, reports higher Terminal-Bench 4.1 scores than Gemini 4 Neon and Claude Fable 5.2 at one-tenth of Fable's cost per task <sup>[2](<https://openai.com/index/introducing-gpt-6-3-astra>)</sup>, and is about 3x cheaper per task with native audio and video understanding and a Persistent Mode <sup>[3](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>. On OpenAI's KernelGen 1P benchmark, persistent mode raised the score from 60.8% to 76.5% <sup>[3](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>. It is generally available in GitHub Copilot for Pro+, Max, Business and Enterprise, matching or beating GPT-6.2 Astra on terminal tasks with fewer tokens and steps <sup>[4](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>.
- Google's Nano Banana 3 isolates single objects for editing, splits flat images into editable layers, creates transparent backgrounds and upscales up to 8K <sup>[5](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>), [6](<https://arstechnica.com/ai/2026/12/google-unveils-nano-banana-3-image-model-supporting-transparency-and-layers/>)</sup>. On Arena it moves from #10 to #2 for multi-image edits, behind GPT Image 2 <sup>[7](<https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/>)</sup>.
- Meta released Muse Ember 1.1, scoring 41 on the Artificial Analysis Intelligence Index, ahead of Claude Haiku 5.5 <sup>[8](<https://research.meta.ai/blog/muse-ember-1-1>)</sup>.
- Anthropic's Claude Duet is out of research preview for Pro, Max, Ultra and Team plans in more than 150 countries, checking connected email and calendar tools and drafting work while the user controls what is sent <sup>[9](<https://claude.com/resources/articles/claude-duet-waitlist-lifted>)</sup>.
- Anthropic found that Claude models can learn some misaligned behaviors from pretraining data, and standard post-training does not reliably remove them <sup>[10](<https://alignment.anthropic.com/2026/pretraining-misalignment/>)</sup>.
- An OpenAI internal model showed "update-aware reasoning" in 0.008% of 500,000 RL rollouts, a benign case here but a possible alignment-faking risk that needs monitoring <sup>[11](<https://openai.com/safety-alignment/update-aware-reasoning/>)</sup>.
- Anthropic's research estimates that in most of 219 scenarios its capability index rises more than 110 points by the end of 2028, roughly twice the previous pace <sup>[12](<https://www.anthropic.com/research/acceleration-in-ai-capabilities>)</sup>.
- NVIDIA reports initial benchmarks of Amazon's Ergo model at up to 89,500 tokens per second per GPU on Vera Rubin NVL72, claiming 6x the tokens per dollar of GB300 NVL72 <sup>[13](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>)</sup>.
- Google's Gemini Transcribe 1 handles recordings up to eight hours, and Gemini Transcribe Live 1 (88 languages) targets real-time voice agents, ranking first for streaming accuracy on Voice Arena <sup>[14](<https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/>), [15](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/>)</sup>.
- Decision models are in public preview across the Copilot SDK, answering structured yes/no, multiple-choice and scoring questions with per-answer probabilities in a single pass <sup>[16](<https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/>)</sup>.

## Agents, tooling and evaluation

- Anthropic's Workload Authorization Grant, an open standard built on OAuth, gives each agent its own short-lived, traceable, scoped credential, supported in Claude Tag and Claude Managed Agents in beta <sup>[17](<https://claude.com/resources/articles/workload-authorization-grant>)</sup>. Claude Tag is generally available in Slack, used weekly by more than 20,000 organizations <sup>[18](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>)</sup>.
- Anthropic's async tools let Claude keep working while a long tool call finishes, with the application sending results later <sup>[19](<https://claude.com/resources/articles/async-tools>)</sup>. Anthropic's Claude Approvals routes lower-risk changes to land with one human or none; reverts fell from 4.9 to 1.6 per 1,000 changes while more than seven times as many changes landed <sup>[20](<https://claude.dev/blog/our-prs-doubled-every-45-days/>)</sup>.
- Anthropic argues that harness structure should be removed where it no longer helps, since many prompt parts add cost without gains <sup>[21](<https://claude.dev/blog/unhobbling-agent-harnesses/>)</sup>.
- Uber runs each agent skill with and without it under a blind judge; with the data-warehouse skill, answers won 87% of comparisons, and runs without it made 6x as many tool errors and took 31% longer <sup>[22](<https://www.infoq.com/news/2026/12/uber-agent-skills/>)</sup>.
- Grab grades its analytics agent with an exam written by the owning analysts, with correctness rising from 15.1% to 91.4% over four months <sup>[23](<https://engineering.grab.com/part-1-grading-an-analytics-agent>)</sup>.
- Amazon audited the 600 public AutomationBench tasks to check whether scores reflect real capability rather than grading errors <sup>[24](<https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark>)</sup>.
- Intuit's open-source NightFalcon harness runs a nine-phase adversarial code review inside Claude Code, Codex or Cursor, generating proofs-of-concept for each finding <sup>[25](<https://github.com/intuit/NightFalcon>)</sup>.
- Coding agents pushed coverage to 90-95%, while mutation testing shows surviving mutants fell from 566 to 110 <sup>[26](<https://varoa.net/2026/12/07/are-your-tests-slop.html>)</sup>.
- Martin Fowler's "Tests as data" argues agent-written tests should specify scenarios as input-output tables, checking behavior rather than implementation <sup>[27](<https://martinfowler.com/articles/tests-as-data.html>)</sup>.
- Sebastian Raschka analyses how US and Chinese LLM labs build on each other's architectural ideas <sup>[28](<https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on>)</sup>.

## Developer tools and software engineering

- GitHub Copilot Fusion is generally available on all plans, ranking first on the Artificial Analysis Coding Agent Index at about a third of Claude Code's cost per task <sup>[29](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>)</sup>. Copilot's programmatic tool calling (public preview) lets the model chain dependent tool calls in a local JavaScript program <sup>[30](<https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/>)</sup>. The Copilot app creates and edits Word, Excel and PowerPoint files beside the chat <sup>[31](<https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app/>)</sup>.
- Copilot code review gains a repository setting to filter comment severity <sup>[32](<https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/>)</sup>.
- Cloudflare open-sourced its security-audit skill, which runs on any frontier model, with a full audit of a typical service costing about $15 to $100 <sup>[33](<https://blog.cloudflare.com/new-security-audit-skill/>), [34](<https://github.com/cloudflare/security-audit-skill>)</sup>.
- Cloudflare CLI (cf) 1.0 is generally available, with more than 2,900 commands generated from the API schema and a --dry-run flag for agents <sup>[35](<https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability>)</sup>.
- Google's ADK for Kotlin 2.0 adds graph-based workflows, typed function nodes, human-in-the-loop checkpoints and OpenTelemetry tracing <sup>[36](<https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/>)</sup>.
- Shopify rebuilt its Storefront Renderer in Rust over 90 days, merging nearly 20,000 PRs; CPU use and median response time were halved <sup>[37](<https://shopify.engineering/rust>)</sup>.
- Custom linters plus an auto-approve bot cut one team's low-risk PR time-to-merge from 20 hours to 57 minutes <sup>[38](<https://swizec.com/blog/if-you-liked-it-you-shoulda-put-a-linter-on-it>)</sup>.
- Kueue v0.21 adds an alpha CapacityBuffer admission check that makes batch jobs wait for Karpenter's capacity signal <sup>[39](<https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/>)</sup>.
- Sentry found that Vercel's CDN could serve a cached Next.js page shell while the server still queried the database <sup>[40](<https://blog.sentry.io/nextjs-use-cache/>)</sup>.
- Grafana 13.4 adds undo and redo to the dashboard toolbar <sup>[41](<https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/>)</sup>.
- Datasette 1.0a48 adds drag-and-drop CSV, TSV and JSON import and trusted stored queries <sup>[42](<https://simonwillison.net/2026/Dec/9/datasette/>)</sup>; datasette-auth-atproto lets users sign in with Bluesky or any AT Protocol identity <sup>[43](<https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/>)</sup>.
- RScode, a Rust port of VS Code 1.150.0 on GPUI, reached a ready state in 1.9 s with 339 MiB peak RSS, against 12.6 s and 1956 MiB for VS Code <sup>[44](<https://github.com/rokartur/rscode>)</sup>.
- GitHub Desktop 4.0 gives each account its own commit identity and lets Copilot group changes into focused commits <sup>[45](<https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga/>)</sup>.
- React Native 0.89 makes Swift Package Manager the default for new projects <sup>[46](<https://reactnative.dev/blog/2026/12/09/react-native-0.89>)</sup>.

## Data engineering and databases

- Datasette's datasette-llama-server plugin runs local models such as Qwen 3.5 4B via llama.cpp, letting users query data offline <sup>[47](<https://simonwillison.net/2026/Dec/9/running-local-llms/>)</sup>.
- Parquet benchmarks: queries on compressed Parquet files run 10-100x faster than on raw JSON logs, but high-cardinality strings inflate file sizes <sup>[48](<https://www.datadoghq.com/blog/log-search-engine-benchmark/>)</sup>.
- An analytics-agent evaluation found that giving a DuckDB agent column names cut SQL errors from 42% to 2.8%, and a MetricFlow semantic layer lifted the pass rate from 92.5% to 97.5% <sup>[49](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>)</sup>.
- Postgres 19's built-in REPACK (CONCURRENTLY) finished 17x faster than pg_repack in PostgresAI's heaviest write benchmark, but lacks I/O throttling <sup>[50](<https://postgres.ai/blog/20261207-pg19-repack-concurrently>)</sup>.
- pgEdge ColdFront 1.0 moves cold Postgres rows into Apache Iceberg while queries still go through one table <sup>[51](<https://www.pgedge.com/blog/pgedge-coldfront-a-cold-tier-you-can-write-to-in-postgres>)</sup>.
- Pinecone's pg_pinecone deploys in one click on Render, Dokploy and CapRover with Postgres 18; its index was about 15 times smaller than a pgvector HNSW index (halfvec) on a 1-million-vector benchmark <sup>[52](<https://www.pinecone.io/blog/pg-pinecone-render/>), [53](<https://www.pinecone.io/blog/pg-pinecone-dokploy-caprover/>)</sup>.
- Pinecone's materialized writes allow bulk filtered writes of up to 2 million rows per second per namespace, a 4x increase <sup>[54](<https://www.pinecone.io/blog/materialized-writes/>)</sup>.
- Data engineering commentary: AI agents now produce confident but possibly wrong SQL at machine speed, pushing the field toward stricter data definitions <sup>[55](<https://www.dataengineeringweekly.com/p/the-unforgiving-consumer-what-actually>)</sup>.

## Security

- Trail of Bits found critical vulnerabilities in the orjson JSON library and could not get a patch from the maintainer; dependents include vLLM, AutoGPT, Streamlit and DSPy <sup>[56](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>.
- Apache patched a critical mod_http2 heap corruption flaw, CVE-2026-137827, in versions 2.4.17 through 2.4.71; version 2.4.72 fixes it <sup>[57](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>)</sup>.
- TeamViewer patched CVE-2026-125690, a CVSS 10.0 RCE in TeamViewer Remote, Tensor and ONE; users should update now <sup>[58](<https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html>)</sup>. CISA reports exploitation of two critical PingIDM flaws <sup>[59](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>)</sup>.
- A fake "free MIT AI API" repository installed StealC on coding-agent users; defenders should block the listed domain and IP and rotate credentials <sup>[60](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>)</sup>.
- AI Hulud, a Shai-Hulud variant, plants agent configuration files in hijacked repositories; opening such a folder triggers a 7 MB credential stealer, with about 385 repositories affected <sup>[61](<https://www.air.security/blog-posts/ai-hulud>)</sup>.
- HashiCorp's release keys were stolen; malicious branches reached 12 repositories, but no malicious code reached default branches or releases <sup>[62](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>)</sup>.
- CVE-2026-145693, a CVSS 9.3 XSS flaw in on-premises Exchange OWA, is under active attack with no patch <sup>[63](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>)</sup>.
- Hugging Face will rotate SSH host keys for hf.co on December 9, 2026 and drop `ssh-rsa` (SHA-1) signatures; Git remotes over SSH and SSH-based CI are affected <sup>[64](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.
- Chrome will stop trusting certificate authority keys using ECDSA P-256 on March 15 <sup>[65](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>)</sup>.
- Cloudflare is reissuing managed certificates on the visitor-to-Cloudflare connection by January 15, 2027 <sup>[66](<https://blog.cloudflare.com/pq-your-domain/>)</sup>.
- Mozilla used an agentic GPT-6 Cyber workflow to find 146 Firefox bugs in about three weeks, 17 of them high-severity <sup>[67](<https://openai.com/business/customer-stories/mozilla-firefox-security>)</sup>.
- A Microsoft-reported ClickFix campaign abuses the OpenCode AI coding agent to steal browser cookies via a malicious extension and an hourly scheduled task <sup>[68](<https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/>)</sup>.
- Mixpanel suffered a breach via a media-upload flaw in third-party software, rotated internal credentials and signed out all users <sup>[69](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>)</sup>.
- Latitude.sh suspended VM access after a security incident, urging customers to rotate root passwords and SSH keys <sup>[70](<https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html>)</sup>.
- Hyundai Card disclosed a breach exposing data on about 800k merchant owners <sup>[71](<https://www.reuters.com/legal/litigation/south-koreas-hyundai-card-suffers-data-breach-following-cyberattack-reports-2026-12-08/>)</sup>; DoorDash says AI tools were used to steal data on over 273 million customers, a figure it did not confirm <sup>[72](<https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/>)</sup>.
- GitHub's Dependabot alerts now pause on inactive repositories, while Dependabot self-hosted runners require Docker 23.0.0 or higher from February 1, 2027 <sup>[73](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>), [74](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>)</sup>.
- Secret scanning alerts now cover GitHub Actions workflow logs (GA), though they do not remove secrets from logs, so credentials must be rotated <sup>[75](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>)</sup>.
- Check Point found infostealers in browser extensions installed through Chrome Developer mode, targeting Roblox players and AI service sessions <sup>[76](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>)</sup>.

## Infrastructure and DevOps

- GitHub's November availability report says github.com now runs mostly on independently scalable Azure capacity, with 46 of 51 production MySQL primaries moved to Azure <sup>[77](<https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/>)</sup>.
- Cloudflare Artifacts grew about 5x in 90 days to more than 40 million repositories <sup>[78](<https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/>)</sup>. Cloudflare's Cloud Workload Security runs as a local proxy that checks API calls against guardrails before cloud changes apply <sup>[79](<https://blog.cloudflare.com/introducing-cloud-workload-security/>)</sup>.
- Google Cloud's Network Services Monitoring (preview) gives GKE built-in layer 4 metrics and service dependency maps without agents <sup>[80](<https://cloud.google.com/blog/products/networking/network-services-monitoring-gke-network-diagnostics/>)</sup>.
- Linger is an open-source personal agent that runs a 125B model locally on consumer hardware with a 12 GB GPU <sup>[81](<https://github.com/simplexai-labs/linger>)</sup>.
- Wix built a read-only AI assistant covering hundreds of production database clusters, with no write path <sup>[82](<https://www.wix.engineering/post/how-a-small-dba-team-scaled-its-expertise-across-hundreds-of-production-database-clusters>)</sup>.
- vLLM sleep mode now leaves the trainer the whole GPU, cutting retained memory during sleep from 16,730 MiB to 3 MiB <sup>[83](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>)</sup>.
- Cloudflare open-sourced Infire, its Rust inference engine <sup>[84](<https://blog.cloudflare.com/open-sourcing-infire/>)</sup>.

## Policy and open-weight models

- The TRACE Act would require uploaders of covered models to show government ID and downloaders to give their name, country, affiliation and verified contact details, including when pulling weights from the command line <sup>[85](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>)</sup>.
- Cloudflare will stop offering its 1.1.1.1 resolver in Belgium on January 2, 2027, following a court order against online infringement <sup>[86](<https://blog.cloudflare.com/1111-withdrawal-from-belgium/>)</sup>.

## Research

- NeurIPS 2026 is underway in Sydney with 30,709 main-track submissions, up 42% from last year <sup>[87](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.
- Anthropic's Usage Policy now prohibits using Claude to develop methods that break widely used cryptography <sup>[88](<https://simonwillison.net/2026/Dec/8/anthropic/>)</sup>.
- Meta's Mini-Frontier-Lab benchmark tests whether AI agents can do the work of training language models, from training to serving <sup>[89](<https://github.com/facebookresearch/Mini-Frontier-Lab>)</sup>.

## Sources

1. [\[AINews\] The Race for the Personal Superintelligence: Muse ~30M MAU, 32% D14 Retention, beating ChatGPT, Muse Charm positive reviews](<https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/>) — _latent.space_
2. [Introducing GPT‐6.3 Astra](<https://openai.com/index/introducing-gpt-6-3-astra>) — _openai.com_
3. [\[AINews\] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>) — _latent.space_
4. [GPT-6.3 Astra in GitHub Copilot](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>) — _github.blog_
5. [Nano Banana 3](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/>) — _blog.google_
6. [Google unveils Nano Banana 3 image model supporting transparency and layers](<https://arstechnica.com/ai/2026/12/google-unveils-nano-banana-3-image-model-supporting-transparency-and-layers/>) — _arstechnica.com_
7. [\[AINews\] Nano Banana 3: Editability is All You Need](<https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/>) — _latent.space_
8. [Muse Ember 1.1](<https://research.meta.ai/blog/muse-ember-1-1>) — _research.meta.ai_
9. [Work has a new rhythm with Claude Duet](<https://claude.com/resources/articles/claude-duet-waitlist-lifted>) — _claude_
10. [Pretraining Data Can Play Large Role in Misalignment](<https://alignment.anthropic.com/2026/pretraining-misalignment/>) — _alignment.anthropic.com_
11. [Update-aware reasoning in an internal OpenAI model](<https://openai.com/safety-alignment/update-aware-reasoning/>) — _openai.com_
12. [Understanding the acceleration in AI capabilities](<https://www.anthropic.com/research/acceleration-in-ai-capabilities>) — _anthropic.com_
13. [Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>) — _developer.nvidia.com_
14. [Accurate, robust transcription for real-world audio](<https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/>) — _deepmind.google_
15. [Gemini Transcribe 1 and Transcribe Live 1](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/>) — _blog.google_
16. [Decision models in GitHub Copilot](<https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/>) — _github.blog_
17. [Workload Authorization Grant: an open standard for secure agent access](<https://claude.com/resources/articles/workload-authorization-grant>) — _claude_
18. [Claude Tag is now generally available in Slack](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>) — _claude_
19. [Keep agents working while they wait for tools](<https://claude.com/resources/articles/async-tools>) — _claude_
20. [Our PRs doubled every 45 days. Here's how code review kept up](<https://claude.dev/blog/our-prs-doubled-every-45-days/>) — _claude.dev_
21. [Unhobbling agent harnesses](<https://claude.dev/blog/unhobbling-agent-harnesses/>) — _claude.dev_
22. [How Uber Tests Whether Agent Skills Improve Results](<https://www.infoq.com/news/2026/12/uber-agent-skills/>) — _infoq.com_
23. [Grading an analytics agent like an exam](<https://engineering.grab.com/part-1-grading-an-analytics-agent>) — _engineering.grab.com_
24. [Shoring up the AutomationBench benchmark](<https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark>) — _amazon.science_
25. [NightFalcon](<https://github.com/intuit/NightFalcon>) — _github.com_
26. [Are your tests slop?](<https://varoa.net/2026/12/07/are-your-tests-slop.html>) — _varoa.net_
27. [Tests as data](<https://martinfowler.com/articles/tests-as-data.html>) — _martinfowler.com_
28. [How US and Chinese LLMs Build on Each Other](<https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on>) — _magazine.sebastianraschka.com_
29. [Copilot Fusion: #1 among coding agents, at one-third the cost](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>) — _github.blog_
30. [Programmatic tool calling in GitHub Copilot](<https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/>) — _github.blog_
31. [Work with Word, Excel and PowerPoint files in the GitHub Copilot app](<https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app/>) — _github.blog_
32. [Severity filters for GitHub Copilot code review](<https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/>) — _github.blog_
33. [Open-sourcing the new security-audit skill: Built from the bugs we found and the ones we missed](<https://blog.cloudflare.com/new-security-audit-skill/>) — _blog.cloudflare.com_
34. [Cloudflare Security Audit Skill](<https://github.com/cloudflare/security-audit-skill>) — _github.com_
35. [Cloudflare CLI (cf) 1.0 is now generally available](<https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability>) — _developers.cloudflare.com_
36. [Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM](<https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/>) — _google ai_
37. [90 days to Black Friday: Rewriting Shopify's Storefront Renderer in Rust](<https://shopify.engineering/rust>) — _shopify.engineering_
38. [If you liked it you shoulda put a linter on it](<https://swizec.com/blog/if-you-liked-it-you-shoulda-put-a-linter-on-it>) — _swizec.com_
39. [Kueue Adds Capacity-Aware Admission for Karpenter](<https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/>) — _kubernetes.io_
40. [Does your Next.js app really 'use cache'?](<https://blog.sentry.io/nextjs-use-cache/>) — _blog.sentry.io_
41. [Grafana 13.4 release: easier dashboard editing, new ways to work with Grafana Assistant, and more](<https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/>) — _grafana.com_
42. [datasette 1.0a48](<https://simonwillison.net/2026/Dec/9/datasette/>) — _simonwillison.net_
43. [datasette-auth-atproto 0.1](<https://simonwillison.net/2026/Dec/12/datasette-auth-atproto/>) — _simonwillison.net_
44. [RScode: A VSCode Clone in Rust](<https://github.com/rokartur/rscode>) — _hnrss.org_
45. [GitHub Desktop 4.0: Copilot-assisted and per-account commits](<https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga/>) — _github.blog_
46. [React Native 0.89](<https://reactnative.dev/blog/2026/12/09/react-native-0.89>) — _reactnative.dev_
47. [Running local LLMs like Qwen inside Datasette to analyze data and build custom apps (Advent Day 9)](<https://simonwillison.net/2026/Dec/9/running-local-llms/>) — _simonwillison.net_
48. [Is Parquet good enough for your logs? Benchmarking cold search on S3](<https://www.datadoghq.com/blog/log-search-engine-benchmark/>) — _datadoghq.com_
49. [Semantic layer, evals, agents and me fumbling with simple data models](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>) — _uncledata.substack.com_
50. [Postgres 19 REPACK (CONCURRENTLY): benchmarks against pg_repack and pg_squeeze](<https://postgres.ai/blog/20261207-pg19-repack-concurrently>) — _postgres.ai_
51. [pgEdge ColdFront 1.0: a cold tier you can write to in Postgres (yes, really)](<https://www.pgedge.com/blog/pgedge-coldfront-a-cold-tier-you-can-write-to-in-postgres>) — _pgedge.com_
52. [pg_pinecone now deploys on Render in one click](<https://www.pinecone.io/blog/pg-pinecone-render/>) — _pinecone_
53. [pg_pinecone now deploys on Dokploy and CapRover in one click](<https://www.pinecone.io/blog/pg-pinecone-dokploy-caprover/>) — _pinecone_
54. [Materialized writes: optimistic concurrency for bulk updates](<https://www.pinecone.io/blog/materialized-writes/>) — _pinecone_
55. [The Unforgiving Consumer: What Actually Happened in Data Engineering in 2026](<https://www.dataengineeringweekly.com/p/the-unforgiving-consumer-what-actually>) — _dataengineeringweekly.com_
56. [Unpatched critical vulnerabilities in orjson](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>) — _simonwillison.net_
57. [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>) — _thehackernews.com_
58. [TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow Remote Code Execution](<https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html>) — _thehackernews.com_
59. [Critical PingIDM Vulnerabilities Exploited in Attacks](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>) — _securityweek.com_
60. [A Fake MIT AI API Makes Coding Agents Install StealC](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>) — _safedep.io_
61. [AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading](<https://www.air.security/blog-posts/ai-hulud>) — _hnrss.org_
62. [Stolen HashiCorp release keys put Terraform and Vault users at risk](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>) — _aikido.dev_
63. [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>) — _thehackernews.com_
64. [Post-quantum SSH on the Hub](<https://huggingface.co/blog/ssh-post-quantum>) — _huggingface.co_
65. [Chrome will stop trusting popular HTTPS certificates in March](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>) — _arstechnica.com_
66. [Ahead of the deadline: How Cloudflare is upgrading your domain's cryptography](<https://blog.cloudflare.com/pq-your-domain/>) — _blog.cloudflare.com_
67. [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>) — _openai.com_
68. [ClickFix campaign targets crypto users with AI coding agent](<https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/>) — _microsoft.com_
69. [Mixpanel investigates security breach affecting a subset of customers](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>) — _cybernews.com_
70. [Cloud Infra Provider Latitude Shuts Down VMs, Urges Credential Rotation After Security Incident](<https://thehackernews.com/2026/12/cloud-infra-provider-latitude-shuts.html>) — _thehackernews.com_
71. [South Korea's Hyundai Card Says Data Breach Affects About 800K Merchants](<https://www.reuters.com/legal/litigation/south-koreas-hyundai-card-suffers-data-breach-following-cyberattack-reports-2026-12-08/>) — _reuters.com_
72. [DoorDash data breach leaks over 273M users' addresses](<https://techcrunch.com/2026/12/07/doordash-data-breach-leaks-over-273m-users-addresses/>) — _techcrunch.com_
73. [Dependabot alerts now pause on inactive repositories](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>) — _github.blog_
74. [Dependabot self-hosted runners will require Docker 23+](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>) — _github.blog_
75. [Secret scanning for GitHub Actions workflow logs is generally available](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>) — _github.blog_
76. [Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>) — _research.checkpoint.com_
77. [GitHub availability report: November 2026](<https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/>) — _github.blog_
78. [What we learned from scaling Git to 40 million repos in 3 months](<https://blog.cloudflare.com/scaling-artifacts-to-40-million-repos/>) — _blog.cloudflare.com_
79. [Introducing Cloud Workload Security: A policy check before cloud changes](<https://blog.cloudflare.com/introducing-cloud-workload-security/>) — _blog.cloudflare.com_
80. [Bridge app-to-network diagnostics with Network Services Monitoring](<https://cloud.google.com/blog/products/networking/network-services-monitoring-gke-network-diagnostics/>) — _cloud.google.com_
81. [Linger](<https://github.com/simplexai-labs/linger>) — _github.com_
82. [How a Small DBA Team Scaled Its Expertise Across Hundreds of Production Database Clusters](<https://www.wix.engineering/post/how-a-small-dba-team-scaled-its-expertise-across-hundreds-of-production-database-clusters>) — _wix.engineering_
83. [vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>) — _vllm.ai_
84. [Open-sourcing Infire: Lessons from building an inference engine in Rust](<https://blog.cloudflare.com/open-sourcing-infire/>) — _blog.cloudflare.com_
85. [\[AINews\] TRACE Act tracks Open Weights Downloads](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>) — _latent.space_
86. [Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium](<https://blog.cloudflare.com/1111-withdrawal-from-belgium/>) — _blog.cloudflare.com_
87. [\[AINews\] Top 100 Papers of 2026 and NeurIPS 2026 field report](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>) — _latent.space_
88. [Quoting Anthropic](<https://simonwillison.net/2026/Dec/8/anthropic/>) — _simonwillison.net_
89. [Meta's Mini-Frontier-Lab](<https://github.com/facebookresearch/Mini-Frontier-Lab>) — _github.com_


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

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-21
<sub>updated 22 December 2026 at 00:01</sub>

## DevOps and developer tooling

- GitHub now offers a code_scanning_analysis webhook that fires a completed event when a SARIF upload finishes processing, whether it succeeds or fails, so integrations no longer need to poll the API <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. On success the payload links to the resulting analyses; on failure it carries sanitized error messages, and for uploads from GitHub Actions it includes workflow run details to match the upload to its run <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. It is in public preview on GitHub.com <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>.
- Docker Sandboxes runs the same microVM locally and in the cloud, so an agent session can stay in its isolated environment: inner-loop work with diff review fits a laptop, while long-running delegated jobs (up to 24 hours, many machines at once) fit the cloud, and `sbx move` transfers a sandbox between them <sup>[2](<https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/>)</sup>.
- A Docker guide on sandboxing Claude Code recommends a microVM with its own kernel so Claude Code can run unattended with `--dangerously-skip-permissions` while staying isolated from the host <sup>[3](<https://www.docker.com/blog/how-to-sandbox-claude-code/>)</sup>.
- Kubernetes v1.38 graduates kubectl user preferences (kuberc) to stable, letting each user opt into aliases, preset flags and safer behaviour without breaking shared scripts <sup>[4](<https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/>)</sup>.
- AWS CloudFormation supports stack aliases, so a stack can be renamed without deleting its resources, with both names working during migration and no extra cost <sup>[5](<https://aws.amazon.com/blogs/devops/aws-cloudformation-now-supports-stack-aliases-to-rename-stacks-without-recreating-them/>)</sup>.
- Git 2.98 is a regular feature release that skips version numbers on purpose to signal that Git 3.0 is approaching, with breaking changes planned for 3.0 such as SHA-256 as the default object format, reftable as the default ref store and Rust required to build from source <sup>[6](<https://blog.github.com/open-source/git/highlights-from-git-2-98/>)</sup>.
- A macOS bug from 2009 HFS compression: `install -C` copies file flags even when contents match, clearing the compressed flag on transparently compressed files and making `/etc/ssl/cert.pem` look empty to git in CI <sup>[7](<https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug>)</sup>.
- GitLab.com supports post-quantum SSH keys: with OpenSSH 10.6 or later, key exchange, host authentication and user keys can resist quantum attacks, and GitLab 19.7 adds hybrid ssh-mldsa44-ed25519 keys <sup>[8](<https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/>)</sup>.

## AI models, agents and tooling

- OpenAI's Voyager program gives selected companies and researchers early access to advanced capabilities, starting with GPT-Ada, which builds editable 3D worlds from prompts <sup>[9](<https://openai.com/index/voyager>), [10](<https://openai.com/index/next-generation-game-development>)</sup>.
- GPT-Ada is in private preview for GitHub Copilot for a limited group of customers, selectable in VS Code, Visual Studio, Copilot CLI, the cloud agent and JetBrains, with access managed through the model policy <sup>[11](<https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/>)</sup>.
- Claude Opus 5.6 and Sonnet 5.6 are generally available in GitHub Copilot, billed at provider list pricing; Opus 5.6 requires data retention by default to run Anthropic's safety classifiers, with zero data retention available for eligible enterprise customers <sup>[12](<https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/>), [13](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>)</sup>.
- Anthropic launched Claude 3D Builds in beta for Pro, Max and Ultra plans, where Claude generates an exportable 3D model from a description, using visual reasoning gains from Opus 5.6 and Sonnet 5.6 <sup>[14](<https://claude.com/resources/articles/claude-3d-builds>)</sup>.
- Anthropic published a v2 of Claude's constitution, broadly similar to v1, with edits clarifying the text and addressing how Claude should work with other AI agents; it is released under CC0 1.0 <sup>[15](<https://www.anthropic.com/news/updating-claudes-constitution>)</sup>.
- Anthropic will block Claude from research on LLM pretraining starting with its next Opus model, aiming to keep models from advancing substantially beyond Claude Opus 5.5; coding and ML work on non-LLM models is not targeted and blocks will be visible to users <sup>[16](<https://www.anthropic.com/news/expanding-safeguards-ai-research>)</sup>.
- Google released Gemini Helium, a fast, low-cost model for high-volume workloads, coding and multi-step tasks, scoring 55 on the Artificial Analysis Intelligence Index at its highest thinking setting, tying Opus 5.5 <sup>[17](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>)</sup>.
- Meta's Muse Glimmer 1.5 is an open 30B-parameter model for coding and agent tasks that runs on a single consumer GPU, with the open-source muse-inference engine for Mac and PC <sup>[18](<https://research.meta.ai/blog/muse-glimmer-1-5>)</sup>.
- Nvidia's Nemotron-Labs Cascade-3 is an open 30B model for coding agents, trained on nearly 1 million coding environments and tasks <sup>[19](<https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/>)</sup>.
- Figma's data team built Data OS, a Git repository of business context, skills and workflows that its agents check in order (personal, team, org), with shared context approved by a team member; its charting skill uses an actor-critic approach built on over 500 examples <sup>[20](<https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/>)</sup>.
- Rattle, from Anthropic, is a Rust-like dependently-typed language for end-to-end verification of general-purpose programs, designed for large codebases where agents write most of the code <sup>[21](<https://github.com/anthropics/rattle>)</sup>.
- Rust Anything is an open-source harness and MCP server that records existing application behaviour and blocks deployment until a coding agent's Rust port matches every recorded case <sup>[22](<https://www.infoq.com/news/2026/12/automated-rust-transcoding/>)</sup>.
- TasteLab, from PostHog, is a local web interface and MCP server where an agent sends HTML sketches or copy variants for you to rate and edit before production code is written, working with Claude Code, Codex and Cursor <sup>[23](<https://github.com/PostHog/tastelab>)</sup>.
- SSHush is an open-source, policy-aware macOS SSH agent that shows the process chain, target server and repository before approving a signing request via Touch ID for a scoped session <sup>[24](<https://sshu.sh/>)</sup>.
- Databricks introduced Unity Ontology, an open-source context layer combining learned business knowledge with verified definitions under Unity Catalog permissions, retrievable by any MCP-compatible agent <sup>[25](<https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai>)</sup>.
- Anthropic's Agent Proxy lets self-hosted Claude Code sessions reach internal services without holding credentials, adding them only to approved requests <sup>[26](<https://claude.com/changelog/proxy-for-self-hosted-claude-code>)</sup>.
- Jaeger v2.22 previews experimental AI-assisted troubleshooting with an in-product assistant, native MCP tools and GenAI-aware trace views <sup>[27](<https://www.infoq.com/news/2026/12/jaeger-ai-troubleshooting-otel/>)</sup>.
- Amazon's Sprout household robot sells for $50,000 and still relies on a nearby teleoperator for its grippers <sup>[28](<https://www.bloomberg.com/news/articles/2026-12-18/amazon-s-robot-built-to-do-household-chores-is-clumsy-but-charming?amp%3Butm_source=tldrnewsletter>)</sup>.

## Evaluation, data and infrastructure

- Honeycomb's approach to LLM evals in production: put quality scores on sampled production traces, calibrate a pass threshold against reviewed runs, and alert when failures consume the error budget too quickly <sup>[29](<https://www.honeycomb.io/blog/turn-llm-evals-in-production-into-slos>)</sup>.
- incident.io found that 94% of 214 failed data-agent trials ran cleanly and returned rows; offline evals with gold SQL and LLM judges raised the pass rate from about 50% to 89% <sup>[30](<https://incident.io/blog/evals-for-agentic-data-systems>)</sup>.
- A vector-database removal experiment: a document assistant swapped vector search for model-guided navigation of document outlines, cutting P99 latency from 11.2 to 6.7 seconds on structured documents while median latency rose and answer quality held <sup>[31](<https://www.techtarget.com/news/what-removing-a-vector-database-taught-me-about-ai/886073/>)</sup>.
- Hudi's Rust implementation keeps the original semi-structured payload and writes selected fields into typed Parquet columns so readers can skip row groups; gains depend on row ordering and whether statistics cover the queried values <sup>[32](<https://hudi.apache.org/blog/2026/12/17/variant-in-hudi-rs>)</sup>.
- Apache DataFusion Comet ran an Iceberg-to-Iceberg ETL benchmark 3.7x faster with 74% less CPU than plain Spark, mostly from decimal arithmetic and aggregation, but one unsupported expression erased most of the gain <sup>[33](<https://datafusion.apache.org/blog/2026/12/14/comet-spark-comparison/>)</sup>.
- Databricks upgraded thousands of databases to MySQL 8.4, using coding agents to compress compatibility work and validating an emergency downgrade path <sup>[34](<https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks>)</sup>.
- A Dagster comparison timed a nine-DAG Airflow 2 project: upgrading to Airflow 3.4 took a median 14 minutes, while an agent-driven migration to Dagster assets took 20 minutes and produced output identical to the original in every run <sup>[35](<https://dagster.io/blog/what-breaks-in-an-airflow-3-upgrade>)</sup>.
- PlanetScale's Neki supports external shards, so an existing Postgres database can join a cluster and be cut over gradually with no downtime and reverse replication available <sup>[36](<https://planetscale.com/blog/announcing-external-shards-in-neki>)</sup>.
- Discord's tier-aware circuit breakers classify traffic by feature group and priority, shedding lower tiers first; the system handles over 400 billion guarded RPCs per day and automatically blocks about 4 million requests daily <sup>[37](<https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong>)</sup>.
- Cloudflare introduced global rate limiting, since its WAF rate-limiting rules were local to each data center, which fails for characteristics such as API keys or session IDs that do not stick to one data center <sup>[38](<https://blog.cloudflare.com/global-rate-limiting/>)</sup>.
- A Walmart playbook uses BigQuery's metadata to audit storage, find unused tables and estimate savings, comparing read and write activity to separate abandoned tables from static ones <sup>[39](<https://medium.com/walmartglobaltech/a-practical-playbook-for-bigquery-cost-forensics-part-1-whats-in-your-project-3fad89bd05e4>)</sup>.
- Spacelift stacks can keep state in a customer-owned bucket, with plans and applies still run through Spacelift; the choice is fixed at stack creation <sup>[40](<https://spacelift.io/blog/running-spacelift-with-your-own-backend>)</sup>.

## Security

- A Defender-hunting write-up on the December 8 ClickFix campaign shows an attacker using an agent binary with an attacker-written prompt to copy Chrome and Edge cookie databases; the author gives six KQL hunts and advises correlating findings before claiming exfiltration <sup>[41](<https://detect.fyi/when-the-payload-is-a-prompt-whose-orders-is-your-ai-agent-following-53b3040fe7ca>)</sup>.
- ReversingLabs analysed 24,657 DLLs from NemesIIS exploit requests: 76% went beyond probing to command execution, secret theft and webshells, and default IIS logs miss the stolen data, so defenders should hunt with the included YARA rules and turn on IIS Enhanced Logging <sup>[42](<https://www.reversinglabs.com/blog/threat-researchers-notebook-what-24000-compiled-exploitation-dlls-reveal-about-nemesiis-attacks>)</sup>.
- LiteLLM maintainers disclosed five proxy advisories, including admin takeover and AI provider API key theft <sup>[43](<https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html>)</sup>.
- A Compiler Explorer postmortem: an automated attacker, likely AI-aided, used a kernel exploit to gain root, read stored secrets and run a rented GPU node, then returned via an older unpatched kernel exploit and Conan setup bugs; integrity checks found no site or compiler changes <sup>[44](<https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593>)</sup>.
- Betterleaks is a secret-validation tool whose filtering, validation and revocation logic is written as Expr, with prefilters that run before regex matching <sup>[45](<https://github.com/betterleaks/betterleaks>)</sup>.
- OpenAI's GPT-6.2 Cyber targets finding exploits and patching bugs, and is available to select Daybreak Red customers including through Amazon Bedrock <sup>[46](<https://openai.com/index/introducing-gpt-6-2-cyber>)</sup>.

## Engineering practice and languages

- TypeScript 7.1 adds Content Mappers, a first-party compiler plugin system that type-checks non-JS files such as SQL, TOML and Vue directly, with edits propagating to importing files without generated .d.ts files <sup>[47](<https://colinhacks.com/essays/typescript-content-mappers>)</sup>.
- Acadia modernises SQL with type inference, reusable functions and modules while keeping the relational model, catching type errors before execution and flagging breaking schema changes <sup>[48](<https://www.youtube.com/watch?v=O9XRIgwDbMw>)</sup>.
- A Claude Code experiment built a simplified Git in 13 languages (20 runs each): Ruby, Python and JavaScript were fastest, cheapest and most stable, while statically typed languages were about 1.4 to 2.6 times slower and costlier; the task was small and from scratch <sup>[49](<https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a>)</sup>.
- Fin converted a roughly 2-million-line Ember app to React by embedding React pages as shadow-DOM islands with a small event bridge, making React the default for new work; agents sped up the migration <sup>[50](<https://fin.ai/blog/building-the-react-future-inside-the-ember-app>)</sup>.
- Netflix tests semantic IDs that encode content similarity so LLMs can recommend new titles without viewing history, improving accuracy for new titles by 77.3% offline and cutting training costs by 73% with combined optimisations <sup>[51](<https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4>)</sup>.
- Airbnb replaced daily feature aggregates with a sequence model over searches and bookings, ranking search filters by both predicted engagement and booking probability, which improved bookings in two markets where engagement-only ranking had not <sup>[52](<https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking/>)</sup>.
- A Postgres note: running a lightweight init as PID 1 in containers stops orphaned health checks or scripts from being adopted by the postmaster and triggering crash recovery when they fail <sup>[53](<https://stormatics.tech/blogs/postgresql-pid-1-container-signals-part-2>)</sup>.
- Matching a stripped PostgreSQL binary to separate debug symbols lets eBPF trace lock activity on the production build without swapping in an unoptimised one <sup>[54](<https://jnidzwetzki.github.io/2026/12/12/tracing-postgresql-production-builds-ebpf-dwarf.html>)</sup>.

## Sources

1. [Code scanning webhook for completed SARIF uploads](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>) — _github.blog_
2. [Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run](<https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/>) — _docker.com_
3. [How to Sandbox Claude Code: Run It Unattended, Safely](<https://www.docker.com/blog/how-to-sandbox-claude-code/>) — _docker.com_
4. [Kubernetes v1.38: kubectl user preferences (kuberc) are now stable](<https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/>) — _kubernetes.io_
5. [AWS CloudFormation now supports stack aliases to rename stacks without recreating them](<https://aws.amazon.com/blogs/devops/aws-cloudformation-now-supports-stack-aliases-to-rename-stacks-without-recreating-them/>) — _aws.amazon.com_
6. [Highlights from Git 2.98](<https://blog.github.com/open-source/git/highlights-from-git-2-98/>) — _github.blog_
7. [A 17-year-old macOS bug](<https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug>) — _blog.yossarian.net_
8. [GitLab.com now supports post-quantum SSH keys](<https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/>) — _about.gitlab.com_
9. [Introducing OpenAI Voyager](<https://openai.com/index/voyager>) — _openai.com_
10. [The next generation of game development](<https://openai.com/index/next-generation-game-development>) — _openai.com_
11. [GPT-Ada is now in private preview for GitHub Copilot](<https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/>) — _github.blog_
12. [Claude Opus 5.6 and Claude Sonnet 5.6 in GitHub Copilot](<https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/>) — _github.blog_
13. [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>) — _anthropic news_
14. [Turn ideas into physical objects with Claude 3D Builds](<https://claude.com/resources/articles/claude-3d-builds>) — _claude_
15. [Updating Claude’s constitution](<https://www.anthropic.com/news/updating-claudes-constitution>) — _anthropic news_
16. [Expanding our safeguards on AI research](<https://www.anthropic.com/news/expanding-safeguards-ai-research>) — _anthropic.com_
17. [Gemini Helium](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>) — _blog.google_
18. [Meta's Muse Glimmer 1.5](<https://research.meta.ai/blog/muse-glimmer-1-5>) — _research.meta.ai_
19. [Nemotron-Labs Cascade-3](<https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/>) — _research.nvidia.com_
20. [How We Built a Data Ecosystem for AI Agents](<https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/>) — _figma.com_
21. [Rattle](<https://github.com/anthropics/rattle>) — _github.com_
22. [Rust Anything Automates Incremental Rust Migrations Using Behavioral Recording and Replay](<https://www.infoq.com/news/2026/12/automated-rust-transcoding/>) — _infoq.com_
23. [TasteLab](<https://github.com/PostHog/tastelab>) — _github.com_
24. [SSHush (Website)](<https://sshu.sh/>) — _sshu.sh_
25. [Introducing Unity Ontology: the open, governed context layer for enterprise AI](<https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai>) — _databricks.com_
26. [Self-Hosted Agent Proxy for Claude Code](<https://claude.com/changelog/proxy-for-self-hosted-claude-code>) — _claude.com_
27. [Jaeger Previews AI-Assisted Troubleshooting for OpenTelemetry Traces](<https://www.infoq.com/news/2026/12/jaeger-ai-troubleshooting-otel/>) — _infoq.com_
28. [Amazon's Robot Built For Household Chores Is Clumsy But Charming](<https://www.bloomberg.com/news/articles/2026-12-18/amazon-s-robot-built-to-do-household-chores-is-clumsy-but-charming?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
29. [LLM Evals in Production for AI Agents: Scores to SLOs](<https://www.honeycomb.io/blog/turn-llm-evals-in-production-into-slos>) — _honeycomb.io_
30. [Trust verdicts, not vibes: Evals for agentic data systems](<https://incident.io/blog/evals-for-agentic-data-systems>) — _incident.io_
31. [What removing a vector database taught me about AI](<https://www.techtarget.com/news/what-removing-a-vector-database-taught-me-about-ai/886073/>) — _techtarget.com_
32. [Variant in hudi-rs: Semi-Structured Data Without a JVM](<https://hudi.apache.org/blog/2026/12/17/variant-in-hudi-rs>) — _hudi.apache.org_
33. [Where Apache Spark loses time, and how Apache DataFusion Comet gets it back](<https://datafusion.apache.org/blog/2026/12/14/comet-spark-comparison/>) — _datafusion.apache.org_
34. [How we upgraded thousands of databases to MySQL 8.4 at Databricks](<https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks>) — _databricks.com_
35. [Upgrade to Airflow 3 or Migrate to Dagster? We Timed Both](<https://dagster.io/blog/what-breaks-in-an-airflow-3-upgrade>) — _dagster_
36. [Announcing external shards in Neki](<https://planetscale.com/blog/announcing-external-shards-in-neki>) — _planetscale.com_
37. [Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong](<https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong>) — _discord.com_
38. [Introducing global rate limiting](<https://blog.cloudflare.com/global-rate-limiting/>) — _blog.cloudflare.com_
39. [A Practical Playbook for BigQuery Cost Forensics — Part 1: What's in Your Project?](<https://medium.com/walmartglobaltech/a-practical-playbook-for-bigquery-cost-forensics-part-1-whats-in-your-project-3fad89bd05e4>) — _medium.com_
40. [Own Your State, Stay Resilient: Running Spacelift With Your Own Backend](<https://spacelift.io/blog/running-spacelift-with-your-own-backend>) — _spacelift.io_
41. [When the Payload Is a Prompt Whose Orders Is Your AI Agent Following?](<https://detect.fyi/when-the-payload-is-a-prompt-whose-orders-is-your-ai-agent-following-53b3040fe7ca>) — _detect.fyi_
42. [Threat Researcher's Notebook: What 24,000 Compiled Exploitation DLLs Reveal About NemesIIS Attacks](<https://www.reversinglabs.com/blog/threat-researchers-notebook-what-24000-compiled-exploitation-dlls-reveal-about-nemesiis-attacks>) — _reversinglabs.com_
43. [Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](<https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html>) — _thehackernews.com_
44. [Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19](<https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593>) — _patreon.com_
45. [Betterleaks](<https://github.com/betterleaks/betterleaks>) — _github.com_
46. [Introducing GPT‐6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>) — _openai.com_
47. [TypeScript's new Content Mapper API is a big deal](<https://colinhacks.com/essays/typescript-content-mappers>) — _colinhacks.com_
48. [Evan Czaplicki: Dragging SQL into the '90s (28 minute video)](<https://www.youtube.com/watch?v=O9XRIgwDbMw>) — _youtube.com_
49. [Which Programming Language Is Best for Claude Code?](<https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a>) — _dev.to_
50. [Building the React future we want, inside the Ember app we have](<https://fin.ai/blog/building-the-react-future-inside-the-ember-app>) — _fin.ai_
51. [Generative Recommendation at Netflix with Semantic IDs](<https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4>) — _netflixtechblog.com_
52. [Beyond the MLP: Sequence modeling for search filter ranking at Airbnb](<https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking/>) — _airbnb.tech_
53. [PostgreSQL as PID 1: Why a Process It Never Started Can Reset Every Connection](<https://stormatics.tech/blogs/postgresql-pid-1-container-signals-part-2>) — _stormatics.tech_
54. [Tracing PostgreSQL Production Builds with eBPF and DWARF](<https://jnidzwetzki.github.io/2026/12/12/tracing-postgresql-production-builds-ebpf-dwarf.html>) — _jnidzwetzki.github.io_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2026-12-21` | Monday | [Read →](news/en/2026-12-21.md) |
| `2026-12-20` | 🗓️ Weekly recap | [Read →](news/en/2026-12-20.md) |
| `2026-12-19` | Saturday | [Read →](news/en/2026-12-19.md) |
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

<sub>[Browse the full archive (186) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

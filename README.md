# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-01
<sub>updated 2 December 2026 at 00:00</sub>

## Security and cryptography

- Anthropic published four math papers on lattice-based cryptography, with a Lean formalization; the main paper proposes new strategies against the lattice problems underlying the post-quantum algorithms ML-DSA and ML-KEM <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>), [2](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>), [3](<https://www.wsj.com/tech/cybersecurity/anthropics-ai-finds-crack-in-quantum-proof-encryption-standards-2089f97e?amp%3Breflink=desktopwebshare_permalink%3Futm_source%3Dtldrnewsletter>)</sup>.
- Cloudflare states this research is purely theoretical and does not affect deployed cryptosystems, noting that 73% of human traffic to Cloudflare is already post-quantum encrypted <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>)</sup>.
- A Cryptography Incident Review Group, launched by 21 cryptographers including Dan Boneh, Matthew Green and Chris Peikert, will advise on disclosing cryptographic breaks <sup>[4](<https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622>)</sup>.
- GitHub will reject OAuth authorization requests whose redirect URI contains a URL fragment starting February 1, 2027, because fragments can be used to intercept authorization codes or tokens; apps with such callbacks should remove the fragment now <sup>[5](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>), [6](<https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/>)</sup>.
- A preparedness playbook for a possible RSA break prioritizes channels where RSA carried secrets (static-RSA TLS 1.2, RSA-wrapped data keys), then signing keys, and recommends hybrid ML-KEM key exchange and Ed25519 or ECDSA certificates; no RSA-2048 break had been published as of November 29 <sup>[7](<https://piszczek.pl/blog/rsa-break-playbook>)</sup>.
- A Turkish developer traced Discord working without a VPN to post-quantum TLS: the X25519MLKEM768 key share split ClientHello across TCP segments, and a DPI parsing bug let the traffic through <sup>[8](<https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors>)</sup>.
- Datadog's agentic vulnerability hunting uses human-reviewed "threat packs" (Markdown files with system information, security invariants and compensating controls) to help an LLM validate findings and reduce false positives <sup>[9](<https://www.datadoghq.com/blog/datadogs-agentic-vulnerability-hunting-system/>)</sup>.
- AWS's Project C2 combines LLMs with automated reasoning and found 800 bugs across 22 open source projects, with fixes shared with maintainers <sup>[10](<https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss>)</sup>.
- CloudSEK details a Rhysida affiliate that ran intrusions through the OpenCode AI coding agent, using leaked VPN credentials, a default admin password and a Metabase SQL injection (CVE-2026-72898); defenders should enforce MFA, patch Metabase and keep immutable backups <sup>[11](<https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks>)</sup>.
- The FBI's Countershift campaign, running through March 1 across its 55 field offices, helps organizations prepare for AI-driven intrusions <sup>[12](<https://www.fbi.gov/investigate/cyber/countershift>)</sup>.

## Data engineering

- Atlan moved its data platform to DuckDB running in-process on Parquet and Apache Iceberg tables in Amazon S3, replacing StarRocks with an ephemeral-compute DuckDB service at about 40% lower cost; several of its patches have reportedly landed in DuckDB 2.0 <sup>[13](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.
- DuckLabs announced DuckDB as a managed service in Amazon Athena (preview, GA planned for 2027) and DuckDB Scales, an extension for horizontal scale-out beyond 100 TB, with an open-source release planned for H1 2027 <sup>[14](<https://duckdb.org/2026/12/01/duckdb-scales.html>)</sup>.
- Pinterest built LLM-powered search across 20 languages with minimal training <sup>[15](<https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search>)</sup>.

## Models, LLM tooling and research

- Anthropic delayed pretraining of its next model from November to January to address safety and alignment concerns; Dario Amodei proposed pacing measures such as a 14-day waiting period after training each frontier model before using it for AI R&D <sup>[16](<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>), [17](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>), [18](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>)</sup>.
- OpenAI proposed pretraining loss (perplexity) as a standardized metric for comparing models across labs <sup>[19](<https://thezvi.wordpress.com/2026/11/30/openai-shares-perplexity-as-measure-of-intelligence/>)</sup>.
- Gemini 4 Neon launched after a Google DeepMind talk on post-training, grading agent output like an engineering reviewer, and multi-day agentic engineering tasks <sup>[20](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>)</sup>.
- OpenRouter users spent more on Google-made models than on Anthropic's for the first time in 2026 <sup>[21](<https://x.com/OpenRouter/status/2127441848339988867>)</sup>.
- Mistral's Voxtral Transcribe 3 expands transcription to 53 languages, with a Small variant built on Mistral Small 4 and a Mini variant at $0.003/min, and adds diarization and context biasing <sup>[22](<https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive>)</sup>.
- CellGemma, a new open DeepMind model, predicts how human cells respond to candidate treatments and helped identify drugs that sensitize resistant tumor cells to CAR T therapy, verified in the lab <sup>[23](<https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/>)</sup>.
- Allen AI released DR Tulu 2, an open deep research agent trained in simulated environments <sup>[24](<https://huggingface.co/blog/allenai/dr-tulu2>)</sup> and Olmicro, a family of fully open small hybrid language models for modest hardware <sup>[25](<https://allenai.org/blog/olmicro>)</sup>.
- Looped models can predict several future tokens; the "Floodgates" self-speculative decoding method reaches up to 7.5x lossless acceleration <sup>[26](<https://arxiv.org/abs/2611.33896>)</sup>.
- Airbnb cut LLM evaluation iteration from weeks to about a day by caching generated references and judge scores for a stable baseline <sup>[27](<https://medium.com/airbnb-engineering/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on-14e2d35198b4>)</sup>.
- Agent harness design (tool permissions, session storage, memory, scheduling) differs across Pi, OpenCode, Hermes and OpenClaw even with the same model <sup>[28](<https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses>)</sup>.

## Developer tools and software engineering

- Cursor was rebranded as Grok Build; users must tag @Build instead of @Cursor in Slack and GitHub from December 7 <sup>[29](<https://simonwillison.net/2026/Dec/1/josh-dunsterville/>), [30](<https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/>)</sup>.
- GitHub rebuilt Copilot code review to run several independent AI reviewers on different models and merge their findings <sup>[31](<https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>)</sup>.
- GitHub's command palette is now generally available, with keyboard navigation and accessibility fixes <sup>[32](<https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/>)</sup>.
- GitHub is closing the preview of targeted organization model rules, which end January 12, 2027 <sup>[33](<https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/>)</sup>; it will also introduce organization and enterprise platform limits from January 5, 2027 (soft limit 25,000 users per organization, hard limit 50,000) <sup>[34](<https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/>)</sup>.
- Docker VMM reached general availability for Docker Desktop on macOS, Windows and Linux, with common tasks about twice as fast and automatic memory reclaim <sup>[35](<https://www.docker.com/blog/announcing-docker-vmm-ga/>)</sup>.
- Astral's ty type checker reached 1.0; at OpenAI it gave a median 24x speedup and 73% lower peak memory versus the previous checker <sup>[36](<https://simonwillison.net/2026/Dec/1/ty/>)</sup>.
- Google Antigravity's Orchestrator switches models within a task and came close to Carbon's Terminal-Bench 4.0 success rate while finishing 19% faster <sup>[37](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)</sup>.
- Safari 27 ships a native MCP server inside safaridriver, usable by Claude Code, Codex and Cursor <sup>[38](<https://flaviocopes.com/safari-mcp/>)</sup>.
- OpenSRE investigates failed CI runs by reading logs and proposing fixes, and distinguishes flaky infrastructure from regressions <sup>[39](<https://github.com/Tracer-Cloud/opensre>)</sup>.
- A self-hosted setup runs coding agents in disposable Proxmox VMs, rebuilt with cloud-init and Ansible and driven by Forgejo issue labels <sup>[40](<https://kudmitry.com/articles/self-hosted-software-development-factory/>)</sup>.
- TorchTLX brings architecture-specific kernels to TorchInductor on NVIDIA Hopper/Blackwell and AMD MI300X/MI350X/MI450X, with up to 1.2x speedups from GEMM and attention templates and up to 1.5x from richer fusion <sup>[41](<https://pytorch.org/blog/torchtlx/>)</sup>; TLX.ops reports GEMM kernels up to 1.4x faster than cuBLAS/hipBLASLt <sup>[42](<https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/>)</sup>.
- Ramp built its own coding harness, model router and agent runtime in-house and now sells some of this infrastructure as standalone products <sup>[43](<https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation>)</sup>.
- Ladybird and Datasette releases and other tooling are omitted as routine.

## Infrastructure, cloud and hardware

- Docker VMM and Samsung Heavy's planned floating data center in Texas (two 50 MW units, cooled by the river) show alternative data center designs <sup>[44](<https://www.bloomberg.com/news/articles/2026-11-30/samsung-heavy-hopes-to-build-world-s-first-large-floating-data-center-in-texas?amp%3Butm_source=tldrnewsletter>)</sup>.
- Amazon is launching a multibillion-dollar franchise selling its own AI chips to other companies, to compete with Nvidia <sup>[45](<https://www.bloomberg.com/news/features/2026-11-29/amazon-s-ai-chip-ambitions-set-it-on-a-course-to-compete-with-nvidia?amp%3Butm_source=tldrnewsletter>)</sup>.
- AWS Quick added Quick Docs, Sheets and Slides so people and agents can edit the same files together <sup>[46](<https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html>), [47](<https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work>)</sup>.
- Enterprise networks face heavier load: agentic AI tasks generate an estimated 450% more network traffic than human-driven tasks <sup>[48](<https://www.technologyreview.com/2026/12/01/1148091/raising-the-stakes-for-enterprise-networks-with-ai-modernization/>)</sup>.
- Google's personal knowledge agent plan for Search in 2027 is announced <sup>[49](<https://www.seroundtable.com/google-search-personal-knowledge-agent-42644.html>)</sup>.

## Sources

1. [Post-quantum cryptography is still safe](<https://blog.cloudflare.com/pq-is-still-safe/>) — _blog.cloudflare.com_
2. [Anthropic’s bombshell cryptography breakthrough is kind of fine, actually](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>) — _technologyreview.com_
3. [Anthropic's AI Finds Crack in Quantum-Proof Encryption Standards](<https://www.wsj.com/tech/cybersecurity/anthropics-ai-finds-crack-in-quantum-proof-encryption-standards-2089f97e?amp%3Breflink=desktopwebshare_permalink%3Futm_source%3Dtldrnewsletter>) — _wsj.com_
4. [Leading cryptography researchers launch group for disclosing cryptographic breaks](<https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622>) — _theblock.co_
5. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>) — _github.blog_
6. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/>) — _github.blog_
7. [What to Do If RSA Is Broken: A Playbook for the First Hour, Week, Quarter and Year](<https://piszczek.pl/blog/rsa-break-playbook>) — _piszczek.pl_
8. [Post-quantum cryptography is breaking government censors](<https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors>) — _xetera.dev_
9. [How We Built Datadog's Agentic Vulnerability Hunting System](<https://www.datadoghq.com/blog/datadogs-agentic-vulnerability-hunting-system/>) — _datadoghq.com_
10. [Project C2: new AWS technique spots the rare bugs the most advanced models miss](<https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss>) — _aboutamazon.com_
11. [Caught in 4K: The Rhysida Files](<https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks>) — _cloudsek.com_
12. [FBI Launches Campaign Against AI-Enabled Cyberattacks](<https://www.fbi.gov/investigate/cyber/countershift>) — _fbi.gov_
13. [How Atlan Moved Its Data Platform from Spark and StarRocks to DuckDB on S3](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>) — _duckdb.org_
14. [DuckDB Scales and DuckDB in Amazon Athena](<https://duckdb.org/2026/12/01/duckdb-scales.html>) — _duckdb.org_
15. [How Pinterest Built LLM-Powered Search in 20 Languages With Minimal Training](<https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search>) — _blog.bytebytego.com_
16. [Dario Amodei Calls to Pace the Frontier](<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>) — _darioamodei.com_
17. [Anthropic delays AI model training to address safety, “self improvement” concerns](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>) — _arstechnica.com_
18. [Anthropic CEO Delays Model Training, Urges AI Guardrails](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>) — _axios.com_
19. [OpenAI Shares Perplexity As Measure of Intelligence](<https://thezvi.wordpress.com/2026/11/30/openai-shares-perplexity-as-measure-of-intelligence/>) — _thezvi.wordpress.com_
20. [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>) — _latent.space_
21. [Yesterday, OpenRouter users spent more on models from Google than from Anthropic for the first time in 2026](<https://x.com/OpenRouter/status/2127441848339988867>) — _x.com_
22. [Voxtral Transcribe 3: Under the hood.](<https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive>) — _mistral_
23. [CellGemma: Predicting cell responses to help accelerate cancer research](<https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/>) — _deepmind.google_
24. [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](<https://huggingface.co/blog/allenai/dr-tulu2>) — _huggingface.co_
25. [Olmicro: Efficient Hybrid Models](<https://allenai.org/blog/olmicro>) — _allenai.org_
26. [Looped Models are Fast Multi-Token Predictors](<https://arxiv.org/abs/2611.33896>) — _arxiv 2611.33896_
27. [From weeks to a day: how we made LLM evaluation fast enough to iterate on](<https://medium.com/airbnb-engineering/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on-14e2d35198b4>) — _medium.com_
28. [A Visual Guide to Agent Harnesses](<https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses>) — _newsletter.maartengrootendorst.com_
29. [Quoting Josh Dunsterville](<https://simonwillison.net/2026/Dec/1/josh-dunsterville/>) — _simonwillison.net_
30. [Cursor has been officially Grok-ified](<https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/>) — _engadget.com_
31. [Inside GitHub Copilot Code Review](<https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>) — _github.blog_
32. [The GitHub command palette, rebuilt](<https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/>) — _github.blog_
33. [Targeted organization model rules are closing down](<https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/>) — _github.blog_
34. [Upcoming GitHub platform limits protect the customer experience](<https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/>) — _github.blog_
35. [Announcing Docker VMM GA](<https://www.docker.com/blog/announcing-docker-vmm-ga/>) — _docker.com_
36. [ty 1.0](<https://simonwillison.net/2026/Dec/1/ty/>) — _simonwillison.net_
37. [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>) — _blog.google_
38. [Safari's built-in MCP server for AI coding agents](<https://flaviocopes.com/safari-mcp/>) — _flaviocopes.com_
39. [OpenSRE](<https://github.com/Tracer-Cloud/opensre>) — _github.com_
40. [Self-hosted software development factory](<https://kudmitry.com/articles/self-hosted-software-development-factory/>) — _kudmitry.com_
41. [TorchTLX](<https://pytorch.org/blog/torchtlx/>) — _pytorch.org_
42. [TLX.ops: Bridging Kernel Research and Real-World Performance](<https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/>) — _pytorch.org_
43. [Inside Ramp's AI Transformation](<https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation>) — _newsletter.pragmaticengineer.com_
44. [Samsung Heavy Aims for World's First Large Floating Data Center](<https://www.bloomberg.com/news/articles/2026-11-30/samsung-heavy-hopes-to-build-world-s-first-large-floating-data-center-in-texas?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
45. [Amazon Angles to Take On Nvidia With Its Own AI Chip Business](<https://www.bloomberg.com/news/features/2026-11-29/amazon-s-ai-chip-ambitions-set-it-on-a-course-to-compete-with-nvidia?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
46. [Amazon unveils AI-powered word processor, spreadsheet apps to challenge Microsoft](<https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html>) — _cnbc.com_
47. [AWS Quick's New AI-Native Productivity Tools](<https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work>) — _aboutamazon.com_
48. [Raising the stakes for enterprise networks with AI modernization](<https://www.technologyreview.com/2026/12/01/1148091/raising-the-stakes-for-enterprise-networks-with-ai-modernization/>) — _technologyreview.com_
49. [Google Search To Transform Into Personal Knowledge Agent In 2027](<https://www.seroundtable.com/google-search-personal-knowledge-agent-42644.html>) — _seroundtable.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-19` | Thursday | [Read →](news/en/2026-11-19.md) |
| `2026-11-18` | Wednesday | [Read →](news/en/2026-11-18.md) |
| `2026-11-17` | Tuesday | [Read →](news/en/2026-11-17.md) |

<sub>[Browse the full archive (168) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

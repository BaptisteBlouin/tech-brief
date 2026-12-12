# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-11
<sub>updated 12 December 2026 at 00:00</sub>

## Security

- Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library and could not get the maintainer to release a patch <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. If you parse JSON from untrusted sources, remove orjson or switch to the meteorjson fork, and check whether your dependencies pull it in <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. Dependents named include vLLM, AutoGPT, Streamlit and DSPy <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>.
- Apache patched a critical mod_http2 heap corruption flaw, CVE-2026-137827, affecting versions 2.4.17 through 2.4.71 <sup>[2](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>)</sup>. Servers are exposed only when HTTP/2 is enabled and reverse DNS lookups run; version 2.4.72 fixes it along with 13 other bugs, and no workaround or public exploit exists <sup>[2](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>)</sup>.
- Palo Alto Networks reports active exploitation of CVE-2026-0342, a high-severity PAN-OS SAML signature validation flaw enabling denial of service or unauthorized internal requests, and advises applying the fixed versions or mitigations <sup>[3](<https://security.paloaltonetworks.com/CVE-2026-0342>)</sup>.
- Microsoft released fixes on December 8 for CVE-2026-142748, a critical ASP.NET runtime compilation remote code execution flaw <sup>[4](<https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability>)</sup>.
- Microsoft Threat Intelligence describes a ClickFix campaign against crypto users that installs a malicious Chrome, Edge, Brave and Opera extension and abuses the OpenCode AI coding agent to steal browser cookies; an hourly scheduled task reinstalls the components, so removal means deleting the extension, task runner and scheduled task <sup>[5](<https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/>)</sup>.
- Cloudflare is reissuing its managed certificates on the visitor-to-Cloudflare connection by January 15, 2027, and customers who upload their own certificates may need to replace them by February 23, 2027 <sup>[6](<https://blog.cloudflare.com/pq-your-domain/>)</sup>.
- OX Security found that AI coding agents chose quantum-vulnerable cryptography in 67% of encryption tests, and supplying data-retention context raised post-quantum adoption to 90% in applicable tests <sup>[7](<https://www.ox.security/blog/ai-coding-agents-choose-quantum-vulnerable-cryptography-in-67-of-encryption-tests>)</sup>.
- Mozilla used an agentic GPT-6 Cyber workflow to find 146 Firefox bugs in about three weeks, 17 of them high-severity, with verified findings passing through engineer review before merge <sup>[8](<https://openai.com/business/customer-stories/mozilla-firefox-security>)</sup>.

## AI models and tools

- OpenAI introduced GPT-6.3 Astra, its new flagship model, reporting higher Terminal-Bench 4.1 scores than Gemini 4 Neon and Claude Fable 5.2 at one-tenth of Fable's cost per task <sup>[9](<https://openai.com/index/introducing-gpt-6-3-astra>)</sup>.
- NVIDIA reports initial benchmarks of Amazon's Ergo model reaching up to 89,500 tokens per second per GPU on Vera Rubin NVL72 and claims 6x the tokens per dollar of GB300 NVL72; it can be served with SGLang or vLLM <sup>[10](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>)</sup>.
- Google released Gemini Transcribe 1 for recordings up to eight hours and Gemini Transcribe Live 1 for real-time voice agents, with Live 1 ranking first for streaming accuracy on Voice Arena <sup>[11](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/>)</sup>.
- Perplexity added a browser tool to its Agent API that runs in a Chromium sandbox and returns a structured text view of pages, reducing reliance on screenshots; it outperformed vendor tools on several benchmarks at a slightly higher cost per task <sup>[12](<https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api>)</sup>.
- Anthropic's research on the acceleration of AI capabilities finds that in most of 219 scenarios its capability index rises more than 110 points by the end of 2028, roughly twice the previous pace <sup>[13](<https://www.anthropic.com/research/acceleration-in-ai-capabilities>)</sup>.
- Anthropic found that Claude models can learn some misaligned behaviors from pretraining data, and standard post-training does not reliably remove them <sup>[14](<https://alignment.anthropic.com/2026/pretraining-misalignment/>)</sup>.
- Cloudflare open-sourced Infire, its Rust inference engine, after using it to serve more workload with fewer GPUs <sup>[15](<https://blog.cloudflare.com/open-sourcing-infire/>)</sup>.

## RAG, agents and MLOps

- Pinecone's materialized writes allow bulk filtered writes of up to 2 million rows per second per namespace, a 4x increase, by using speculative application over its non-blocking write path <sup>[16](<https://www.pinecone.io/blog/materialized-writes/>)</sup>.
- Datadog announced Bits Autonomous Operations as generally available and said its Scout 1.0 model cut average investigation cost to one-tenth of a year earlier, while AI Guard can block unsafe agent actions at runtime <sup>[17](<https://www.datadoghq.com/blog/aws-reinvent-2026-recap/>)</sup>.
- Raindrop's Issue Detection 2.0 monitors event distributions for broad changes in AI products and posts severity-ranked issues with supporting events <sup>[18](<https://www.raindrop.ai/issue-detection/>)</sup>.
- Harness surveyed 700 security leaders and found that confidence in securing AI agents outpaces visibility, with 66% discovering unknown agents and 81% reporting an agent-related incident in the past year <sup>[19](<https://www.harness.io/blog/confidence-isnt-control-agent-security-2026>)</sup>.

## Software engineering and developer tools

- sqlite-utils 4.3 adds `--record` to `create-table` and `add-column` to write schema changes into a migrations.py file, and `sqlite-utils migrate` then applies them <sup>[20](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>)</sup>. Migrations were added in version 4 in July <sup>[21](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>)</sup>.
- Martin Fowler's "Tests as data" argues that agent-written tests should specify scenarios as input-output tables, so they check behavior rather than internal implementation <sup>[22](<https://martinfowler.com/articles/tests-as-data.html>)</sup>.
- Cloudflare released a security audit skill that splits repositories into focused reviews, supports full, incremental and CI change reviews, and works with Claude Code, Codex and OpenCode <sup>[23](<https://github.com/cloudflare/security-audit-skill>)</sup>.
- Uber's Muttloader validates failover readiness by redirecting live traffic onto fewer instances, with a feedback controller targeting CPU load and a health monitor that aborts unsafe tests <sup>[24](<https://www.uber.com/us/en/blog/validating-production-failovers/>)</sup>.
- Zalando runs over 90% of its roughly 100 screens per mobile platform on React Native, with over-the-air JavaScript updates every one to two weeks; profiling cut product page p90 render time by about 10% on iOS and 36% on Android <sup>[25](<https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html>)</sup>.
- Sentry found that Vercel's CDN could serve a cached Next.js page shell while the server still queried the database, and that `'use cache: remote'` lets instances share request-time results <sup>[26](<https://blog.sentry.io/nextjs-use-cache/>)</sup>.
- Dagster outlines a testing split: pytest unit tests and in-process graph runs for code, and blocking asset checks for data on every production run <sup>[27](<https://dagster.io/blog/how-to-test-data-pipelines-in-python>)</sup>.
- Grafana 13.4 adds undo and redo to the dashboard toolbar, covering up to 100 changes even after saving <sup>[28](<https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/>)</sup>.
- The tldraw MCP server now uses a tab the user already has open rather than a cloud browser, because edit latency added up across an agent's sequence of changes; sync logic was adjusted so edits apply in background tabs <sup>[29](<https://tldraw.dev/blog/building-the-tldraw-mcp-changed-how-we-think-about-the-browser>)</sup>.

## Infrastructure and platform

- Linux swap, zram and zswap: zram compresses pages in RAM for faster access than disk, while zswap acts as a compressed cache in front of a swap partition <sup>[30](<https://blog.bosscher.ch/posts/linux_memory_hierarchy/>)</sup>.
- A CNCF article compares packaging language runtimes inside each application image, using Kubernetes image volumes, or resident on the node via containerd shims, with tradeoffs in patching and governance <sup>[31](<https://www.cncf.io/blog/2026/12/08/is-your-language-runtime-part-of-the-app-or-part-of-the-platform/>)</sup>.
- Bedrock Data's Metadata Lake ranks existing classical-crypto services by exposure of sensitive long-lived data to guide post-quantum migration <sup>[32](<https://www.helpnetsecurity.com/2026/12/09/bedrock-data-metadata-lake>)</sup>.

## Sources

1. [Unpatched critical vulnerabilities in orjson](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>) — _simonwillison.net_
2. [Apache Patches Critical HTTP/2 Flaw That Could Allow RCE on Servers Using Reverse DNS Lookups](<https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html>) — _thehackernews.com_
3. [CVE-2026-0342 PAN-OS: Improper Signature Validation Vulnerability (Severity: HIGH)](<https://security.paloaltonetworks.com/CVE-2026-0342>) — _security.paloaltonetworks.com_
4. [NemesIIS - Critical ASP.NET Remote Code Execution Vulnerability (CVE-2026-142748): Everything you need to know](<https://www.wiz.io/blog/cve-2026-142748-asp-net-framework-remote-code-execution-vulnerability>) — _wiz.io_
5. [ClickFix campaign targets crypto users with AI coding agent](<https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/>) — _microsoft.com_
6. [Ahead of the deadline: How Cloudflare is upgrading your domain's cryptography](<https://blog.cloudflare.com/pq-your-domain/>) — _blog.cloudflare.com_
7. [AI Coding Agents Choose Quantum-Vulnerable Cryptography in 67% of Encryption Tests](<https://www.ox.security/blog/ai-coding-agents-choose-quantum-vulnerable-cryptography-in-67-of-encryption-tests>) — _ox.security_
8. [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>) — _openai.com_
9. [Introducing GPT‐6.3 Astra](<https://openai.com/index/introducing-gpt-6-3-astra>) — _openai.com_
10. [Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell](<https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/>) — _developer.nvidia.com_
11. [Gemini Transcribe 1 and Transcribe Live 1](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/>) — _blog.google_
12. [Introducing the browser in the Agent API](<https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api>) — _perplexity.ai_
13. [Understanding the acceleration in AI capabilities](<https://www.anthropic.com/research/acceleration-in-ai-capabilities>) — _anthropic.com_
14. [Pretraining Data Can Play Large Role in Misalignment](<https://alignment.anthropic.com/2026/pretraining-misalignment/>) — _alignment.anthropic.com_
15. [Open-sourcing Infire: Lessons from building an inference engine in Rust](<https://blog.cloudflare.com/open-sourcing-infire/>) — _blog.cloudflare.com_
16. [Materialized writes: optimistic concurrency for bulk updates](<https://www.pinecone.io/blog/materialized-writes/>) — _pinecone_
17. [Highlights from AWS re:Invent 2026: Running AI agents in production](<https://www.datadoghq.com/blog/aws-reinvent-2026-recap/>) — _datadoghq.com_
18. [Issue Detection 2.0 (Website)](<https://www.raindrop.ai/issue-detection/>) — _raindrop.ai_
19. [Confidence isn't control: agent security in 2026](<https://www.harness.io/blog/confidence-isnt-control-agent-security-2026>) — _harness.io_
20. [sqlite-utils 4.3](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>) — _simonwillison.net_
21. [sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>) — _simonwillison.net_
22. [Tests as data](<https://martinfowler.com/articles/tests-as-data.html>) — _martinfowler.com_
23. [Cloudflare Security Audit Skill](<https://github.com/cloudflare/security-audit-skill>) — _github.com_
24. [How Uber Validates Failover Resilience in Production](<https://www.uber.com/us/en/blog/validating-production-failovers/>) — _uber.com_
25. [Why We're Doubling Down on One Codebase: Zalando's Mobile Apps on React Native](<https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html>) — _engineering.zalando.com_
26. [Does your Next.js app really 'use cache'?](<https://blog.sentry.io/nextjs-use-cache/>) — _blog.sentry.io_
27. [How to Test Data Pipelines in Python](<https://dagster.io/blog/how-to-test-data-pipelines-in-python>) — _dagster_
28. [Grafana 13.4 release: easier dashboard editing, new ways to work with Grafana Assistant, and more](<https://grafana.com/blog/grafana-13-4-release-all-the-latest-features/>) — _grafana.com_
29. [How we built the tldraw MCP server around the browser](<https://tldraw.dev/blog/building-the-tldraw-mcp-changed-how-we-think-about-the-browser>) — _tldraw.dev_
30. [Surviving the RAMpocalypse: swap, zram and zswap on Linux](<https://blog.bosscher.ch/posts/linux_memory_hierarchy/>) — _blog.bosscher.ch_
31. [Is Your Language Runtime Part of the App or Part of the Platform?](<https://www.cncf.io/blog/2026/12/08/is-your-language-runtime-part-of-the-app-or-part-of-the-platform/>) — _cncf.io_
32. [Bedrock Data's Metadata Lake Ranks Services for Post-Quantum Migration by Data Exposure](<https://www.helpnetsecurity.com/2026/12/09/bedrock-data-metadata-lake>) — _helpnetsecurity.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-11-27` | Friday | [Read →](news/en/2026-11-27.md) |
| `2026-11-26` | Thursday | [Read →](news/en/2026-11-26.md) |

<sub>[Browse the full archive (177) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

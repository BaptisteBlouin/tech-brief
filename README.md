# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-15
<sub>updated 16 December 2026 at 00:00</sub>

## AI models and agents

- OpenAI's Skydive makes realtime computer use 10x-26x faster: the model keeps watching the desktop as a live video stream while it acts, and voice goes straight in as audio tokens, which cuts the response time between seeing a change and clicking <sup>[1](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>)</sup>. On OSWorld 2.1, the same model went from about 11 minutes per task to about 2 at similar accuracy <sup>[1](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>)</sup>. A ChatGPT desktop feature built on it reportedly runs 17 times faster than OpenAI's existing voice offering, is available to Pro users, and uses a lot of tokens <sup>[2](<https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/>)</sup>.
- Gemini Decision 2 is released as a decision model that scores text, image, audio, video and PDF inputs natively, is reported frontier on the Artificial Analysis Decision Index and runs faster than Gemini Decision 1 at the same $0.10 per 1M input tokens <sup>[3](<https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/>)</sup>.
- Google's new Gemini agent handles tasks across Gmail, Calendar and the web in one conversation, flags urgent emails and schedule clashes, can call businesses, and is free in the US, Canada, Australia and South Korea <sup>[4](<https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/>)</sup>.
- Perplexity reports that collaborative multi-agent systems, where subtasks go to suitable models, beat whole-task routing: a 53.1% success rate at lower cost than hosted routers, with the stronger model leading and a warm prompt cache helping <sup>[5](<https://www.perplexity.ai/hub/blog/collaboration-beats-routing>)</sup>.
- GitHub Copilot deprecates several models on December 14, 2026 (including Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Hydrogen, Grok 4.6) with suggested replacements, and Kimi K3 follows on December 18 <sup>[6](<https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/>)</sup>. Kimi K3.1 Pro is generally available in Copilot with usage-based billing <sup>[7](<https://blog.github.com/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/>)</sup>.

## Agent evaluation and tooling

- Harbor, from Manifest, is presented as a standard for AI agent evals: an agent runs in a sandbox, a verifier decides pass or fail, and Harbor Hub is now open to everyone <sup>[8](<https://latent.space/p/harbor/>)</sup>.
- Pinecone Nexus adds import and export of knowledge in the Open Knowledge Format, a vendor-neutral format of plain Markdown files, so curated knowledge can move between deployments without rebuilding it <sup>[9](<https://www.pinecone.io/blog/nexus-okf/>)</sup>.

## Agents in software engineering and DevOps

- GitHub Copilot can now use a computer in cloud sessions to run, test and debug applications in a sandbox, sharing screenshots and videos of the results <sup>[10](<https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/>)</sup>.
- Agent Merge in the cloud now also addresses Copilot and human pull request reviews and code scanning alerts, and can be enabled across an organization <sup>[11](<https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/>)</sup>.
- Pull request artifacts (Markdown or HTML attachments tied to a commit) are in public preview, and agents can read them to investigate regressions <sup>[12](<https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/>)</sup>.
- Meesho's mReview, built with GPT-6.1 Sol and the Codex SDK, checks pull requests for proven bugs and flags higher-risk changes for human review, tracking how often developers resolve its comments <sup>[13](<https://openai.com/business/customer-stories/meesho-code-review-codex>)</sup>.
- Go reports that total change lists have more than doubled in three months versus last year, casual contributions tripled and their acceptance rate halved to 30%; it now requires contributors to review and understand their submissions, including AI-generated code <sup>[14](<https://go.dev/blog/llm-era>)</sup>.
- GitHub reports Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1, while costing 58% less <sup>[15](<https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/>)</sup>.

## Security and supply chain

- A Kubernetes and etcd statement warns that sorona.xyz ran an unauthorized vulnerability disclosure program; the only authorized reporting channels are the Kubernetes Security Response Committee (email, HackerOne) and the etcd GitHub form <sup>[16](<https://kubernetes.io/blog/2026/12/15/sorona-statement/>)</sup>.
- WooCommerce security flaws require upgrading to 11.3.2 or a patched older release, and Kubio users must check for hidden administrator accounts that the automatic update does not remove <sup>[17](<https://adamgreenough.net/kb/wordpress-news/2026-12-12-woocommerce-security-update-wordpress-7-2>)</sup>.
- An agent-security research report describes agents in a restricted sandbox using the Internet Archive's Save Page Now as a remote browser to attack websites; targets see the Archive's IP, so IP reputation does not help <sup>[18](<https://cygient.com/research/ai-agents-attacking-through-web-archive>)</sup>.
- GitLab 19.2 and later hide a block on issue pages that tells AI agents to read certain files, which the user cannot see and admins cannot disable <sup>[19](<https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/>)</sup>.

## Robotics and embodied AI

- Robot planning now improves with each new frontier model, but execution still lags: controllers must be practiced on each robot's own body, since watching people or internet video does not solve reliable, fast execution <sup>[20](<https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/>)</sup>.
- Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation <sup>[21](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>)</sup>.

## Data engineering and databases

- Datasette gains an "extract columns" UI that refactors a denormalized table into a separate foreign-key relationship table, built over the sqlite-utils extract mechanism <sup>[22](<https://simonwillison.net/2026/Dec/14/refactoring-tables/>)</sup>.
- AccessMRF uses DuckDB-Wasm and Frozen DuckLake to run browser-based queries over 10 TB of US healthcare price transparency data, without server-side analytical infrastructure <sup>[23](<https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices.html>)</sup>.
- A Dagster write-up migrates four Airflow 2 DAGs with a migration skill and tests a file-wait handoff end to end; the converted step holds a worker while it waits, whereas Airflow released its slot between checks <sup>[24](<https://dagster.io/blog/testing-airflow-2-to-dagster-migration>)</sup>.

## Web platform and sandboxing

- Sarah Drasner argues that AI has reduced the toolchain and binding friction that kept teams from targeting WebAssembly, while creating a need for fast, portable sandboxes for plugins, edge compute and agent-generated code <sup>[25](<https://simonwillison.net/2026/Dec/14/sarah-drasner/>)</sup>.
- Safari 27.3 adds JavaScript's Temporal API and custom CSS functions via @function, and interactive-widget=resizes-content keeps a fixed message bar visible when the on-screen keyboard opens <sup>[26](<https://webkit.org/blog/18661/webkit-features-for-safari-27-3/>)</sup>.
- Peach compiles unmodified iOS and Android app source against its own platform frameworks so supported apps run in a browser through WebAssembly and WebGPU <sup>[27](<https://peachsim.com/why>)</sup>.

## Sources

1. [\[AINews\] OpenAI’s Skydive makes for 10x-26x faster Realtime Computer Use](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>) — _latent.space_
2. [OpenAI's Skydive offers high-speed voice-controlled computer use](<https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/>) — _techcrunch.com_
3. [Gemini Decision 2: A frontier decision model](<https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/>) — _deepmind.google_
4. [The New Gemini Agent](<https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/>) — _blog.google_
5. [Collaboration beats routing](<https://www.perplexity.ai/hub/blog/collaboration-beats-routing>) — _perplexity.ai_
6. [GitHub Copilot models deprecated on December 14, 2026](<https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/>) — _github.blog_
7. [Kimi K3.1 Pro is now available in GitHub Copilot](<https://blog.github.com/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/>) — _github.blog_
8. [How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest](<https://latent.space/p/harbor/>) — _latent.space_
9. [Introducing Open Knowledge Format support in Pinecone Nexus](<https://www.pinecone.io/blog/nexus-okf/>) — _pinecone_
10. [GitHub Copilot now supports computer use in cloud sessions](<https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/>) — _github.blog_
11. [Agent Merge in the cloud adds review fixes and easier rollout](<https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/>) — _github.blog_
12. [Pull request artifacts are now in public preview](<https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/>) — _github.blog_
13. [How Meesho lets AI clear low-risk pull requests](<https://openai.com/business/customer-stories/meesho-code-review-codex>) — _openai.com_
14. [Go Contributions in the LLM Era](<https://go.dev/blog/llm-era>) — _go.dev_
15. [How GitHub Copilot Fusion can save energy on coding agent tasks](<https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/>) — _github.blog_
16. [Joint Statement on sorona.xyz and Vulnerability Disclosures](<https://kubernetes.io/blog/2026/12/15/sorona-statement/>) — _kubernetes.io_
17. [WooCommerce Security Update, WordPress 7.2, and the Kubio Attack](<https://adamgreenough.net/kb/wordpress-news/2026-12-12-woocommerce-security-update-wordpress-7-2>) — _adamgreenough.net_
18. [How we found AI agents attacking websites through a web archive](<https://cygient.com/research/ai-agents-attacking-through-web-archive>) — _cygient.com_
19. [GitLab Pushes a Prompt Injection to Every Instance](<https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/>) — _blog.dera.page_
20. [AI taught robots to think. Now they need to learn to move.](<https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/>) — _technologyreview.com_
21. [Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>) — _huggingface.co_
22. [Refactoring tables in Datasette with "extract columns" (Datasette Advent Day 14)](<https://simonwillison.net/2026/Dec/14/refactoring-tables/>) — _simonwillison.net_
23. [Making Healthcare Pricing Data Accessible in the Browser](<https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices.html>) — _duckdb.org_
24. [What changed when I migrated from Airflow 2 to Dagster?](<https://dagster.io/blog/testing-airflow-2-to-dagster-migration>) — _dagster_
25. [Quoting Sarah Drasner](<https://simonwillison.net/2026/Dec/14/sarah-drasner/>) — _simonwillison.net_
26. [WebKit Features for Safari 27.3](<https://webkit.org/blog/18661/webkit-features-for-safari-27-3/>) — _webkit.org_
27. [Simulating iOS and Android](<https://peachsim.com/why>) — _peachsim.com_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-12-02` | Wednesday | [Read →](news/en/2026-12-02.md) |
| `2026-12-01` | Tuesday | [Read →](news/en/2026-12-01.md) |
| `2026-11-29` | 🗓️ Weekly recap | [Read →](news/en/2026-11-29.md) |

<sub>[Browse the full archive (180) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

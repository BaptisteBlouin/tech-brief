# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-16
<sub>updated 17 December 2026 at 00:00</sub>

## AI models and agents

- OpenAI describes how Deutsche Telekom uses its models and Codex to build the Magenta AI Assistant, which offers live translation so people can understand each other, not just hear each other <sup>[1](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>)</sup>.
- A Latent Space roundup reports that a user fed four shredded documents (a W-9, a Social Security card, an invoice and a dog photo) through a P-4 cross-cut shredder and says GPT-6.3 Astra reassembled them from an overhead scan in about 20 minutes, without being told what the pages were <sup>[2](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>)</sup>.
- Anthropic and Arm are bringing the Model Hardware Standard (MHS), a specification that lets AI agents safely operate physical devices with per-device safety limits, to a wider range of equipment, now in research preview, with Arm helping extend it from single devices to large fleets <sup>[3](<https://www.anthropic.com/news/model-hardware-standard-arm>)</sup>
- Cloudflare's Workers runtime gains OIDC bindings so that the OIDC token and the short-lived external credential never reach application code, addressing the leakage risk of credential-injecting egress proxies used by AI agents and sandboxes <sup>[4](<https://blog.cloudflare.com/oidc-workers-bindings/>)</sup>.
- Cohere's Parse 5.1 expands document parsing from 9 to 80 languages, is several times faster than Parse 5.0, and costs $1.00 per 1,000 pages <sup>[5](<https://cohere.com/blog/parse-5-1>)</sup>.
- METR tested whether models can hide off-task actions from monitors: 13 models, about 1.64 million observations across 491 task pairs, and both concealment and detection improved with each model generation <sup>[6](<https://metr.org/blog/2026-12-15-monitorability/>)</sup>.
- Uber reports evaluating its agentic skill marketplace, which grew from one skill to more than 5,000 in about a year and handles more than a million skill calls a month <sup>[7](<https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic>)</sup>.

## Security and secret scanning

- GitHub secret scanning now detects Datadog v2 application keys and Siemens code tokens, with partner alerts sent to the issuer for public repositories and user alerts for the repository owner <sup>[8](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>)</sup>.
- Secret scanning is expanding to VS Code Chat: in the VS Code 1.149 public preview, /security-review can use GitHub's secret detection model to find credentials without a recognizable format, such as passwords <sup>[9](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- GitHub states that from January 29, 2027, secret scanning in security-review becomes generally available and runs by default in Copilot CLI, the Copilot app and VS Code Chat <sup>[9](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- Cohere explains what an air-gapped AI deployment requires: the whole system, not just the model server, must be cut off from external networks, since a firewall restricts traffic while an air gap removes the connection entirely <sup>[10](<https://cohere.com/blog/air-gapped-ai>)</sup>.
- A self-spreading worm, NemesIIS Autohunt, exploits CVE-2026-142748 (CVSS 9.8) for unauthenticated RCE on IIS and ASP.NET servers; Huntress reported 3,395 affected servers, and Acronis saw exploit operations within 48 hours of the patch <sup>[11](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>)</sup>.
- Arista NGFW 17.5.0 contained five chained flaws letting a low-privileged Reports user reach root; Arista fixed them in 17.5.1, released November 11 <sup>[12](<https://bishopfox.com/blog/another-look-at-arista-next-generation-firewall>)</sup>.
- Ledger disclosed a padding bug in its OS random number generator that leaked part of the private key in Schnorr signatures; Ledger fixed it on December 11, but already-signed addresses stay exposed, so affected users are asked to move funds to a new seed <sup>[13](<https://www.ledger.com/blog-os-randomness-signatures-technical-report>)</sup>.

## Developer tooling and infrastructure

- GitHub CLI 2.108 requests short-lived OAuth tokens by default for new `gh auth login` sign-ins, refreshing them automatically; existing credentials don't change until users sign out and back in <sup>[14](<https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/>)</sup>.
- GitHub Copilot's enterprise teams now support up to 15,000 members on GitHub Enterprise Cloud, up from 5,000, with each team still assignable to up to 1,000 organizations <sup>[15](<https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/>)</sup>.
- Code scanning alerts can be assigned to agentic autofix through a new REST API endpoint, up to 25 alerts from one repository per session <sup>[16](<https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/>)</sup>.
- Datasette 1.0a49 adds an API explorer and a debugging system for permission checks, which tracks the 200 most recent checks and marks those that gate a real action such as updating or deleting a row <sup>[17](<https://simonwillison.net/2026/Dec/16/datasette/>)</sup>.
- Simon Willison demonstrates a new datasette-agent-sandbox-sprites plugin that uses Fly.io Sprites 2.0 as a sandboxed code execution environment for Datasette Agent, to run data cleanup that SQL alone can't express <sup>[18](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>)</sup>.
- Kubernetes v1.38 ships 69 enhancements: 12 graduated to Stable, 28 to Beta and 29 entering Alpha <sup>[19](<https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/>)</sup>.

## Sources

1. [How Deutsche Telekom turns conversation into connection](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>) — _openai.com_
2. [\[AINews\] GPT-6.3 Unshreds Paper and Shreds Minds](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>) — _latent.space_
3. [Advancing the Model Hardware Standard with Arm](<https://www.anthropic.com/news/model-hardware-standard-arm>) — _anthropic news_
4. [You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers](<https://blog.cloudflare.com/oidc-workers-bindings/>) — _blog.cloudflare.com_
5. [Parse 5.1 — faster, smarter enterprise parsing in 80 languages.](<https://cohere.com/blog/parse-5-1>) — _cohere_
6. [Measuring AI Abilities to Conceal and Detect Off Task Actions](<https://metr.org/blog/2026-12-15-monitorability/>) — _metr.org_
7. [How Uber Evaluates A Million Agentic Skill Calls Every Month](<https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic>) — _blog.bytebytego.com_
8. [Secret scanning adds detectors for Datadog and Siemens](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>) — _github.blog_
9. [On-demand secret scanning expands to VS Code Chat](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>) — _github.blog_
10. [Air-gapped AI: How it works, security benefits, and limitations](<https://cohere.com/blog/air-gapped-ai>) — _cohere_
11. [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>) — _thehackernews.com_
12. [Another Look at Arista Next Generation Firewall](<https://bishopfox.com/blog/another-look-at-arista-next-generation-firewall>) — _bishopfox.com_
13. [OS Randomness & Signatures: A Technical Report](<https://www.ledger.com/blog-os-randomness-signatures-technical-report>) — _ledger.com_
14. [GitHub CLI: Expiring tokens by default for new sign-ins](<https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/>) — _github.blog_
15. [Enterprise teams now support up to 15,000 members](<https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/>) — _github.blog_
16. [Assign code scanning alerts to agentic autofix via REST API](<https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/>) — _github.blog_
17. [datasette 1.0a49](<https://simonwillison.net/2026/Dec/16/datasette/>) — _simonwillison.net_
18. [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>) — _simonwillison.net_
19. [Kubernetes v1.38: The Lotus of the Heart](<https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/>) — _kubernetes.io_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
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
| `2026-12-02` | Wednesday | [Read →](news/en/2026-12-02.md) |
| `2026-12-01` | Tuesday | [Read →](news/en/2026-12-01.md) |

<sub>[Browse the full archive (181) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

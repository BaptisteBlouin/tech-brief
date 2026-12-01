# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-01
<sub>updated 1 December 2026 at 12:00</sub>

## Security and cryptography

- Anthropic published four math papers on lattice-based cryptography, with a Lean formalization; the main paper proposes new strategies against the lattice problems underlying the post-quantum algorithms ML-DSA and ML-KEM <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>), [2](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>)</sup>.
- Cloudflare states this research is purely theoretical and does not affect deployed cryptosystems, noting that 73% of human traffic to Cloudflare is already post-quantum encrypted <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>)</sup>.
- GitHub will reject OAuth authorization requests whose redirect URI contains a URL fragment starting February 1, 2027, because fragments can be used to intercept authorization codes or tokens; apps with such callbacks should remove the fragment now <sup>[3](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>)</sup>.

## Data engineering

- Atlan moved its data platform to DuckDB running in-process on Parquet and Apache Iceberg tables in Amazon S3, and replaced StarRocks with an ephemeral-compute DuckDB service at about 40% lower cost <sup>[4](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.
- Atlan reports that several of its patches have landed in DuckDB 2.0 <sup>[4](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.

## Sources

1. [Post-quantum cryptography is still safe](<https://blog.cloudflare.com/pq-is-still-safe/>) — _blog.cloudflare.com_
2. [Anthropic’s bombshell cryptography breakthrough is kind of fine, actually](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>) — _technologyreview.com_
3. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>) — _github.blog_
4. [How Atlan Moved Its Data Platform from Spark and StarRocks to DuckDB on S3](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>) — _duckdb.org_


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

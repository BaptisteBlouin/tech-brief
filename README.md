# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-23
<sub>updated 23 December 2026 at 12:01</sub>

## Agents and coding with AI

- Anthropic's Boris Cherny says Claude wrote a low single-digit percentage of merged code at Anthropic when Claude Code launched in February 2025, and more than 80% fifteen months later, now nearly 100% <sup>[1](<https://simonwillison.net/2026/Dec/23/boris-cherny/>)</sup>. He reports he has not written a line by hand in over a year, and the Claude Code team gave up long-term roadmapping in favor of iterating on a shorter cycle <sup>[1](<https://simonwillison.net/2026/Dec/23/boris-cherny/>)</sup>.
- Micro1 announced it acquired OpenHands, the open-source coding agent formerly OpenDevin, for over $100M including retention packages; micro1 was already one of OpenHands' largest customers, using its agent runs to build training environments and evals for labs <sup>[2](<https://latent.space/p/ainews-openhands-micro1/>)</sup>.

## LLM tooling and models

- The llm-anthropic 0.32 plugin adds support for claude-opus-5.6 and claude-sonnet-5.6 <sup>[3](<https://simonwillison.net/2026/Dec/22/llm-anthropic/>)</sup>.
- Datasette-export-database 0.3a3 fixes a bug where exporting a database with a malicious filename could trigger code execution <sup>[4](<https://simonwillison.net/2026/Dec/22/datasette-export-database/>)</sup>.
- The asgi-gzip 0.4 release catches up to Starlette's current gzip implementation, including running compression for large responses in a thread (except on Pyodide, which lacks extra threads) <sup>[5](<https://simonwillison.net/2026/Dec/22/asgi-gzip/>)</sup>.

## Data engineering and analytics

- Hex describes how DuckDB grew inside its product in three stages: connecting SQL and Python, supporting agent-driven analysis, and becoming an embedded component of its rebuilt execution engine that handles queries, transformations and interactive app behavior after data is retrieved from the warehouse <sup>[6](<https://duckdb.org/2026/12/23/hex-agent-infrastructure.html>)</sup>.

## Observability and performance

- Simon Willison shows Alex Garcia's Datasette Advent video, which uses OpenTelemetry traces to track down a slow SQL query on a dashboard built on 7 million flights, then fixes it with indexes; it features the datasette-otel-viewer, OTLP exporter and file exporter plugins <sup>[7](<https://simonwillison.net/2026/Dec/22/opentelemetry-traces/>)</sup>.

## Sources

1. [Quoting Boris Cherny](<https://simonwillison.net/2026/Dec/23/boris-cherny/>) — _simonwillison.net_
2. [\[AINews\] The $100M market for your company's data](<https://latent.space/p/ainews-openhands-micro1/>) — _latent.space_
3. [llm-anthropic 0.32](<https://simonwillison.net/2026/Dec/22/llm-anthropic/>) — _simonwillison.net_
4. [datasette-export-database 0.3a3](<https://simonwillison.net/2026/Dec/22/datasette-export-database/>) — _simonwillison.net_
5. [asgi-gzip 0.4](<https://simonwillison.net/2026/Dec/22/asgi-gzip/>) — _simonwillison.net_
6. [From SQL Bridge to Agent Infrastructure: DuckDB at Hex](<https://duckdb.org/2026/12/23/hex-agent-infrastructure.html>) — _duckdb.org_
7. [Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](<https://simonwillison.net/2026/Dec/22/opentelemetry-traces/>) — _simonwillison.net_


## Recent archive

_One file per day — the latest 14 are shown below._

| Date | Day | |
|:--|:--|--:|
| `2026-12-22` | Tuesday | [Read →](news/en/2026-12-22.md) |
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

<sub>[Browse the full archive (187) →](news/en/)</sub>

---
<sub>Auto‑generated twice a day · source: [live tech‑watch](https://baptisteblouin.fr/veille.en.html)</sub>

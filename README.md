# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 News automatically published from my tech‑watch on **[baptisteblouin.fr](https://baptisteblouin.fr/veille.en.html)** — generated twice a day, no human in the loop.
>
> Daily tech‑watch digest — AI/ML, LLM tooling, RAG & agents, MLOps, DevOps, cloud, infra and developer tools.
> _Updated twice a day · full archive kept in the repo._
> 🇫🇷 [Version française](README_fr.md)

### Latest digest — 2026-12-11
<sub>updated 11 December 2026 at 12:01</sub>

## Security

- Trail of Bits found critical vulnerabilities in the orjson Python/C JSON parsing library and could not get the maintainer to release a patch <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. If you parse JSON from untrusted sources, the advice is to act now: remove orjson or switch to the meteorjson fork, and check whether your dependencies pull it in <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. Dependents named include vLLM, AutoGPT, Streamlit and DSPy <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>.

## Developer tools and data engineering

- sqlite-utils 4.3 adds CLI support for creating and updating migration files: `create-table` and `add-column` accept `--record` to write the change into a migrations.py file instead of applying it, and `sqlite-utils migrate` then applies those migrations to a database <sup>[2](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>)</sup>. Migrations were added to sqlite-utils in version 4 in July <sup>[3](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>)</sup>, and the accompanying video demonstrates the workflow <sup>[3](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>)</sup>.

## Sources

1. [Unpatched critical vulnerabilities in orjson](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>) — _simonwillison.net_
2. [sqlite-utils 4.3](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>) — _simonwillison.net_
3. [sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>) — _simonwillison.net_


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

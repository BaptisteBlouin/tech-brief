# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-01
<sub>mis à jour le 1 décembre 2026 à 12:00</sub>

## Sécurité et cryptographie

- Anthropic a publié quatre articles de mathématiques sur la cryptographie basée sur les réseaux (lattice-based cryptography), accompagnés d'une formalisation en Lean ; l'article principal propose de nouvelles stratégies contre les problèmes de réseaux sur lesquels reposent les algorithmes post-quantiques ML-DSA et ML-KEM <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>), [2](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>)</sup>.
- Cloudflare indique que cette recherche est purement théorique et n'affecte pas les cryptosystèmes déployés, en soulignant que 73 % du trafic humain vers Cloudflare est déjà chiffré de manière post-quantique <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>)</sup>.
- GitHub rejettera à partir du 1er février 2027 les demandes d'autorisation OAuth dont l'URI de redirection contient un fragment d'URL, car les fragments peuvent être utilisés pour intercepter les codes ou jetons d'autorisation ; les applications dont les rappels comportent un tel fragment doivent le supprimer dès maintenant <sup>[3](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>)</sup>.

## Ingénierie des données

- Atlan a migré sa plateforme de données vers DuckDB, exécuté en processus (in-process) sur des tables Parquet et Apache Iceberg stockées dans Amazon S3, et a remplacé StarRocks par un service DuckDB à calcul éphémère, pour un coût inférieur d'environ 40 % <sup>[4](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.
- Atlan indique que plusieurs de ses correctifs ont été intégrés à DuckDB 2.0 <sup>[4](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.

## Sources

1. [Post-quantum cryptography is still safe](<https://blog.cloudflare.com/pq-is-still-safe/>) — _blog.cloudflare.com_
2. [Anthropic’s bombshell cryptography breakthrough is kind of fine, actually](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>) — _technologyreview.com_
3. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>) — _github.blog_
4. [How Atlan Moved Its Data Platform from Spark and StarRocks to DuckDB on S3](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>) — _duckdb.org_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-01` | Mardi | [Lire →](news/fr/2026-12-01.md) |
| `2026-11-29` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-29.md) |
| `2026-11-28` | Samedi | [Lire →](news/fr/2026-11-28.md) |
| `2026-11-27` | Vendredi | [Lire →](news/fr/2026-11-27.md) |
| `2026-11-26` | Jeudi | [Lire →](news/fr/2026-11-26.md) |
| `2026-11-25` | Mercredi | [Lire →](news/fr/2026-11-25.md) |
| `2026-11-24` | Mardi | [Lire →](news/fr/2026-11-24.md) |
| `2026-11-23` | Lundi | [Lire →](news/fr/2026-11-23.md) |
| `2026-11-22` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-22.md) |
| `2026-11-21` | Samedi | [Lire →](news/fr/2026-11-21.md) |
| `2026-11-20` | Vendredi | [Lire →](news/fr/2026-11-20.md) |
| `2026-11-19` | Jeudi | [Lire →](news/fr/2026-11-19.md) |
| `2026-11-18` | Mercredi | [Lire →](news/fr/2026-11-18.md) |
| `2026-11-17` | Mardi | [Lire →](news/fr/2026-11-17.md) |

<sub>[Parcourir toute l’archive (168) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

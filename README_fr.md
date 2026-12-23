# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-23
<sub>mis à jour le 23 décembre 2026 à 12:01</sub>

## Agents et codage assisté par IA

- Boris Cherny, d'Anthropic, indique que Claude a écrit un pourcentage à un chiffre dans le code fusionné chez Anthropic au lancement de Claude Code en février 2025, puis plus de 80 % quinze mois plus tard, et désormais près de 100 % <sup>[1](<https://simonwillison.net/2026/Dec/23/boris-cherny/>)</sup>. Il affirme n'avoir pas écrit une seule ligne à la main depuis plus d'un an, et l'équipe de Claude Code a renoncé à la planification à long terme au profit d'itérations sur un cycle plus court <sup>[1](<https://simonwillison.net/2026/Dec/23/boris-cherny/>)</sup>.
- Micro1 a annoncé avoir acquis OpenHands, l'agent de codage open source anciennement connu sous le nom d'OpenDevin, pour plus de 100 M$, primes de rétention comprises ; micro1 était déjà l'un des principaux clients d'OpenHands, utilisant ses exécutions d'agents pour construire des environnements d'entraînement et des évaluations pour les laboratoires <sup>[2](<https://latent.space/p/ainews-openhands-micro1/>)</sup>.

## Outillage et modèles LLM

- Le plugin llm-anthropic 0.32 ajoute la prise en charge de claude-opus-5.6 et claude-sonnet-5.6 <sup>[3](<https://simonwillison.net/2026/Dec/22/llm-anthropic/>)</sup>.
- Datasette-export-database 0.3a3 corrige un bogue où l'export d'une base de données dont le nom de fichier était malveillant pouvait déclencher une exécution de code <sup>[4](<https://simonwillison.net/2026/Dec/22/datasette-export-database/>)</sup>.
- La version 0.4 d'asgi-gzip rattrape l'implémentation actuelle de gzip de Starlette, notamment en exécutant la compression des grandes réponses dans un thread (sauf sur Pyodide, qui ne dispose pas de threads supplémentaires) <sup>[5](<https://simonwillison.net/2026/Dec/22/asgi-gzip/>)</sup>.

## Ingénierie des données et analytique

- Hex décrit comment DuckDB s'est développé au sein de son produit en trois étapes : la connexion de SQL et de Python, la prise en charge de l'analyse pilotée par des agents, et son intégration comme composant embarqué de son moteur d'exécution reconstruit, qui gère les requêtes, les transformations et le comportement interactif des applications une fois les données extraites de l'entrepôt <sup>[6](<https://duckdb.org/2026/12/23/hex-agent-infrastructure.html>)</sup>.

## Observabilité et performance

- Simon Willison présente la vidéo Datasette Advent d'Alex Garcia, qui utilise des traces OpenTelemetry pour localiser une requête SQL lente sur un tableau de bord construit sur 7 millions de vols, puis la corrige à l'aide d'index ; elle met en avant les plugins datasette-otel-viewer, OTLP exporter et file exporter <sup>[7](<https://simonwillison.net/2026/Dec/22/opentelemetry-traces/>)</sup>.

## Sources

1. [Quoting Boris Cherny](<https://simonwillison.net/2026/Dec/23/boris-cherny/>) — _simonwillison.net_
2. [\[AINews\] The $100M market for your company's data](<https://latent.space/p/ainews-openhands-micro1/>) — _latent.space_
3. [llm-anthropic 0.32](<https://simonwillison.net/2026/Dec/22/llm-anthropic/>) — _simonwillison.net_
4. [datasette-export-database 0.3a3](<https://simonwillison.net/2026/Dec/22/datasette-export-database/>) — _simonwillison.net_
5. [asgi-gzip 0.4](<https://simonwillison.net/2026/Dec/22/asgi-gzip/>) — _simonwillison.net_
6. [From SQL Bridge to Agent Infrastructure: DuckDB at Hex](<https://duckdb.org/2026/12/23/hex-agent-infrastructure.html>) — _duckdb.org_
7. [Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)](<https://simonwillison.net/2026/Dec/22/opentelemetry-traces/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-22` | Mardi | [Lire →](news/fr/2026-12-22.md) |
| `2026-12-21` | Lundi | [Lire →](news/fr/2026-12-21.md) |
| `2026-12-20` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-20.md) |
| `2026-12-19` | Samedi | [Lire →](news/fr/2026-12-19.md) |
| `2026-12-18` | Vendredi | [Lire →](news/fr/2026-12-18.md) |
| `2026-12-17` | Jeudi | [Lire →](news/fr/2026-12-17.md) |
| `2026-12-16` | Mercredi | [Lire →](news/fr/2026-12-16.md) |
| `2026-12-15` | Mardi | [Lire →](news/fr/2026-12-15.md) |
| `2026-12-13` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-13.md) |
| `2026-12-12` | Samedi | [Lire →](news/fr/2026-12-12.md) |
| `2026-12-11` | Vendredi | [Lire →](news/fr/2026-12-11.md) |
| `2026-12-10` | Jeudi | [Lire →](news/fr/2026-12-10.md) |
| `2026-12-08` | Mardi | [Lire →](news/fr/2026-12-08.md) |
| `2026-12-07` | Lundi | [Lire →](news/fr/2026-12-07.md) |

<sub>[Parcourir toute l’archive (187) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

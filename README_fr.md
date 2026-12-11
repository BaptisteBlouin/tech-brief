# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-11
<sub>mis à jour le 11 décembre 2026 à 12:01</sub>

## Sécurité

- Trail of Bits a découvert des vulnérabilités critiques dans la bibliothèque d'analyse JSON orjson (Python/C) et n'a pas pu obtenir de correctif de la part du mainteneur <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. Si vous analysez du JSON provenant de sources non fiables, le conseil est d'agir sans attendre : supprimez orjson ou passez au fork meteorjson, et vérifiez si vos dépendances l'intègrent <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>. Parmi les projets dépendants cités figurent vLLM, AutoGPT, Streamlit et DSPy <sup>[1](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>)</sup>.

## Outils pour développeurs et ingénierie des données

- sqlite-utils 4.3 ajoute la prise en charge en ligne de commande pour la création et la mise à jour de fichiers de migration : `create-table` et `add-column` acceptent `--record`, qui inscrit la modification dans un fichier migrations.py au lieu de l'appliquer, puis `sqlite-utils migrate` applique ces migrations à une base de données <sup>[2](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>)</sup>. Les migrations ont été introduites dans sqlite-utils en version 4 en juillet <sup>[3](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>)</sup>, et la vidéo associée présente ce fonctionnement <sup>[3](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>)</sup>.

## Sources

1. [Unpatched critical vulnerabilities in orjson](<https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/>) — _simonwillison.net_
2. [sqlite-utils 4.3](<https://simonwillison.net/2026/Dec/10/sqlite-utils/>) — _simonwillison.net_
3. [sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)](<https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-11` | Vendredi | [Lire →](news/fr/2026-12-11.md) |
| `2026-12-10` | Jeudi | [Lire →](news/fr/2026-12-10.md) |
| `2026-12-08` | Mardi | [Lire →](news/fr/2026-12-08.md) |
| `2026-12-07` | Lundi | [Lire →](news/fr/2026-12-07.md) |
| `2026-12-06` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-06.md) |
| `2026-12-05` | Samedi | [Lire →](news/fr/2026-12-05.md) |
| `2026-12-04` | Vendredi | [Lire →](news/fr/2026-12-04.md) |
| `2026-12-03` | Jeudi | [Lire →](news/fr/2026-12-03.md) |
| `2026-12-02` | Mercredi | [Lire →](news/fr/2026-12-02.md) |
| `2026-12-01` | Mardi | [Lire →](news/fr/2026-12-01.md) |
| `2026-11-29` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-29.md) |
| `2026-11-28` | Samedi | [Lire →](news/fr/2026-11-28.md) |
| `2026-11-27` | Vendredi | [Lire →](news/fr/2026-11-27.md) |
| `2026-11-26` | Jeudi | [Lire →](news/fr/2026-11-26.md) |

<sub>[Parcourir toute l’archive (177) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

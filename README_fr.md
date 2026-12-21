# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-21
<sub>mis à jour le 21 décembre 2026 à 12:01</sub>

## DevOps et outils pour développeurs

- GitHub propose désormais un webhook code_scanning_analysis qui se déclenche avec un événement completed lorsqu'un import SARIF termine son traitement, qu'il réussisse ou échoue, si bien que les intégrations n'ont plus besoin d'interroger l'API <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. En cas de succès, la charge utile renvoie vers les analyses produites ; en cas d'échec, elle contient des messages d'erreur assainis et, pour les imports issus de GitHub Actions, les détails de l'exécution du workflow permettant de rattacher l'import à son run <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. La fonctionnalité est en préversion publique sur GitHub.com <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>.

## Ingénierie des données et IA

- Un article d'archive de Data Engineering Weekly revient sur la manière dont les pipelines générés par l'IA transforment le métier : il soutient que la part irréductible de l'ingénierie des données a toujours été le sens des données plutôt que leur déplacement, et que le framework ETL n'a jamais été conçu pour saisir ce sens <sup>[2](<https://www.dataengineeringweekly.com/p/from-the-archives-data-engineering>)</sup>.

## Sources

1. [Code scanning webhook for completed SARIF uploads](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>) — _github.blog_
2. [\[From the Archives\] Data Engineering After AI](<https://www.dataengineeringweekly.com/p/from-the-archives-data-engineering>) — _dataengineeringweekly.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-12-06` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-06.md) |
| `2026-12-05` | Samedi | [Lire →](news/fr/2026-12-05.md) |

<sub>[Parcourir toute l’archive (185) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

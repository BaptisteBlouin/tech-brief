# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-04
<sub>mis à jour le 4 décembre 2026 à 12:01</sub>

## Infrastructure et modèles d'IA

- Cognition a levé plus de 3 milliards de dollars à une valorisation de 78 milliards de dollars, contre 48 milliards en septembre ; son chiffre d'affaires annualisé est passé d'environ 900 millions à plus de 1,4 milliard de dollars, et le nombre quotidien de PR fusionnées via Devin a augmenté de 95 % <sup>[1](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>)</sup>.
- Baseten a levé 3 milliards de dollars à une valorisation de 30 milliards de dollars, en deux tranches, et indique que son chiffre d'affaires annualisé a triplé depuis sa dernière levée <sup>[1](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>)</sup>.
- Amazon présente Trainium4 comme offrant sa pleine valeur pour l'IA en 4 bits, et indique que des agents d'IA ont mené des centaines d'expériences d'optimisation de la consommation électrique en parallèle, réduisant une tâche de mise au point de puce qui prenait des mois à moins d'une semaine <sup>[2](<https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted>)</sup>.

## Outils pour développeurs et agents de codage IA

- L'authentification serveur à serveur de Copilot est désormais généralement disponible : les services construits avec le SDK Copilot peuvent utiliser des jetons d'installation GitHub App à courte durée de vie, la consommation étant facturée à l'organisation où l'application est installée <sup>[3](<https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/>)</sup>.
- La revue de code Copilot ajoute désormais en préversion publique des analyses de vulnérabilités des dépendances et de conformité des licences, signalant les paquets à risque dans la pull request qui les ajoute <sup>[4](<https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/>)</sup>.
- La page Overview des pull requests a gagné la possibilité de retirer une PR de la file de fusion depuis l'en-tête, ainsi qu'un comportement plus clair concernant l'état de préparation à la revue et la confirmation de fusion <sup>[5](<https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/>)</sup>.

## Sécurité et analyse statique

- CodeQL 2.27.5 ajoute la détection de la désérialisation non sûre en Rust et suit les entrées des serveurs MCP en JavaScript, TypeScript et Python <sup>[6](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>)</sup>.
- CodeQL 2.27.6 met à jour le JDK embarqué vers Temurin jdk-25.0.5.1+2 pour atténuer Java4Shell (CVE-2026-114938) <sup>[6](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>)</sup>.

## Agents et outils pratiques

- Lauren Tan et Matt Palmer présentent Grok Bot 1.0, un bot qui rejoint les fils Slack et les réunions et reprend le travail ensuite, grâce à un accès aux bases de connaissances de l'équipe <sup>[7](<https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/>)</sup>.

## Sources

1. [\[AINews\] Bots drive Cognition to $78B, Baseten at $30B — Bots are Hot!](<https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/>) — _latent.space_
2. [AWS Trainium4 delivers the full value of 4-bit AI, with almost nothing wasted](<https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted>) — _amazon.science_
3. [GitHub Copilot server-to-server authentication is now generally available](<https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/>) — _github.blog_
4. [Copilot code review: Dependency vulnerability and license compliance scans](<https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/>) — _github.blog_
5. [Pull request Overview updates for comments and reviews](<https://blog.github.com/changelog/2026-12-03-pull-request-overview-page-improvements-nov-16-30-public-preview/>) — _github.blog_
6. [CodeQL 2.27.5/6 improves precision and updates bundled JDK](<https://blog.github.com/changelog/2026-12-04-codeql-2-27-5-6-improves-precision-and-updates-bundled-jdk/>) — _github.blog_
7. [Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI](<https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/>) — _latent.space_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-04` | Vendredi | [Lire →](news/fr/2026-12-04.md) |
| `2026-12-03` | Jeudi | [Lire →](news/fr/2026-12-03.md) |
| `2026-12-02` | Mercredi | [Lire →](news/fr/2026-12-02.md) |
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

<sub>[Parcourir toute l’archive (171) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

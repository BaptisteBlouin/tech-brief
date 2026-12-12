# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-12
<sub>mis à jour le 12 décembre 2026 à 12:01</sub>

## Modèles d'IA et outils LLM

- OpenAI a publié GPT-6.3 Astra, que la couverture de son lancement décrit comme plus intelligent, environ 3 fois moins cher par tâche, doté d'une compréhension native de l'audio et de la vidéo et d'un nouveau mode persistant (Persistent Mode) <sup>[1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>. Sur le benchmark KernelGen 1P d'OpenAI, le passage du mode à effort maximal au mode persistant a fait passer le score de 60.8 % à 76.5 % <sup>[1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>.
- GPT-6.3 Astra est désormais disponible en général dans GitHub Copilot pour les utilisateurs Pro+, Max, Business et Enterprise, à destination du codage agentique, des tâches de longue durée et du travail en terminal <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>. Lors des premiers tests, il a égalé ou dépassé GPT-6.2 Astra sur les tâches de terminal avec moins de tokens et d'étapes, et il a détecté près de deux fois plus de problèmes réels en revue de code que GPT-6.1 Sol <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>. Il est facturé au tarif public du fournisseur dans le cadre de la facturation à l'usage <sup>[2](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>)</sup>.
- Le plugin datasette-graphql ajoute un point de terminaison GraphQL à Datasette et, via Datasette Agent, une assistance IA pour la construction de requêtes GraphQL, démontrée avec GPT-6.3 Astra <sup>[3](<https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/>), [1](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>)</sup>.

## Politique affectant les modèles à poids ouverts

- Le TRACE Act, présenté au Congrès, exigerait que les personnes qui téléversent des modèles concernés présentent une pièce d'identité officielle, et que celles qui les téléchargent communiquent leur nom, leur pays, leur affiliation, une adresse e-mail et un numéro de téléphone vérifiés, y compris lorsqu'elles récupèrent les poids en ligne de commande <sup>[4](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>)</sup>.
- La couverture du projet de loi note que le seuil des modèles de fondation est fondé sur le nombre total de paramètres, de sorte que la quantification et le routage par mélange d'experts ne réduiraient pas ce nombre <sup>[4](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>)</sup>.

## Outillage développeur et pratiques d'ingénierie

- GitHub a corrigé un bogue qui comptabilisait la revue de code Copilot comme une activité de l'agent cloud ; chaque revue est désormais comptée une seule fois dans session_count. Les compteurs de l'agent cloud et de la revue de code pourraient donc baisser à partir des rapports du 10 décembre 2026, sans que l'usage réel ne change <sup>[5](<https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/>)</sup>.

## Sources

1. [\[AINews\] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode](<https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/>) — _latent.space_
2. [GPT-6.3 Astra in GitHub Copilot](<https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/>) — _github.blog_
3. [Adding GraphQL support to Datasette, and assembling queries with Datasette Agent (Advent Day 11)](<https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/>) — _simonwillison.net_
4. [\[AINews\] TRACE Act tracks Open Weights Downloads](<https://latent.space/p/ainews-template-substack-style-02ee96225573512b/>) — _latent.space_
5. [Improvements to GitHub Copilot usage reporting](<https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/>) — _github.blog_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-12` | Samedi | [Lire →](news/fr/2026-12-12.md) |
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

<sub>[Parcourir toute l’archive (178) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

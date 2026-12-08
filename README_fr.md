# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-08
<sub>mis à jour le 8 décembre 2026 à 12:00</sub>

## Modèles d'IA et recherche

- NeurIPS 2026 se tient actuellement à Sydney avec 30 709 soumissions à la piste principale, soit une hausse de 42 % par rapport à l'année précédente <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. Un épisode de latent.space a recueilli les choix de plusieurs chercheurs parmi les articles marquants, dont Recursive Language Models, où le modèle dispose d'un REPL et peut écrire du code pour inspecter de longues entrées et s'appeler lui-même sur des fragments plus petits <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.
- Parmi les autres articles mis en avant figurent Finetuning with Sampling, qui adapte des exemples d'experts pour les rapprocher des sorties propres du modèle avant un fine-tuning supervisé <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>, et LeJEPA, qui apprend des représentations en prédisant une vue d'une entrée à partir d'une autre dans l'espace des embeddings, avec une distribution cible gaussienne <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.

## Outils LLM et outils pour développeurs

- La CLI LLM de Simon Willison a gagné la prise en charge du raisonnement : les jetons de raisonnement s'affichent en gris sur stderr et sont accessibles via l'API Python, deux fonctionnalités introduites dans LLM 0.32 <sup>[2](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.
- La nouvelle commande `llm openai endpoint` exécute des prompts sur n'importe quel point de terminaison compatible avec l'API OpenAI, par exemple un llama-server local, et peut être lancée sans installation via uvx <sup>[2](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.

## Sécurité et infrastructure

- Hugging Face fera tourner les clés d'hôte SSH de hf.co, ssh.hf.space et ssh.hf.jobs le 9 décembre 2026 à 09:00 UTC, en ajoutant des clés d'hôte post-quantiques <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.
- Ce changement supprime également l'acceptation des signatures RSA utilisant SHA-1 (`ssh-rsa`) sur ces points de terminaison, tandis que les clés RSA continuent de fonctionner avec les signatures SHA-2 prises en charge par les clients OpenSSH depuis la version 7.2 <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>. Les utilisateurs de Git disposant de dépôts distants `(address removed)`, ainsi que les CI et automatisations utilisant SSH, sont concernés <sup>[3](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.

## Sources

1. [\[AINews\] Top 100 Papers of 2026 and NeurIPS 2026 field report](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>) — _latent.space_
2. [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](<https://simonwillison.net/2026/Dec/7/llm/>) — _simonwillison.net_
3. [Post-quantum SSH on the Hub](<https://huggingface.co/blog/ssh-post-quantum>) — _huggingface.co_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-25` | Mercredi | [Lire →](news/fr/2026-11-25.md) |
| `2026-11-24` | Mardi | [Lire →](news/fr/2026-11-24.md) |
| `2026-11-23` | Lundi | [Lire →](news/fr/2026-11-23.md) |

<sub>[Parcourir toute l’archive (174) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

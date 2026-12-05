# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-05
<sub>mis à jour le 5 décembre 2026 à 12:01</sub>

## Modèles d'IA et recherche

- Anthropic a publié sa courbe de perte de pré-entraînement, qui couvre Claude 1 jusqu'à trois modèles internes non publiés, rejoignant ainsi OpenAI et MAI dans la représentation de cette métrique de rythme <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. Comme Anthropic a utilisé sa propre base de code, sa courbe ne peut pas être placée sur la même échelle que les autres, bien que les auteurs la jugent « assez proche » <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- Anthropic note que Sonnet 3.5, 3.6 et 3.7 avaient une perte de pré-entraînement presque identique, mais que leur score sur son Epoch Capabilities Index a augmenté (130, 133, 140), car le post-entraînement s'est amélioré alors que le modèle de base est resté le même <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. L'entreprise soutient aussi que régir l'entraînement par le nombre de FLOP aurait été inefficace, puisque la plupart des modèles Claude de 2026 se situent sous le seuil de SB 53 <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- FantasticML est un benchmark de 48 tâches de recherche en apprentissage automatique vérifiées par des experts, construit parce que les LLM n'ont progressé de façon surhumaine que dans les domaines où les résultats peuvent être vérifiés de manière fiable <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>. Selon cette vérification, les agents de pointe dépassent l'état de l'art humain sur presque <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>.

## Plateformes de développement et DevOps

- GitHub a déployé la vérification des adresses e-mail de contact de facturation pour les organisations et les comptes entreprise, afin de contrer le risque d'usurpation de marque <sup>[3](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>. Les contacts non vérifiés affichent un badge mais reçoivent quand même les e-mails de facturation, et les administrateurs peuvent renvoyer les e-mails de vérification <sup>[3](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>.

## Python et outillage

- Simon Willison explique que Datasette Lite exécute entièrement dans le navigateur l'application Python Datasette grâce à WebAssembly et Pyodide <sup>[4](<https://simonwillison.net/2026/Dec/4/datasette-lite/>)</sup>.
- L'intervention de Simon Willison dans le podcast Talk Python porte sur Datasette Lite, Datasette Agent, et sur la raison pour laquelle Python 3.15 lui permet de commencer à utiliser Python 3.11 <sup>[5](<https://simonwillison.net/2026/Dec/4/talk-python/>)</sup>.

## Sources

1. [\[AINews\] Anthropic joins OpenAI and MAI to shows its Pretraining Curve.](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>) — _latent.space_
2. [Fantastic ML Discoveries and Where to Find Them](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>) — _bair.berkeley.edu_
3. [Billing contact email verification is now available](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>) — _github.blog_
4. [Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)](<https://simonwillison.net/2026/Dec/4/datasette-lite/>) — _simonwillison.net_
5. [Talk Python: Hello Python 3.15, now we can use 3.11](<https://simonwillison.net/2026/Dec/4/talk-python/>) — _simonwillison.net_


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

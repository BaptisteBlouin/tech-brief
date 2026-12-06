# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-05
<sub>mis à jour le 6 décembre 2026 à 00:00</sub>

## Modèles d'IA et recherche

- Anthropic a publié sa courbe de perte de pré-entraînement, de Claude 1 jusqu'à trois modèles internes non publiés, rejoignant OpenAI et MAI dans la représentation de cette métrique de rythme <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. Comme Anthropic a utilisé sa propre base de code, sa courbe ne peut pas être placée sur la même échelle que les autres, bien que les auteurs qualifient les deux de « suffisamment proches » <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- Anthropic note que Sonnet 3.5, 3.6 et 3.7 présentaient une perte de pré-entraînement presque identique, mais ont progressé sur son Epoch Capabilities Index (130, 133, 140), car le post-entraînement s'est amélioré alors que le modèle de base est resté le même <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>. L'entreprise soutient également que régir l'entraînement par le nombre de FLOP aurait été inefficace, puisque la plupart des modèles Claude de 2026 se situent sous le seuil de SB 53 <sup>[1](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>)</sup>.
- FantasticML est un benchmark de 48 tâches de recherche en ML vérifiées par des experts, créé parce que les LLM n'ont réalisé des progrès surhumains que là où les résultats peuvent être vérifiés de manière fiable <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>. Selon cette vérification, les agents de pointe dépassent l'état de l'art humain sur presque <sup>[2](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>)</sup>.

## Sécurité et cryptographie

- OpenAI et Anthropic ont annoncé conjointement que, lors de tests de modèles non publiés, leurs chercheurs ont découvert séparément des faiblesses dans certaines cryptographies utilisées sur internet, enracinées dans les mathématiques sous-jacentes <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>), [5](<https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/>)</sup>. Elles affirment que ces découvertes n'affectent pas les normes post-quantiques du NIST et ne constituent pas une menace publique immédiate, et que les deux laboratoires les ont signalées au gouvernement américain <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>)</sup>.
- Les deux laboratoires migrent leurs propres systèmes vers la cryptographie post-quantique, en avançant cette migration de plusieurs années à la première moitié de 2027, les systèmes critiques devant être terminés plus tôt <sup>[3](<https://openai.com/index/joint-statement-recent-advances-cryptography>), [4](<https://www.anthropic.com/news/joint-statement-cryptography>)</sup>.

## Plateformes pour développeurs et DevOps

- GitHub a publié la vérification par e-mail des contacts de facturation pour les organisations et les comptes entreprise, destinée à contrer les risques d'usurpation de marque <sup>[6](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>. Les contacts non vérifiés affichent un badge mais reçoivent quand même les e-mails de facturation, et les administrateurs peuvent renvoyer les e-mails de vérification <sup>[6](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>)</sup>.

## RAG et agents

- La fiche de révision de ByteByteGo oppose le RAG classique, où les documents sont découpés en fragments, intégrés dans un index vectoriel puis récupérés dans le prompt, aux variantes GraphRAG et RAG agentique <sup>[7](<https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic>)</sup>.

## Python et outillage

- Simon Willison explique que Datasette Lite exécute entièrement dans le navigateur l'application Python Datasette, grâce à WebAssembly et Pyodide <sup>[8](<https://simonwillison.net/2026/Dec/4/datasette-lite/>)</sup>.
- L'intervention de Simon Willison dans le podcast Talk Python porte sur Datasette Lite, Datasette Agent et sur la raison pour laquelle Python 3.15 lui permet de commencer à utiliser Python 3.11 <sup>[9](<https://simonwillison.net/2026/Dec/4/talk-python/>)</sup>.

## Sources

1. [\[AINews\] Anthropic joins OpenAI and MAI to shows its Pretraining Curve.](<https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/>) — _latent.space_
2. [Fantastic ML Discoveries and Where to Find Them](<https://bair.berkeley.edu/blog/2026/12/05/fantasticml/>) — _bair.berkeley.edu_
3. [Joint statement from OpenAI and Anthropic on recent advances in cryptography](<https://openai.com/index/joint-statement-recent-advances-cryptography>) — _openai.com_
4. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](<https://www.anthropic.com/news/joint-statement-cryptography>) — _anthropic news_
5. [Quoting Joint statement from OpenAI and Anthropic](<https://simonwillison.net/2026/Dec/5/joint-statement-from-openai-and-anthropic/>) — _simonwillison.net_
6. [Billing contact email verification is now available](<https://blog.github.com/changelog/2026-12-04-billing-contact-emails-need-verification/>) — _github.blog_
7. [EP235: Classic RAG, GraphRAG & Agentic RAG](<https://blog.bytebytego.com/p/ep235-classic-rag-graphrag-and-agentic>) — _blog.bytebytego.com_
8. [Datasette in WebAssembly using Datasette Lite (Datasette Advent Day 4)](<https://simonwillison.net/2026/Dec/4/datasette-lite/>) — _simonwillison.net_
9. [Talk Python: Hello Python 3.15, now we can use 3.11](<https://simonwillison.net/2026/Dec/4/talk-python/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-22` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-22.md) |
| `2026-11-21` | Samedi | [Lire →](news/fr/2026-11-21.md) |

<sub>[Parcourir toute l’archive (172) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

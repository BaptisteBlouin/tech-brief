# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-02
<sub>mis à jour le 2 décembre 2026 à 12:01</sub>

## Modèles d'IA et outillage LLM

- Amazon a publié Ergo, un modèle à poids ouverts de 1,1 T de paramètres, utilisant 55 B de paramètres par token et prenant en charge jusqu'à 1 M de tokens de contexte <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>. Artificial Analysis lui attribue un score de 38 sur son Intelligence Index, le plus élevé parmi les modèles à poids ouverts américains de sa comparaison, juste derrière Kimi K3.1 Pro <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- Ergo égale GPT-6.1 Terra en raisonnement moyen sur l'indice global, mais produit environ 139 K tokens de sortie par tâche contre environ 11 K pour Terra <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- AWS annonce plus de 400 tokens de sortie par seconde sur Trainium3 pour Ergo, au tarif de 1 $ par million de tokens d'entrée et 3 $ par million de tokens de sortie sur Bedrock <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- Une version Turbo en préversion limitée annonce 2 200 tokens de sortie par seconde sur Trainium3SR, une configuration d'inférence désagrégée avec une puce à base de SRAM <sup>[1](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>)</sup>.
- FrontierCS 2 est un benchmark de 48 tâches de R&D ouvertes réparties dans 13 domaines de l'informatique, chacune construite à partir d'un article publié dont la contribution clé a été retirée <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>. Les agents disposent de cinq heures et d'une seule tentative pour battre le code des auteurs sur des charges de travail retenues <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>.
- Sur FrontierCS 2, Claude Opus 5.5 est en tête avec 28 tâches réussies sur 48 (58 %), suivi de Gemini 4 Carbon et Gemini 4 Argon à 26 <sup>[2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>)</sup>.

## Outils pour développeurs et génie logiciel

- Windsurf 3.16.11 permet aux administrateurs de restreindre l'onglet navigateur intégré et l'onglet Preview aux sites approuvés via le paramètre d'équipe « Browser tab » <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.
- Devin Local peut désormais demander l'autorisation d'ajouter un autre dossier à une session, comme un git worktree créé en dehors de l'espace de travail <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.
- Devin Local charge désormais en priorité les compétences, règles et hooks au niveau système depuis le répertoire système de Devin, avec un repli sur l'ancien répertoire Windsurf <sup>[3](<https://docs.devin.ai/desktop/changelog#v3-16-11>)</sup>.

## Outillage de données

- Datasette 1.0a46 ajoute l'import de gros fichiers CSV et TSV via le navigateur : les fichiers sont diffusés en flux, analysés côté client puis envoyés à l'API d'insertion par lots <sup>[4](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>), [5](<https://simonwillison.net/2026/Dec/1/datasette-2/>)</sup>.
- Dans une démonstration, 26 000 lignes de données iNaturalist ont été importées en quelques secondes <sup>[4](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>)</sup>.
- La même version affiche désormais, sur les pages de lignes, les lignes entrantes liées par clé étrangère many-to-one <sup>[5](<https://simonwillison.net/2026/Dec/1/datasette-2/>)</sup>.

## Sources

1. [\[AINews\] Amazon Ergo 1.1T-A55B: new US Open Weights Leader... beating Thinky?](<https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/>) — _latent.space_
2. [Delete the Paper, Beat the Authors: Introducing FrontierCS 2](<http://bair.berkeley.edu/blog/2026/12/02/fcs2/>) — _bair.berkeley.edu_
3. [Windsurf 3.16.11](<https://docs.devin.ai/desktop/changelog#v3-16-11>) — _windsurf changelog_
4. [Large CSV imports in Datasette (Datasette Advent Day 1)](<https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/>) — _simonwillison.net_
5. [datasette 1.0a46](<https://simonwillison.net/2026/Dec/1/datasette-2/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-19` | Jeudi | [Lire →](news/fr/2026-11-19.md) |
| `2026-11-18` | Mercredi | [Lire →](news/fr/2026-11-18.md) |

<sub>[Parcourir toute l’archive (169) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

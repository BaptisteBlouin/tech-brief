# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-18
<sub>mis à jour le 18 décembre 2026 à 12:01</sub>

## Modèles et recherche en IA

- Anthropic a annoncé Claude Conjectures, une campagne de 11 semaines appliquant des agents Claude aux données génomiques et protéiques publiques : environ 2,3 millions de pistes de recherche estimées ont été générées, 60 000 ont été publiées pour examen humain et 270 ont été sélectionnées manuellement pour l'étude <sup>[1](<https://latent.space/p/ainews-claude-conjectures/>)</sup>.

## Outils pour développeurs et agents de codage

- GitHub a corrigé un bogue des métriques d'utilisation de Copilot qui comptabilisait deux fois les modifications des agents de VS Code ; selon des rapports datés du 11 décembre 2026, chaque modification n'est désormais comptée qu'une fois sous agent_edit, de sorte que les totaux de loc_added_sum, loc_deleted_sum et user_initiated_interaction_count vont diminuer <sup>[2](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>)</sup>.
- L'API des métriques d'utilisation de GitHub expose désormais la dernière version connue de l'application Copilot par utilisateur (totals_by_copilot_app.last_known_app_version), utile pour suivre les déploiements et repérer les utilisateurs sur des versions plus anciennes ; aucune rétroactivité n'est appliquée <sup>[3](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>)</sup>.
- GitHub Copilot Fusion sélectionne le modèle, ou la combinaison de modèles, pour chaque tâche selon le niveau d'effort choisi par l'utilisateur ; GitHub annonce un coût inférieur de 58 % à celui d'Opus 5.5 Max avec Claude Code, et une consommation énergétique inférieure de 41 % <sup>[4](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub a également annoncé le Copilot SDK, doté de modèles de décision et d'appels d'outils programmatiques, tous deux en préversion publique, pour construire des « usines logicielles » exécutant des workflows d'agents en continu <sup>[4](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- Simon Willison a publié llm-openai-via-codex 0.1a1, un plugin corrigé qui utilise une session Codex/ChatGPT existante pour accéder aux modèles d'OpenAI facturés sur cet abonnement <sup>[5](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>)</sup>.
- Une observation d'un designer sur les outils de design assistés par IA : ils génèrent d'abord des fonctionnalités larges et complexes, si bien que les designers retirent de plus en plus de fonctionnalités plutôt que de partir d'un MVP <sup>[6](<https://simonwillison.net/2026/Dec/18/hang-xu/>)</sup>.

## Ingénierie des données

- Les prévisions 2027 de Data Engineering Weekly soutiennent que l'architecture des données doit passer de pipelines orchestrés manuellement à des systèmes maintenus en continu, les agents d'IA devenant les principaux consommateurs des données d'entreprise <sup>[7](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>)</sup>.

## L'IA dans l'industrie au sens large

- Un podcast allemand prévoit que l'IA deviendra sensiblement plus coûteuse pour les clients finaux plutôt que moins chère, les fournisseurs devant exploiter leurs services de manière plus économique <sup>[8](<https://ai-first.ai/podcast/ki-prognosen-2027>)</sup>.
- Gilad Edelman soutient que les soumissions littéraires générées par IA sans déclaration compromettent la crédibilité des revues et des éditeurs, et désavantagent les auteurs qui font eux-mêmes le travail <sup>[9](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>)</sup>.

## Sources

1. [\[AINews\] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads](<https://latent.space/p/ainews-claude-conjectures/>) — _latent.space_
2. [Corrected VS Code agent counts in Copilot usage metrics](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>) — _github.blog_
3. [GitHub Copilot app versions now available in the usage metrics API](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>) — _github.blog_
4. [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>) — _github.blog_
5. [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) — _simonwillison.net_
6. [Quoting Hang Xu](<https://simonwillison.net/2026/Dec/18/hang-xu/>) — _simonwillison.net_
7. [DEW 2027 Predictions — The Year the Data Architecture Changes](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>) — _dataengineeringweekly.com_
8. [KI Prognosen 2027](<https://ai-first.ai/podcast/ki-prognosen-2027>) — _ai first podcast_
9. [Quoting Gilad Edelman](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-12-04` | Vendredi | [Lire →](news/fr/2026-12-04.md) |
| `2026-12-03` | Jeudi | [Lire →](news/fr/2026-12-03.md) |
| `2026-12-02` | Mercredi | [Lire →](news/fr/2026-12-02.md) |

<sub>[Parcourir toute l’archive (182) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

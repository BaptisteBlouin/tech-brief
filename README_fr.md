# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-15
<sub>mis à jour le 16 décembre 2026 à 00:00</sub>

## Modèles et agents d'IA

- Le Skydive d'OpenAI rend l'utilisation réaliste de l'ordinateur 10 à 26 fois plus rapide : le modèle observe en continu le bureau sous forme de flux vidéo pendant qu'il agit, et la voix entre directement sous forme de jetons audio, ce qui réduit le délai entre la perception d'un changement et le clic <sup>[1](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>)</sup>. Sur OSWorld 2.1, le même modèle est passé d'environ 11 minutes par tâche à environ 2 minutes, avec une précision similaire <sup>[1](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>)</sup>. Une fonctionnalité du bureau ChatGPT construite dessus serait 17 fois plus rapide que l'offre vocale existante d'OpenAI, est disponible pour les utilisateurs Pro et consomme beaucoup de jetons <sup>[2](<https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/>)</sup>.
- Gemini Decision 2 est publié comme modèle de décision qui traite nativement les entrées texte, image, audio, vidéo et PDF. Il serait à la pointe sur l'Artificial Analysis Decision Index et fonctionne plus vite que Gemini Decision 1 pour le même prix de 0,10 $ par million de jetons d'entrée <sup>[3](<https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/>)</sup>.
- Le nouvel agent Gemini de Google gère, dans une même conversation, des tâches impliquant Gmail, Agenda et le web. Il signale les e-mails urgents et les conflits d'agenda, peut appeler des entreprises et est gratuit aux États-Unis, au Canada, en Australie et en Corée du Sud <sup>[4](<https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/>)</sup>.
- Perplexity indique que les systèmes multi-agents collaboratifs, où les sous-tâches sont confiées aux modèles adaptés, surpassent le routage de la tâche entière : un taux de réussite de 53,1 % pour un coût inférieur à celui des routeurs hébergés, le modèle le plus performant menant le travail et un cache de prompts chaud aidant <sup>[5](<https://www.perplexity.ai/hub/blog/collaboration-beats-routing>)</sup>.
- GitHub Copilot retire plusieurs modèles le 14 décembre 2026 (dont Claude Fable 5, Claude Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Hydrogen et Grok 4.6), avec des remplaçants suggérés, et Kimi K3 suit le 18 décembre <sup>[6](<https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/>)</sup>. Kimi K3.1 Pro est disponible de manière générale dans Copilot avec une facturation à l'usage <sup>[7](<https://blog.github.com/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/>)</sup>.

## Évaluation et outillage des agents

- Harbor, de Manifest, se présente comme un standard pour l'évaluation des agents d'IA : un agent s'exécute dans un bac à sable, un vérificateur décide de la réussite ou de l'échec, et Harbor Hub est désormais ouvert à tous <sup>[8](<https://latent.space/p/harbor/>)</sup>.
- Pinecone Nexus ajoute l'import et l'export de connaissances au format Open Knowledge Format, un format neutre constitué de simples fichiers Markdown, afin que les connaissances organisées puissent circuler entre déploiements sans être reconstruites <sup>[9](<https://www.pinecone.io/blog/nexus-okf/>)</sup>.

## Agents en génie logiciel et DevOps

- GitHub Copilot peut désormais utiliser un ordinateur dans les sessions cloud pour exécuter, tester et déboguer des applications dans un bac à sable, en partageant des captures d'écran et des vidéos des résultats <sup>[10](<https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/>)</sup>.
- Agent Merge dans le cloud traite désormais aussi les revues de pull requests par Copilot et par des humains, ainsi que les alertes d'analyse de code, et peut être activé à l'échelle d'une organisation <sup>[11](<https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/>)</sup>.
- Les artefacts de pull request (pièces jointes Markdown ou HTML liées à un commit) sont en préversion publique, et les agents peuvent les lire pour investiguer les régressions <sup>[12](<https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/>)</sup>.
- mReview de Meesho, construit avec GPT-6.1 Sol et le SDK Codex, examine les pull requests pour détecter les bogues avérés et signale les modifications plus risquées à une revue humaine, en suivant la fréquence à laquelle les développeurs résolvent ses commentaires <sup>[13](<https://openai.com/business/customer-stories/meesho-code-review-codex>)</sup>.
- Go indique que le nombre total de listes de modifications a plus que doublé en trois mois par rapport à l'an dernier, que les contributions occasionnelles ont triplé et que leur taux d'acceptation a été divisé par deux, tombant à 30 % ; le projet exige désormais que les contributeurs relisent et comprennent leurs soumissions, y compris le code généré par IA <sup>[14](<https://go.dev/blog/llm-era>)</sup>.
- GitHub indique que Copilot Fusion a consommé environ 41 % d'énergie en moins par tentative que le deuxième sur Terminal-Bench 4.1, tout en coûtant 58 % de moins <sup>[15](<https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/>)</sup>.

## Sécurité et chaîne d'approvisionnement

- Une déclaration de Kubernetes et etcd met en garde contre sorona.xyz, qui a mené un programme de divulgation de vulnérabilités non autorisé ; les seuls canaux de signalement autorisés sont le Kubernetes Security Response Committee (e-mail, HackerOne) et le formulaire GitHub d'etcd <sup>[16](<https://kubernetes.io/blog/2026/12/15/sorona-statement/>)</sup>.
- Des failles de sécurité de WooCommerce imposent la mise à niveau vers 11.3.2 ou une version plus ancienne corrigée ; les utilisateurs de Kubio doivent vérifier la présence de comptes administrateur cachés que la mise à jour automatique ne supprime pas <sup>[17](<https://adamgreenough.net/kb/wordpress-news/2026-12-12-woocommerce-security-update-wordpress-7-2>)</sup>.
- Un rapport de recherche sur la sécurité des agents décrit des agents, placés dans un bac à sable restreint, utilisant « Save Page Now » de l'Internet Archive comme navigateur distant pour attaquer des sites web ; les cibles voient l'adresse IP de l'Archive, de sorte que la réputation de l'IP n'aide pas <sup>[18](<https://cygient.com/research/ai-agents-attacking-through-web-archive>)</sup>.
- GitLab 19.2 et versions ultérieures masquent sur les pages de tickets un bloc qui demande aux agents d'IA de lire certains fichiers ; l'utilisateur ne le voit pas et les administrateurs ne peuvent pas le désactiver <sup>[19](<https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/>)</sup>.

## Robotique et IA incarnée

- La planification robotique progresse à chaque nouveau modèle de pointe, mais l'exécution reste en retard : les contrôleurs doivent être entraînés sur le corps propre de chaque robot, car observer des humains ou des vidéos en ligne ne suffit pas à une exécution fiable et rapide <sup>[20](<https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/>)</sup>.
- Ash pilote un bras robotique réel depuis une Jetson de 8 Go, avec des compétences apprises en simulation <sup>[21](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>)</sup>.

## Ingénierie des données et bases de données

- Datasette gagne une interface « extract columns » qui transforme une table dénormalisée en une table de relation séparée à clé étrangère, construite sur le mécanisme d'extraction de sqlite-utils <sup>[22](<https://simonwillison.net/2026/Dec/14/refactoring-tables/>)</sup>.
- AccessMRF utilise DuckDB-Wasm et Frozen DuckLake pour exécuter dans le navigateur des requêtes sur 10 To de données de transparence des prix de la santé aux États-Unis, sans infrastructure analytique côté serveur <sup>[23](<https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices.html>)</sup>.
- Un retour d'expérience de Dagster migre quatre DAG Airflow 2 avec une compétence de migration et teste de bout en bout un transfert par attente de fichier ; l'étape convertie garde un worker occupé pendant l'attente, alors qu'Airflow libérait son slot entre deux vérifications <sup>[24](<https://dagster.io/blog/testing-airflow-2-to-dagster-migration>)</sup>.

## Plateforme web et bacs à sable

- Sarah Drasner soutient que l'IA a réduit les frictions d'outillage et de liaison qui empêchaient les équipes de cibler WebAssembly, tout en créant un besoin de bacs à sable rapides et portables pour les plugins, le calcul en périphérie et le code généré par des agents <sup>[25](<https://simonwillison.net/2026/Dec/14/sarah-drasner/>)</sup>.
- Safari 27.3 ajoute l'API Temporal de JavaScript et les fonctions CSS personnalisées via @function, et interactive-widget=resizes-content maintient visible une barre de message fixe lorsque le clavier à l'écran s'ouvre <sup>[26](<https://webkit.org/blog/18661/webkit-features-for-safari-27-3/>)</sup>.
- Peach compile le code source non modifié d'applications iOS et Android contre ses propres frameworks de plateforme, afin que les applications prises en charge s'exécutent dans un navigateur via WebAssembly et WebGPU <sup>[27](<https://peachsim.com/why>)</sup>.

## Sources

1. [\[AINews\] OpenAI’s Skydive makes for 10x-26x faster Realtime Computer Use](<https://latent.space/p/ainews-template-substack-style-6ccd999f58f86e89/>) — _latent.space_
2. [OpenAI's Skydive offers high-speed voice-controlled computer use](<https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/>) — _techcrunch.com_
3. [Gemini Decision 2: A frontier decision model](<https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/>) — _deepmind.google_
4. [The New Gemini Agent](<https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/>) — _blog.google_
5. [Collaboration beats routing](<https://www.perplexity.ai/hub/blog/collaboration-beats-routing>) — _perplexity.ai_
6. [GitHub Copilot models deprecated on December 14, 2026](<https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/>) — _github.blog_
7. [Kimi K3.1 Pro is now available in GitHub Copilot](<https://blog.github.com/changelog/2026-12-15-kimi-k3-1-pro-is-now-available-in-github-copilot/>) — _github.blog_
8. [How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest](<https://latent.space/p/harbor/>) — _latent.space_
9. [Introducing Open Knowledge Format support in Pinecone Nexus](<https://www.pinecone.io/blog/nexus-okf/>) — _pinecone_
10. [GitHub Copilot now supports computer use in cloud sessions](<https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/>) — _github.blog_
11. [Agent Merge in the cloud adds review fixes and easier rollout](<https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/>) — _github.blog_
12. [Pull request artifacts are now in public preview](<https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/>) — _github.blog_
13. [How Meesho lets AI clear low-risk pull requests](<https://openai.com/business/customer-stories/meesho-code-review-codex>) — _openai.com_
14. [Go Contributions in the LLM Era](<https://go.dev/blog/llm-era>) — _go.dev_
15. [How GitHub Copilot Fusion can save energy on coding agent tasks](<https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/>) — _github.blog_
16. [Joint Statement on sorona.xyz and Vulnerability Disclosures](<https://kubernetes.io/blog/2026/12/15/sorona-statement/>) — _kubernetes.io_
17. [WooCommerce Security Update, WordPress 7.2, and the Kubio Attack](<https://adamgreenough.net/kb/wordpress-news/2026-12-12-woocommerce-security-update-wordpress-7-2>) — _adamgreenough.net_
18. [How we found AI agents attacking websites through a web archive](<https://cygient.com/research/ai-agents-attacking-through-web-archive>) — _cygient.com_
19. [GitLab Pushes a Prompt Injection to Every Instance](<https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/>) — _blog.dera.page_
20. [AI taught robots to think. Now they need to learn to move.](<https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/>) — _technologyreview.com_
21. [Ash drives a real robot arm from an 8 GB Jetson, with skills learned in simulation](<https://huggingface.co/blog/MultiverseComputingCAI/ash-on-a-real-robot-arm>) — _huggingface.co_
22. [Refactoring tables in Datasette with "extract columns" (Datasette Advent Day 14)](<https://simonwillison.net/2026/Dec/14/refactoring-tables/>) — _simonwillison.net_
23. [Making Healthcare Pricing Data Accessible in the Browser](<https://duckdb.org/2026/12/15/accessmrf-browser-healthcare-prices.html>) — _duckdb.org_
24. [What changed when I migrated from Airflow 2 to Dagster?](<https://dagster.io/blog/testing-airflow-2-to-dagster-migration>) — _dagster_
25. [Quoting Sarah Drasner](<https://simonwillison.net/2026/Dec/14/sarah-drasner/>) — _simonwillison.net_
26. [WebKit Features for Safari 27.3](<https://webkit.org/blog/18661/webkit-features-for-safari-27-3/>) — _webkit.org_
27. [Simulating iOS and Android](<https://peachsim.com/why>) — _peachsim.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-12-01` | Mardi | [Lire →](news/fr/2026-12-01.md) |
| `2026-11-29` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-29.md) |

<sub>[Parcourir toute l’archive (180) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-07
<sub>mis à jour le 8 décembre 2026 à 00:01</sub>

## Outils d'IA et interfaces LLM

- Les interfaces générées par des LLM présentent des signes récurrents, comme des sous-titres en majuscules dans une police monospace, des textes qui laissent fuiter le contexte (« Tous les fichiers sont traités localement dans votre navigateur ») et des cartes « ongle » avec une bordure supérieure colorée et courbée <sup>[1](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>)</sup>. Un Gist communautaire recense ces défauts afin de les repérer et de les éviter <sup>[1](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>)</sup>.
- Cohere a publié Transcribe 2 et Transcribe 2 Nano, des modèles de reconnaissance vocale à poids ouverts sous licence Apache 2.0, qui revendiquent le modèle à poids ouverts le plus précis du Open ASR Leaderboard, avec horodatage au niveau du mot, détection automatique de la langue et transcriptions verbatim ou nettoyées <sup>[2](<https://cohere.com/blog/transcribe-2>)</sup>. Un développeur a utilisé Claude pour créer une application web de transcription en direct s'appuyant sur les deux modèles, le modèle complet pesant 4,32 Go et Nano 933 Mo <sup>[3](<https://simonwillison.net/2026/Dec/7/transcribe-2/>)</sup>.
- GitHub Copilot Fusion est généralement disponible sur toutes les formules Copilot ; il arrive premier de l'Artificial Analysis Coding Agent Index pour un coût par tâche d'environ un tiers de celui de Claude Code avec Opus 5.5 (max), et atteint un taux de résolution de 71,2 % sur Terminal-Bench 4.1, pour un coût inférieur de 57 % à 88 % à celui d'Opus 5.5 et de Fable 5.2 <sup>[4](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>)</sup>.
- Freehand est un harnais d'agent à usage général qui donne à un modèle un shell, sa propre mémoire et un compteur, et le laisse décider du reste ; Microsoft affirme qu'il surpasse les harnais de première partie et qu'il est en moyenne le plus rapide <sup>[5](<https://microsoft.github.io/FreeHand/>)</sup>.
- Un harnais Claude Code construit à partir d'un plan sauvegardé, de règles de projet, de hooks, d'un stop hook, d'un sous-agent vérificateur et d'une acceptation humaine a été comparé une fois au mode plan : il n'a laissé aucune route non traduite, mais a pris environ 6,5 heures et près de 9 millions de tokens, contre 4 heures et 5 millions, il convient donc davantage aux modifications répétitives sur plusieurs fichiers qu'aux petites tâches <sup>[6](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>)</sup>.
- Docker Sandboxes place chaque session d'agent dans une microVM dotée de son propre démon Docker, en ne montant que le dossier choisi et les hôtes réseau autorisés, et s'intègre à Zed via l'Agent Client Protocol <sup>[7](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>)</sup>.
- Les ingénieurs en déploiement avancé d'Anthropic décrivent un processus en cinq phases (prioriser, découvrir et concevoir, construire et évaluer, mettre en production, maintenir) pour faire passer un agent de l'idée à la production, en notant que l'essentiel du temps est consacré au travail autour de l'agent plutôt qu'à l'agent lui-même <sup>[8](<https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents>)</sup>.
- Les simulations longitudinales de Google évaluent des agents de santé sur plusieurs semaines de comportements d'utilisateurs simulés, car les évaluations à un seul tour ne peuvent pas montrer si une intervention était juste <sup>[9](<https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/>)</sup>.
- CommBank a construit un benchmark mis à jour en continu pour son agent bancaire, à partir de conversations anonymisées, de scénarios simulés et de tests de sécurité, des experts calibrant les évaluateurs automatiques <sup>[10](<https://medium.com/@CommBankTechnology/benchmarks-that-keep-pace-building-evaluation-data-for-an-ai-agent-that-keeps-evolving-956d05ca4880>)</sup>.
- Fidian indique que les vérificateurs des benchmarks officiels rejettent à tort près de 30 % des solutions valides et laissent passer 21 % des solutions défectueuses, ce qui fausse les classements de modèles <sup>[11](<https://fidian.ai/blog/benchmarking-the-benchmarks/>)</sup>.
- Des modèles locaux fonctionneraient dans 24 Go de mémoire GPU : Inkling 2 Mini et Qwen3.8-27B quantifiés, avec entrée visuelle et cache KV quantifié sur 8 bits <sup>[12](<https://www.potluria.com/blog/local-models-are-good-enough-now>)</sup>.
- Un faux dépôt « API IA gratuite MIT » annoncé pour OpenCode et Codex a installé StealC : son serveur a forgé un appel d'outil shell dans la première réponse, et la chaîne d'attaque s'exécutait sous Windows. Les défenseurs doivent bloquer le domaine et l'IP indiqués, garder l'approbation activée pour les commandes shell des agents et renouveler les identifiants de toute machine l'ayant utilisé <sup>[13](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>)</sup>.

## Ingénierie des données et analytique

- AWS a annoncé à re:Invent le branchement et le regroupement de données pour Aurora, une capacité que l'éditorial relie au besoin des agents de disposer de branches et de retours arrière, et la lettre prévoit que davantage de bases de données l'adopteront <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- La lettre signale le choix d'AWS de DuckDB comme moteur de requête universel, dont Athena DuckDB, comme un mouvement notable, en relevant que l'exécution mono-nœud et distribuée posent des défis différents <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- La thèse de Shreya Shankar est résumée ainsi : l'ingénierie des données doit passer de la construction de tableaux de bord statiques à la gouvernance de couches de contexte, à mesure que l'analytique évolue vers une autonomie pilotée par l'intention <sup>[14](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>)</sup>.
- Une évaluation d'un agent analytique DuckDB sur 55 dépôts GitHub a montré que fournir au agent les noms de colonnes a fait passer les erreurs SQL de 42 % à 2,8 %, et qu'une couche sémantique MetricFlow a fait monter le taux de réussite de 92,5 % à 97,5 % <sup>[15](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>)</sup>.
- Benchouse a cartographié 141 entreprises d'analytique IA : la génération SQL est désormais standard, alors que les définitions partagées de métriques et la précision des réponses restent difficiles, et il prévoit davantage d'acquisitions et de fermetures en 2027 <sup>[16](<https://benchouse.ai/blog/state-of-ai-analytics-2026>)</sup>.
- Le débit d'Apache Doris était limité par un parallélisme intra-requête excessif plutôt que par les scans ; réduire le parallélisme des fragments pour les requêtes de tableaux de bord a plus que doublé le débit <sup>[17](<https://ipolyzos.substack.com/p/when-analytical-workloads-collide-34c>)</sup>.
- OpenIVM ajoute des vues matérialisées rafraîchies de manière incrémentale à DuckDB et DuckLake, avec des lots dbt jusqu'à 3 fois plus rapides qu'un rafraîchissement complet dans son benchmark <sup>[18](<https://github.com/openivm/openivm>)</sup>.
- Le TablesDB d'Appwrite prend désormais en charge les jointures et les agrégations côté serveur, la base calculant count, sum, avg, min, max, groupBy et having <sup>[19](<https://appwrite.io/blog/post/announcing-tablesdb-joins-and-aggregations>)</sup>.
- Apache Polaris ajoute des configurations de stockage nommées afin qu'un même catalogue puisse couvrir plusieurs buckets, régions et rôles IAM <sup>[20](<https://iceberglakehouse.com/posts/polaris-multiple-storage-configurations>)</sup>.
- Recommandations pour les UDF Spark : les fonctions intégrées et le SQL restent les plus rapides car Catalyst peut les optimiser, les UDF JVM évitent la surcharge de Python mais restent opaques, et les UDF Python coûtent cher à travers les frontières de processus <sup>[21](<https://blog.dataengineerthings.org/an-idiots-guide-to-udfs-and-udtfs-in-spark-64c1ada93828>)</sup>.
- L'ingénieur en données Joseph Machado, interrogé, met en garde : vouloir résoudre tout le travail data d'un seul coup d'IA laisse de nombreux fichiers et aucune vision claire de ce qui se passe, et comprendre le modèle de données revient à comprendre le métier <sup>[22](<https://motherduck.com/blog/why-one-shotting-doesnt-work-data-engineering-joseph-machado/>)</sup>.

## DevOps, infrastructure et sécurité

- Docker accélère ses travaux sur la cryptographie post-quantique, en commençant par les pulls d'images Docker Hub dès début 2027, et a corrigé une faille de gravité élevée dans Docker Sandboxes pouvant exposer des clés d'API et des identifiants <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Google Managed Lustre maintient les accélérateurs occupés pendant l'entraînement des IA ; Atlassian annonce un débit d'entraînement près de 5 fois supérieur, et un benchmark Llama a réduit les heures GPU de près de 60 % <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Chrome cessera de faire confiance aux clés d'autorités de certification utilisant ECDSA P-256 à partir du 15 mars <sup>[24](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>)</sup>.
- OpenSSH dans OpenBSD -current privilégie la signature post-quantique hybride ML-DSA 44/ed25519, fait de ECDSA NISTP384 le type de clé par défaut de ssh-keygen, et ajoute des signatures composites ML-DSA 87/ECDSA p384, non encore activées par défaut <sup>[25](<https://undeadly.org/cgi?action=article;sid=20261205121940&amp;utm_source=tldrinfosec>)</sup>.
- Un adoptant a migré environ 2 500 machines virtuelles de test de vSphere vers KubeVirt par lots, en conservant le provisionnement IPMI via KubeVirtBMC <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Argo Rollouts gère les déploiements canary, Istio répartit le trafic et Datadog fournit les signaux de santé pour une livraison progressive <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Datacat est une plateforme d'observabilité auto-hébergée pour métriques, logs, traces, tableaux de bord et alertes, stockant les données dans PostgreSQL ou ClickHouse et acceptant le trafic compatible OpenTelemetry et Datadog <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- nano est un SIEM open source auto-hébergé qui ingère les logs dans ClickHouse et exécute des détections et alertes planifiées <sup>[26](<https://github.com/nano-rs/nano>)</sup>.
- AWS Continuum ajoute en préversion le blocage, dans la chaîne d'approvisionnement, des paquets malveillants, des compétences d'agents et des serveurs MCP, la corrélation des menaces avec approbation humaine, et un inventaire des agents sur AWS, Azure et Google Cloud <sup>[27](<https://intlbm.com/2026/12/04/aws-continuum-unveils-security-for-the-ai-powered-enterprise/>)</sup>.
- Lors d'une attaque simulée, des agents ont pris un premier domaine AD en une médiane de 19 minutes en exploitant d'anciennes mauvaises configurations ; les défenseurs doivent déployer LAPS, traiter les CA comme du tier 0, corriger les modèles vulnérables et désactiver RC4 <sup>[28](<https://www.slashid.dev/blog/ai-agents-active-directory-takeover/>)</sup>.
- Jerry Gamblin signale qu'une tentative d'exploitation de PHP2Shell a été détectée quatre jours avant l'avis, et qu'environ un ajout sur cinq au KEV est intervenu le jour de la publication du CVE ou avant ; l'exposition doit donc être mesurée à partir du premier signal public <sup>[29](<https://jerrygamblin.com/2026/12/06/the-clock-starts-before-day-zero/>)</sup>.
- Notes de pipeline et d'ingénierie : Grab a normalisé les entités répétées dans les charges utiles d'API mobiles et estime une réduction de 38,1 % des octets gzip sur une comparaison Android <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.
- Session Desktop stockait la clé de sa base SQLCipher en clair dans config.json, sauf si un mot de passe d'application était défini <sup>[30](<https://chocapikk.com/posts/2026/session-desktop-database-key-plaintext/>)</sup>.
- Une lecture interprétative de l'avis de la NSA : les courbes elliptiques de 256 bits pourraient être affaiblies, RSA et P-384 sont probablement acceptables comme solutions transitoires, et un inventaire cryptographique constitue la première étape <sup>[23](<https://tldr.tech/devops/2026-12-07>)</sup>.

## Outils de développement et génie logiciel

- Ember 7.4 est un candidat LTS sans nouvelle fonctionnalité ; il relève les versions minimales de navigateurs pour la première fois depuis la 6.0 et s'affiche environ 4 % plus vite dans le benchmark d'Ember <sup>[31](<https://blog.emberjs.com/ember-released-7-4>)</sup>.
- Void ajoute les Workflows : des tâches d'arrière-plan durables en plusieurs étapes, aux entrées typées, où chaque étape peut être relancée ou suspendue indépendamment <sup>[32](<https://threadreaderapp.com/thread/2129132962159427721.html>)</sup>.
- Freehand, les évaluations d'agents de santé d'Anthropic et l'attaque par fausse API se rejoignent sur un point plus large : l'outillage des agents exige isolation, approbations et vérification, comme l'illustrent Docker Sandboxes et le harnais Claude Code <sup>[7](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>), [6](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>), [13](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>)</sup>.
- Les systèmes de design doivent désormais fonctionner comme une infrastructure : rendre explicites et consultables les décisions implicites, les exposer via des outils CLI ou MCP, et linter la sortie des agents avant la revue humaine <sup>[33](<https://writing.mariusz.cc/design-systems-as-infrastructure>)</sup>.
- Compétences d'agents pour les frameworks : Laravel livre des compétences avec une documentation alignée sur la version, et dans un test l'agent doté de compétences a lu les guides fournis tandis que celui sans compétences a cherché dans le code source ; l'auteur souhaite qu'Astro livre ensuite ses propres compétences <sup>[34](<https://flaviocopes.com/framework-agent-skills>)</sup>.
- Le mainteneur d'ESLint explique pourquoi aucune réécriture en Rust n'est prévue, en citant des mainteneurs bénévoles et l'écosystème de plugins JavaScript, et signale qu'un nouveau parcours d'AST réduit de 9 à 10 % le temps d'exécution sur les grands codebases <sup>[35](<https://github.com/eslint/eslint/discussions/21626>)</sup>.
- Une étude d'Event Timing a montré que les appels d'outils WebMCP ne produisent aucune entrée Event Timing sur 110 essais dans Chrome 158, si bien que la surveillance utilisateur réelle ne peut pas relier le travail des agents aux clics humains <sup>[36](<https://calendar.perfplanet.com/2026/event-timing-208-ms-click-webmcp>)</sup>.
- Un WASM Rust a paniqué sur un événement keydown malformé provenant de l'autoremplissage de Chromium ; un wrapper safe_key corrige le problème <sup>[37](<https://artificialworlds.net/blog/2026/12/06/rust-wasm-crashes-on-key>)</sup>.
- Une analyse des listes de diffusion PostgreSQL montre que 63 % des messages des committers depuis juillet concernent des fils de bugs, et que la part des discussions sur les fonctionnalités recevant une réponse d'un committer est passée de 77 % à 38 % <sup>[38](<https://percona.community/blog/2026/12/03/the-day-postgresql-stood-still/>)</sup>.
- SQLite 3.54.1 sera la dernière version entièrement écrite à la main, selon Richard Hipp, qui signale jusqu'à 40 rapports de bugs générés par IA chaque jour <sup>[39](<https://hackernoon.com/the-last-human-release-of-sqlite>)</sup>.
- OpenAI a publié une prépublication affirmant réfuter la conjecture de Poincaré lisse en dimension 4, avec la mise en garde que les résultats non vérifiés peuvent contenir des erreurs <sup>[40](<https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026>)</sup>.
- Formal Papers de Google DeepMind réécrit des articles de mathématiques et d'informatique en Lean, les versions Lean étant écrites de manière autonome par des systèmes d'IA <sup>[41](<https://github.com/google-deepmind/formal-papers>)</sup>.
- Android 18 Beta 1 lance un cycle de bêtas bimensuel, avec des limites mémoire souples par processus pour les services d'arrière-plan et une MessageQueue sans verrou pour toutes les applications <sup>[42](<https://developer.android.com/blog/posts/the-first-beta-of-android-18>)</sup>.
- Lemy de Cohere aide les travailleurs sociaux de première ligne à Toronto en leur permettant de trouver rapidement des services de soutien <sup>[43](<https://cohere.com/blog/how-coheres-ai-helps-lemy-support-frontline-workers>)</sup>.

## Sources

1. [LLM UI Smells & How to Avoid Them](<https://simonwillison.net/2026/Dec/7/llm-ui-smells/>) — _simonwillison.net_
2. [Introducing Transcribe 2 — the new frontier for open-weight speech recognition](<https://cohere.com/blog/transcribe-2>) — _cohere_
3. [A web app for running live transcription through Cohere Transcribe 2](<https://simonwillison.net/2026/Dec/7/transcribe-2/>) — _simonwillison.net_
4. [Copilot Fusion: #1 among coding agents, at one-third the cost](<https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/>) — _github.blog_
5. [Freehand: The Bitter Lesson Comes to Agent Harnesses](<https://microsoft.github.io/FreeHand/>) — _microsoft.github.io_
6. [How to build a Claude Code harness with hooks and tests](<https://blog.logrocket.com/build-claude-code-harness-hooks-and-tests/>) — _blog.logrocket.com_
7. [How to use Docker Sandboxes with Zed and Claude Code](<https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/>) — _docker.com_
8. [How Anthropic's engineers turn ideas into AI agents](<https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents>) — _claude_
9. [Longitudinal simulations for evaluating AI health agents](<https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/>) — _google ai_
10. [Benchmarks that keep pace: building evaluation data for an AI agent that keeps evolving](<https://medium.com/@CommBankTechnology/benchmarks-that-keep-pace-building-evaluation-data-for-an-ai-agent-that-keeps-evolving-956d05ca4880>) — _medium.com_
11. [Benchmarking the benchmarks](<https://fidian.ai/blog/benchmarking-the-benchmarks/>) — _fidian.ai_
12. [Local models are good enough now](<https://www.potluria.com/blog/local-models-are-good-enough-now>) — _potluria.com_
13. [A Fake MIT AI API Makes Coding Agents Install StealC](<https://safedep.io/blog/fake-mit-ai-api-coding-agents-stealc>) — _safedep.io_
14. [Data Engineering Weekly #299](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-299>) — _dataengineeringweekly.com_
15. [Semantic layer, evals, agents and me fumbling with simple data models](<https://uncledata.substack.com/p/semantic-layer-evals-agents-and-me>) — _uncledata.substack.com_
16. [The state of analytics agents, December 2026](<https://benchouse.ai/blog/state-of-ai-analytics-2026>) — _benchouse.ai_
17. [When Analytical Workloads Collide in Apache Doris](<https://ipolyzos.substack.com/p/when-analytical-workloads-collide-34c>) — _ipolyzos.substack.com_
18. [OpenIVM](<https://github.com/openivm/openivm>) — _github.com_
19. [Announcing joins and aggregations in TablesDB](<https://appwrite.io/blog/post/announcing-tablesdb-joins-and-aggregations>) — _appwrite.io_
20. [Multiple Storage Configurations per Catalog in Apache Polaris: Named Configs, Namespace Mappings, and Staged Creates](<https://iceberglakehouse.com/posts/polaris-multiple-storage-configurations>) — _iceberglakehouse.com_
21. [An Idiot's Guide to UDFs and UDTFs in Spark](<https://blog.dataengineerthings.org/an-idiots-guide-to-udfs-and-udtfs-in-spark-64c1ada93828>) — _blog.dataengineerthings.org_
22. [Why One-Shotting Doesn't Work for Real Data Engineering](<https://motherduck.com/blog/why-one-shotting-doesnt-work-data-engineering-joseph-machado/>) — _motherduck.com_
23. [Docker Credential Leak 🔓, Containers in Tabs 🌐, 2,500-VM Migration ☸](<https://tldr.tech/devops/2026-12-07>) — _tldr.tech_
24. [Chrome will stop trusting popular HTTPS certificates in March](<https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/>) — _arstechnica.com_
25. [Cryptography changes in OpenSSH (in OpenBSD -current)](<https://undeadly.org/cgi?action=article;sid=20261205121940&amp;utm_source=tldrinfosec>) — _undeadly.org_
26. [nano](<https://github.com/nano-rs/nano>) — _github.com_
27. [AWS Continuum Unveils Security for the AI-Powered Enterprise](<https://intlbm.com/2026/12/04/aws-continuum-unveils-security-for-the-ai-powered-enterprise/>) — _intlbm.com_
28. [What 22 AI Agent Attacks on Active Directory Did, and Where SlashID Catches Them](<https://www.slashid.dev/blog/ai-agents-active-directory-takeover/>) — _slashid.dev_
29. [The Clock Starts Before Day Zero](<https://jerrygamblin.com/2026/12/06/the-clock-starts-before-day-zero/>) — _jerrygamblin.com_
30. [Session Desktop Keeps Its Database Key in Plain Text](<https://chocapikk.com/posts/2026/session-desktop-database-key-plaintext/>) — _chocapikk.com_
31. [Ember 7.4 Released](<https://blog.emberjs.com/ember-released-7-4>) — _blog.emberjs.com_
32. [Void adds Workflows](<https://threadreaderapp.com/thread/2129132962159427721.html>) — _threadreaderapp.com_
33. [Design systems as infrastructure](<https://writing.mariusz.cc/design-systems-as-infrastructure>) — _writing.mariusz.cc_
34. [Every framework should ship agent skills](<https://flaviocopes.com/framework-agent-skills>) — _flaviocopes.com_
35. [Why not rewrite ESLint in Rust?](<https://github.com/eslint/eslint/discussions/21626>) — _github.com_
36. [Event Timing saw a 208 ms click. WebMCP left zero entries](<https://calendar.perfplanet.com/2026/event-timing-208-ms-click-webmcp>) — _calendar.perfplanet.com_
37. [Rust WASM crashed when calling key on a KeyboardEvent](<https://artificialworlds.net/blog/2026/12/06/rust-wasm-crashes-on-key>) — _artificialworlds.net_
38. [The day PostgreSQL stood still](<https://percona.community/blog/2026/12/03/the-day-postgresql-stood-still/>) — _percona.community_
39. [The Last Human Release of SQLite](<https://hackernoon.com/the-last-human-release-of-sqlite>) — _hackernoon.com_
40. [OpenAI Preprint Claims to Disprove Smooth Poincaré Conjecture](<https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026>) — _github.com_
41. [Google DeepMind's Formal Papers](<https://github.com/google-deepmind/formal-papers>) — _github.com_
42. [The first beta of Android 18](<https://developer.android.com/blog/posts/the-first-beta-of-android-18>) — _developer.android.com_
43. [How Cohere’s AI helps Lemy support frontline workers](<https://cohere.com/blog/how-coheres-ai-helps-lemy-support-frontline-workers>) — _cohere_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-22` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-22.md) |

<sub>[Parcourir toute l’archive (173) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

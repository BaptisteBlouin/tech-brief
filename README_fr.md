# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-21
<sub>mis à jour le 22 décembre 2026 à 00:01</sub>

## DevOps et outillage pour développeurs

- GitHub propose désormais un webhook code_scanning_analysis qui se déclenche avec un événement completed lorsqu'un envoi SARIF a fini d'être traité, qu'il réussisse ou échoue. Les intégrations n'ont donc plus besoin d'interroger l'API <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. En cas de succès, la charge utile renvoie vers les analyses produites ; en cas d'échec, elle contient des messages d'erreur assainis et, pour les envois depuis GitHub Actions, les détails de l'exécution du workflow permettant de relier l'envoi à son exécution <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>. La fonctionnalité est en préversion publique sur GitHub.com <sup>[1](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>)</sup>.
- Docker Sandboxes exécute la même microVM en local et dans le cloud, de sorte qu'une session d'agent peut rester dans son environnement isolé : le travail en boucle courte avec revue des différences convient à un ordinateur portable, tandis que les tâches déléguées de longue durée (jusqu'à 24 heures, sur de nombreuses machines simultanément) conviennent au cloud, et `sbx move` transfère un sandbox entre les deux <sup>[2](<https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/>)</sup>.
- Un guide Docker sur l'isolation de Claude Code recommande une microVM disposant de son propre noyau, afin que Claude Code puisse fonctionner sans surveillance avec `--dangerously-skip-permissions` tout en restant isolé de l'hôte <sup>[3](<https://www.docker.com/blog/how-to-sandbox-claude-code/>)</sup>.
- Kubernetes v1.38 fait passer les préférences utilisateur de kubectl (kuberc) au statut stable, permettant à chaque utilisateur d'activer des alias, des options prédéfinies et des comportements plus sûrs sans casser les scripts partagés <sup>[4](<https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/>)</sup>.
- AWS CloudFormation prend en charge les alias de piles : une pile peut être renommée sans supprimer ses ressources, les deux noms fonctionnant pendant la migration, sans surcoût <sup>[5](<https://aws.amazon.com/blogs/devops/aws-cloudformation-now-supports-stack-aliases-to-rename-stacks-without-recreating-them/>)</sup>.
- Git 2.98 est une version fonctionnelle régulière qui saute volontairement des numéros de version pour signaler l'approche de Git 3.0, avec des changements incompatibles prévus pour 3.0 : SHA-256 comme format d'objet par défaut, reftable comme stockage de références par défaut et Rust requis pour compiler depuis les sources <sup>[6](<https://blog.github.com/open-source/git/highlights-from-git-2-98/>)</sup>.
- Un bogue macOS datant de 2009 avec la compression HFS : `install -C` copie les indicateurs de fichier même lorsque le contenu est identique, ce qui retire le drapeau de compression des fichiers compressés de façon transparente et fait apparaître `/etc/ssl/cert.pem` comme vide pour git en CI <sup>[7](<https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug>)</sup>.
- GitLab.com prend en charge les clés SSH post-quantiques : avec OpenSSH 10.6 ou ultérieur, l'échange de clés, l'authentification de l'hôte et les clés utilisateur peuvent résister aux attaques quantiques, et GitLab 19.7 ajoute les clés hybrides ssh-mldsa44-ed25519 <sup>[8](<https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/>)</sup>.

## Modèles d'IA, agents et outillage

- Le programme Voyager d'OpenAI donne accès en avant-première à des entreprises et chercheurs sélectionnés à des capacités avancées, à commencer par GPT-Ada, qui construit des mondes 3D modifiables à partir d'invites <sup>[9](<https://openai.com/index/voyager>), [10](<https://openai.com/index/next-generation-game-development>)</sup>.
- GPT-Ada est en préversion privée pour GitHub Copilot, auprès d'un groupe restreint de clients ; il est sélectionnable dans VS Code, Visual Studio, Copilot CLI, l'agent cloud et JetBrains, et l'accès est géré par la politique de modèles <sup>[11](<https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/>)</sup>.
- Claude Opus 5.6 et Sonnet 5.6 sont disponibles en général dans GitHub Copilot, facturés au tarif public du fournisseur. Opus 5.6 exige par défaut la conservation des données pour faire fonctionner les classificateurs de sécurité d'Anthropic ; la conservation nulle des données est disponible pour les clients entreprise éligibles <sup>[12](<https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/>), [13](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>)</sup>.
- Anthropic a lancé Claude 3D Builds en bêta pour les forfaits Pro, Max et Ultra : Claude génère à partir d'une description un modèle 3D exportable, en s'appuyant sur les progrès de raisonnement visuel d'Opus 5.6 et Sonnet 5.6 <sup>[14](<https://claude.com/resources/articles/claude-3d-builds>)</sup>.
- Anthropic a publié une version 2 de la constitution de Claude, globalement proche de la v1, avec des modifications clarifiant le texte et précisant comment Claude doit travailler avec d'autres agents d'IA ; elle est publiée sous licence CC0 1.0 <sup>[15](<https://www.anthropic.com/news/updating-claudes-constitution>)</sup>.
- Anthropic bloquera la recherche sur le pré-entraînement des LLM par Claude à partir de son prochain modèle Opus, afin d'empêcher que les modèles ne progressent nettement au-delà de Claude Opus 5.5 ; le travail de code et de ML sur des modèles non LLM n'est pas visé, et les blocages seront visibles pour les utilisateurs <sup>[16](<https://www.anthropic.com/news/expanding-safeguards-ai-research>)</sup>.
- Google a publié Gemini Helium, un modèle rapide et peu coûteux pour les charges de travail à haut volume, le code et les tâches en plusieurs étapes ; il obtient 55 à l'Artificial Analysis Intelligence Index à son réglage de réflexion le plus élevé, à égalité avec Opus 5.5 <sup>[17](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>)</sup>.
- Muse Glimmer 1.5 de Meta est un modèle ouvert de 30 milliards de paramètres pour le code et les tâches d'agents, qui fonctionne sur un seul GPU grand public, avec le moteur open source muse-inference pour Mac et PC <sup>[18](<https://research.meta.ai/blog/muse-glimmer-1-5>)</sup>.
- Nemotron-Labs Cascade-3 de Nvidia est un modèle ouvert de 30 milliards de paramètres destiné aux agents de code, entraîné sur près d'un million d'environnements et de tâches de code <sup>[19](<https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/>)</sup>.
- L'équipe données de Figma a construit Data OS, un dépôt Git de contexte métier, de compétences et de workflows que ses agents consultent dans l'ordre (personnel, équipe, organisation) ; le contexte partagé est approuvé par un membre de l'équipe. Sa compétence de création de graphiques repose sur une approche acteur-critique entraînée sur plus de 500 exemples <sup>[20](<https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/>)</sup>.
- Rattle, d'Anthropic, est un langage de type Rust à types dépendants pour la vérification de bout en bout de programmes généraux, conçu pour de grandes bases de code où les agents écrivent l'essentiel du code <sup>[21](<https://github.com/anthropics/rattle>)</sup>.
- Rust Anything est un harnais open source et un serveur MCP qui enregistrent le comportement d'une application existante et bloquent le déploiement tant que le portage en Rust réalisé par un agent de code ne correspond pas à chaque cas enregistré <sup>[22](<https://www.infoq.com/news/2026/12/automated-rust-transcoding/>)</sup>.
- TasteLab, de PostHog, est une interface web locale et un serveur MCP où un agent envoie des esquisses HTML ou des variantes de textes que vous notez et modifiez avant l'écriture du code de production ; il fonctionne avec Claude Code, Codex et Cursor <sup>[23](<https://github.com/PostHog/tastelab>)</sup>.
- SSHush est un agent SSH open source pour macOS, sensible aux politiques, qui affiche la chaîne de processus, le serveur cible et le dépôt avant d'approuver une demande de signature via Touch ID pour une session limitée <sup>[24](<https://sshu.sh/>)</sup>.
- Databricks a présenté Unity Ontology, une couche de contexte open source combinant connaissances métier apprises et définitions vérifiées, sous les permissions d'Unity Catalog, accessible à tout agent compatible MCP <sup>[25](<https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai>)</sup>.
- Agent Proxy d'Anthropic permet aux sessions Claude Code auto-hébergées d'atteindre les services internes sans détenir d'identifiants ; ceux-ci ne sont ajoutés qu'aux requêtes approuvées <sup>[26](<https://claude.com/changelog/proxy-for-self-hosted-claude-code>)</sup>.
- Jaeger v2.22 prévisualise un dépannage assisté par IA expérimental, avec un assistant intégré au produit, des outils MCP natifs et des vues de traces adaptées aux GenAI <sup>[27](<https://www.infoq.com/news/2026/12/jaeger-ai-troubleshooting-otel/>)</sup>.
- Sprout, le robot domestique d'Amazon, se vend 50 000 dollars et dépend encore d'un téléopérateur à proximité pour ses pinces <sup>[28](<https://www.bloomberg.com/news/articles/2026-12-18/amazon-s-robot-built-to-do-household-chores-is-clumsy-but-charming?amp%3Butm_source=tldrnewsletter>)</sup>.

## Évaluation, données et infrastructure

- Approche de Honeycomb pour les évaluations de LLM en production : attribuer des scores de qualité à des traces de production échantillonnées, calibrer un seuil de réussite sur des exécutions relues et alerter lorsque les échecs consomment le budget d'erreur trop vite <sup>[29](<https://www.honeycomb.io/blog/turn-llm-evals-in-production-into-slos>)</sup>.
- incident.io a constaté que 94 % des 214 essais échoués d'agents de données s'étaient exécutés sans erreur et avaient renvoyé des lignes ; des évaluations hors ligne avec des SQL de référence et des juges LLM ont fait passer le taux de réussite d'environ 50 % à 89 % <sup>[30](<https://incident.io/blog/evals-for-agentic-data-systems>)</sup>.
- Une expérience de suppression de base vectorielle : un assistant de documents a remplacé la recherche vectorielle par une navigation guidée par un modèle dans le plan des documents. La latence P99 est passée de 11,2 à 6,7 secondes sur les documents structurés, la latence médiane a augmenté et la qualité des réponses est restée stable <sup>[31](<https://www.techtarget.com/news/what-removing-a-vector-database-taught-me-about-ai/886073/>)</sup>.
- L'implémentation Rust de Hudi conserve la charge utile semi-structurée d'origine et écrit certains champs sélectionnés dans des colonnes Parquet typées, afin que les lecteurs puissent ignorer des groupes de lignes ; les gains dépendent de l'ordre des lignes et de la question de savoir si les statistiques couvrent les valeurs interrogées <sup>[32](<https://hudi.apache.org/blog/2026/12/17/variant-in-hudi-rs>)</sup>.
- Apache DataFusion Comet a exécuté un benchmark ETL Iceberg vers Iceberg 3,7 fois plus rapidement avec 74 % de CPU en moins que Spark seul, principalement grâce à l'arithmétique décimale et à l'agrégation, mais une expression non prise en charge a effacé la majeure partie du gain <sup>[33](<https://datafusion.apache.org/blog/2026/12/14/comet-spark-comparison/>)</sup>.
- Databricks a mis à niveau des milliers de bases de données vers MySQL 8.4, en utilisant des agents de code pour réduire le travail de compatibilité et en validant une procédure de retour arrière d'urgence <sup>[34](<https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks>)</sup>.
- Une comparaison de Dagster a chronométré un projet Airflow 2 de neuf DAG : la mise à niveau vers Airflow 3.4 a pris 14 minutes en médiane, tandis qu'une migration vers des assets Dagster pilotée par un agent a pris 20 minutes et produit une sortie identique à l'originale dans tous les cas <sup>[35](<https://dagster.io/blog/what-breaks-in-an-airflow-3-upgrade>)</sup>.
- Neki de PlanetScale prend en charge les shards externes : une base Postgres existante peut rejoindre un cluster et être basculée progressivement sans interruption, avec une réplication inverse disponible <sup>[36](<https://planetscale.com/blog/announcing-external-shards-in-neki>)</sup>.
- Les disjoncteurs tenant compte des niveaux de Discord classent le trafic par groupe de fonctionnalités et par priorité, en délestant d'abord les niveaux inférieurs ; le système traite plus de 400 milliards d'appels RPC protégés par jour et bloque automatiquement environ 4 millions de requêtes par jour <sup>[37](<https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong>)</sup>.
- Cloudflare a introduit la limitation de débit globale : ses règles de limitation de débit du WAF étaient locales à chaque centre de données, ce qui ne fonctionne pas pour des caractéristiques telles que les clés d'API ou les identifiants de session, qui ne restent pas liés à un seul centre de données <sup>[38](<https://blog.cloudflare.com/global-rate-limiting/>)</sup>.
- Un guide de Walmart s'appuie sur les métadonnées de BigQuery pour auditer le stockage, repérer les tables inutilisées et estimer les économies ; il compare l'activité de lecture et d'écriture pour distinguer les tables abandonnées des tables statiques <sup>[39](<https://medium.com/walmartglobaltech/a-practical-playbook-for-bigquery-cost-forensics-part-1-whats-in-your-project-3fad89bd05e4>)</sup>.
- Les stacks Spacelift peuvent conserver leur état dans un bucket appartenant au client, les plans et applications étant toujours exécutés par Spacelift ; ce choix est figé à la création de la stack <sup>[40](<https://spacelift.io/blog/running-spacelift-with-your-own-backend>)</sup>.

## Sécurité

- Un article de chasse aux menaces dans Defender sur la campagne ClickFix du 8 décembre montre un attaquant utilisant un binaire d'agent avec une invite rédigée par lui pour copier les bases de cookies de Chrome et Edge. L'auteur propose six requêtes KQL de chasse et conseille de corréler les résultats avant de conclure à une exfiltration <sup>[41](<https://detect.fyi/when-the-payload-is-a-prompt-whose-orders-is-your-ai-agent-following-53b3040fe7ca>)</sup>.
- ReversingLabs a analysé 24 657 DLL issues de requêtes d'exploitation NemesIIS : 76 % allaient au-delà du sondage pour exécuter des commandes, voler des secrets ou déposer des webshells. Les journaux IIS par défaut ne consignent pas les données volées ; les défenseurs doivent donc chasser avec les règles YARA fournies et activer la journalisation améliorée d'IIS <sup>[42](<https://www.reversinglabs.com/blog/threat-researchers-notebook-what-24000-compiled-exploitation-dlls-reveal-about-nemesiis-attacks>)</sup>.
- Les mainteneurs de LiteLLM ont publié cinq avis de sécurité concernant le proxy, dont une prise de contrôle administrateur et le vol de clés d'API de fournisseurs d'IA <sup>[43](<https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html>)</sup>.
- Un bilan de Compiler Explorer : un attaquant automatisé, vraisemblablement assisté par IA, a utilisé un exploit noyau pour obtenir les droits root, lire les secrets stockés et exploiter un nœud GPU loué ; il est revenu via un exploit noyau plus ancien non corrigé et des failles de configuration Conan. Les vérifications d'intégrité n'ont révélé aucune modification du site ni du compilateur <sup>[44](<https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593>)</sup>.
- Betterleaks est un outil de validation de secrets dont la logique de filtrage, de validation et de révocation est écrite en Expr, avec des préfiltres exécutés avant la correspondance des expressions régulières <sup>[45](<https://github.com/betterleaks/betterleaks>)</sup>.
- GPT-6.2 Cyber d'OpenAI vise à trouver des exploits et à corriger des bogues ; il est accessible à certains clients sélectionnés de Daybreak Red, notamment via Amazon Bedrock <sup>[46](<https://openai.com/index/introducing-gpt-6-2-cyber>)</sup>.

## Pratique d'ingénierie et langages

- TypeScript 7.1 ajoute les Content Mappers, un système de plugins natif du compilateur qui vérifie directement les types de fichiers non JS comme SQL, TOML ou Vue ; les modifications se propagent aux fichiers qui les importent, sans fichiers .d.ts générés <sup>[47](<https://colinhacks.com/essays/typescript-content-mappers>)</sup>.
- Acadia modernise SQL avec l'inférence de types, des fonctions et modules réutilisables tout en conservant le modèle relationnel ; il détecte les erreurs de types avant l'exécution et signale les changements de schéma incompatibles <sup>[48](<https://www.youtube.com/watch?v=O9XRIgwDbMw>)</sup>.
- Une expérience avec Claude Code a construit un Git simplifié dans 13 langages (20 exécutions chacun) : Ruby, Python et JavaScript ont été les plus rapides, les moins coûteux et les plus stables, tandis que les langages à typage statique étaient environ 1,4 à 2,6 fois plus lents et plus coûteux ; la tâche était petite et partait de zéro <sup>[49](<https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a>)</sup>.
- Fin a converti une application Ember d'environ 2 millions de lignes vers React en intégrant les pages React comme îlots en shadow DOM avec un petit pont d'événements, faisant de React le choix par défaut pour les nouveaux travaux ; les agents ont accéléré la migration <sup>[50](<https://fin.ai/blog/building-the-react-future-inside-the-ember-app>)</sup>.
- Netflix teste des identifiants sémantiques qui encodent la similarité des contenus, afin que les LLM puissent recommander de nouveaux titres sans historique de visionnage : la précision pour les nouveaux titres progresse de 77,3 % hors ligne, et les coûts d'entraînement baissent de 73 % avec les optimisations combinées <sup>[51](<https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4>)</sup>.
- Airbnb a remplacé les agrégats quotidiens de caractéristiques par un modèle de séquences portant sur les recherches et les réservations, classant les filtres de recherche selon l'engagement prévu et la probabilité de réservation ; cela a amélioré les réservations dans deux marchés où un classement fondé sur l'engagement seul n'avait pas fonctionné <sup>[52](<https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking/>)</sup>.
- Une note sur Postgres : exécuter un init léger comme PID 1 dans les conteneurs empêche les contrôles de santé ou scripts orphelins d'être adoptés par le postmaster, ce qui déclencherait une récupération après crash lorsqu'ils échouent <sup>[53](<https://stormatics.tech/blogs/postgresql-pid-1-container-signals-part-2>)</sup>.
- Associer un binaire PostgreSQL dépouillé à des symboles de débogage séparés permet à eBPF de tracer l'activité des verrous sur le binaire de production, sans remplacer celui-ci par une version non optimisée <sup>[54](<https://jnidzwetzki.github.io/2026/12/12/tracing-postgresql-production-builds-ebpf-dwarf.html>)</sup>.

## Sources

1. [Code scanning webhook for completed SARIF uploads](<https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/>) — _github.blog_
2. [Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run](<https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/>) — _docker.com_
3. [How to Sandbox Claude Code: Run It Unattended, Safely](<https://www.docker.com/blog/how-to-sandbox-claude-code/>) — _docker.com_
4. [Kubernetes v1.38: kubectl user preferences (kuberc) are now stable](<https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/>) — _kubernetes.io_
5. [AWS CloudFormation now supports stack aliases to rename stacks without recreating them](<https://aws.amazon.com/blogs/devops/aws-cloudformation-now-supports-stack-aliases-to-rename-stacks-without-recreating-them/>) — _aws.amazon.com_
6. [Highlights from Git 2.98](<https://blog.github.com/open-source/git/highlights-from-git-2-98/>) — _github.blog_
7. [A 17-year-old macOS bug](<https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug>) — _blog.yossarian.net_
8. [GitLab.com now supports post-quantum SSH keys](<https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/>) — _about.gitlab.com_
9. [Introducing OpenAI Voyager](<https://openai.com/index/voyager>) — _openai.com_
10. [The next generation of game development](<https://openai.com/index/next-generation-game-development>) — _openai.com_
11. [GPT-Ada is now in private preview for GitHub Copilot](<https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/>) — _github.blog_
12. [Claude Opus 5.6 and Claude Sonnet 5.6 in GitHub Copilot](<https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/>) — _github.blog_
13. [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>) — _anthropic news_
14. [Turn ideas into physical objects with Claude 3D Builds](<https://claude.com/resources/articles/claude-3d-builds>) — _claude_
15. [Updating Claude’s constitution](<https://www.anthropic.com/news/updating-claudes-constitution>) — _anthropic news_
16. [Expanding our safeguards on AI research](<https://www.anthropic.com/news/expanding-safeguards-ai-research>) — _anthropic.com_
17. [Gemini Helium](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>) — _blog.google_
18. [Meta's Muse Glimmer 1.5](<https://research.meta.ai/blog/muse-glimmer-1-5>) — _research.meta.ai_
19. [Nemotron-Labs Cascade-3](<https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/>) — _research.nvidia.com_
20. [How We Built a Data Ecosystem for AI Agents](<https://www.figma.com/blog/how-we-built-a-data-ecosystem-for-ai-agents/>) — _figma.com_
21. [Rattle](<https://github.com/anthropics/rattle>) — _github.com_
22. [Rust Anything Automates Incremental Rust Migrations Using Behavioral Recording and Replay](<https://www.infoq.com/news/2026/12/automated-rust-transcoding/>) — _infoq.com_
23. [TasteLab](<https://github.com/PostHog/tastelab>) — _github.com_
24. [SSHush (Website)](<https://sshu.sh/>) — _sshu.sh_
25. [Introducing Unity Ontology: the open, governed context layer for enterprise AI](<https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai>) — _databricks.com_
26. [Self-Hosted Agent Proxy for Claude Code](<https://claude.com/changelog/proxy-for-self-hosted-claude-code>) — _claude.com_
27. [Jaeger Previews AI-Assisted Troubleshooting for OpenTelemetry Traces](<https://www.infoq.com/news/2026/12/jaeger-ai-troubleshooting-otel/>) — _infoq.com_
28. [Amazon's Robot Built For Household Chores Is Clumsy But Charming](<https://www.bloomberg.com/news/articles/2026-12-18/amazon-s-robot-built-to-do-household-chores-is-clumsy-but-charming?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
29. [LLM Evals in Production for AI Agents: Scores to SLOs](<https://www.honeycomb.io/blog/turn-llm-evals-in-production-into-slos>) — _honeycomb.io_
30. [Trust verdicts, not vibes: Evals for agentic data systems](<https://incident.io/blog/evals-for-agentic-data-systems>) — _incident.io_
31. [What removing a vector database taught me about AI](<https://www.techtarget.com/news/what-removing-a-vector-database-taught-me-about-ai/886073/>) — _techtarget.com_
32. [Variant in hudi-rs: Semi-Structured Data Without a JVM](<https://hudi.apache.org/blog/2026/12/17/variant-in-hudi-rs>) — _hudi.apache.org_
33. [Where Apache Spark loses time, and how Apache DataFusion Comet gets it back](<https://datafusion.apache.org/blog/2026/12/14/comet-spark-comparison/>) — _datafusion.apache.org_
34. [How we upgraded thousands of databases to MySQL 8.4 at Databricks](<https://www.databricks.com/blog/how-we-upgraded-thousands-databases-mysql-84-databricks>) — _databricks.com_
35. [Upgrade to Airflow 3 or Migrate to Dagster? We Timed Both](<https://dagster.io/blog/what-breaks-in-an-airflow-3-upgrade>) — _dagster_
36. [Announcing external shards in Neki](<https://planetscale.com/blog/announcing-external-shards-in-neki>) — _planetscale.com_
37. [Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong](<https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong>) — _discord.com_
38. [Introducing global rate limiting](<https://blog.cloudflare.com/global-rate-limiting/>) — _blog.cloudflare.com_
39. [A Practical Playbook for BigQuery Cost Forensics — Part 1: What's in Your Project?](<https://medium.com/walmartglobaltech/a-practical-playbook-for-bigquery-cost-forensics-part-1-whats-in-your-project-3fad89bd05e4>) — _medium.com_
40. [Own Your State, Stay Resilient: Running Spacelift With Your Own Backend](<https://spacelift.io/blog/running-spacelift-with-your-own-backend>) — _spacelift.io_
41. [When the Payload Is a Prompt Whose Orders Is Your AI Agent Following?](<https://detect.fyi/when-the-payload-is-a-prompt-whose-orders-is-your-ai-agent-following-53b3040fe7ca>) — _detect.fyi_
42. [Threat Researcher's Notebook: What 24,000 Compiled Exploitation DLLs Reveal About NemesIIS Attacks](<https://www.reversinglabs.com/blog/threat-researchers-notebook-what-24000-compiled-exploitation-dlls-reveal-about-nemesiis-attacks>) — _reversinglabs.com_
43. [Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key Theft](<https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html>) — _thehackernews.com_
44. [Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19](<https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593>) — _patreon.com_
45. [Betterleaks](<https://github.com/betterleaks/betterleaks>) — _github.com_
46. [Introducing GPT‐6.2 Cyber and cyber-critical models in Daybreak](<https://openai.com/index/introducing-gpt-6-2-cyber>) — _openai.com_
47. [TypeScript's new Content Mapper API is a big deal](<https://colinhacks.com/essays/typescript-content-mappers>) — _colinhacks.com_
48. [Evan Czaplicki: Dragging SQL into the '90s (28 minute video)](<https://www.youtube.com/watch?v=O9XRIgwDbMw>) — _youtube.com_
49. [Which Programming Language Is Best for Claude Code?](<https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a>) — _dev.to_
50. [Building the React future we want, inside the Ember app we have](<https://fin.ai/blog/building-the-react-future-inside-the-ember-app>) — _fin.ai_
51. [Generative Recommendation at Netflix with Semantic IDs](<https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4>) — _netflixtechblog.com_
52. [Beyond the MLP: Sequence modeling for search filter ranking at Airbnb](<https://airbnb.tech/ai-ml/beyond-the-mlp-sequence-modeling-for-search-filter-ranking/>) — _airbnb.tech_
53. [PostgreSQL as PID 1: Why a Process It Never Started Can Reset Every Connection](<https://stormatics.tech/blogs/postgresql-pid-1-container-signals-part-2>) — _stormatics.tech_
54. [Tracing PostgreSQL Production Builds with eBPF and DWARF](<https://jnidzwetzki.github.io/2026/12/12/tracing-postgresql-production-builds-ebpf-dwarf.html>) — _jnidzwetzki.github.io_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-21` | Lundi | [Lire →](news/fr/2026-12-21.md) |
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

<sub>[Parcourir toute l’archive (186) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

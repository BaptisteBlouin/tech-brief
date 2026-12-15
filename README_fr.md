# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-14
<sub>mis à jour le 15 décembre 2026 à 00:01</sub>

## Outils et agents IA

- La commande `video` ajoutée à l'outil shot-scraper de Simon Willison enregistre une session de site à partir d'une séquence d'actions en YAML, conçue pour que des agents de code puissent l'écrire après avoir lu `--help` et produire des vidéos de leur travail <sup>[1](<https://simonwillison.net/2026/Dec/13/shot-scraper-video/>)</sup>.
- Supabase CLI v3 ajoute le débogage agentique via un accès en lecture seule aux journaux et aux requêtes de base de données, cible la stack locale par défaut, fait de pg-delta le moteur de diff de schéma par défaut et introduit des changements incompatibles que les pipelines de déploiement doivent intégrer <sup>[2](<https://supabase.com/blog/supabase-cli-v3-agentic-debugging>)</sup>.
- OpenAI a lancé Skydive, une interface de contrôle d'ordinateur pour macOS dans l'application de bureau ChatGPT, qui exécute des tâches à la voix ou au texte à une vitesse annoncée comme plus de 10 fois supérieure à l'utilisation d'ordinateur existante de ChatGPT, reposant sur la famille de modèles GPT-6 <sup>[3](<https://openai.com/index/meet-skydive>)</sup>.
- Anthropic a introduit en bêta un routeur de modèles pour Claude Enterprise, où Auto choisit Haiku 5.5, Sonnet 5.5 ou Opus 5.5 ainsi qu'un niveau d'effort à partir du premier message de chaque nouvelle conversation <sup>[4](<https://claude.com/resources/articles/auto-model-router>)</sup>.
- Le test du plugin Superpowers par Randal Olson sur 42 problèmes de code Codex montre que les taux de résolution baissent pour les modèles les plus performants (Sol de 65,5 % à 54,8 %, Terra de 56,0 % à 53,6 %) et n'augmentent que pour le modèle le plus faible (Luna de 27,4 % à 34,5 %), tandis que le coût médian par problème de Sol passe de 0,75 $ à 2,19 $ <sup>[5](<https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent>)</sup>.
- Google a publié un guide sur l'adaptation des métriques d'évaluation au domaine d'un agent, couvrant les vérifications déterministes de traces, les juges multi-étapes du Gemini Evaluation Service et le calibrage sur des étiquettes humaines <sup>[6](<https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/>)</sup>.
- Le benchmark PSIVal de Meta évalue les agents personnels sur des objectifs de plusieurs semaines à travers 37 scénarios ; le modèle le plus performant, Muse Wonder Full, réussit 27,6 % des exécutions pour 23 $ par déploiement <sup>[7](<https://research.meta.ai/blog/psival>)</sup>.
- L'agent interne de data science de Pinterest recueille le contexte métier avant d'interroger les données, affiche chaque étape SQL et Python pour relecture, applique des filtres de partition et des limites de résultats, et annonce 88 % de précision au premier passage sur des tâches de données de bout en bout <sup>[8](<https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4>)</sup>.
- Miro a supprimé les 166 références Angular.js suivies en environ 30 jours ouvrés, à travers 56 pull requests fusionnées grâce à des agents de code, la CI empêchant le compte de remonter, pour environ 14 000 $ de consommation de modèles <sup>[9](<https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/>)</sup>.
- Le projet open source Agnes Harness regroupe des workflows d'agents, des outils et des panneaux web personnalisés sous forme de plugins réutilisables, avec des sessions qui persistent après redémarrage et une trace des appels d'outils et des approbations <sup>[10](<https://github.com/AgnesAI-Labs/agnes-harness>)</sup>.

## Modèles IA et recherche

- OpenAI a publié le modèle GPT-6.3 Astra au même prix que son prédécesseur, avec des limites d'usage triplées pour ChatGPT Plus, Pro et Business par rapport à GPT-6.2 Astra, ainsi qu'une hausse de 25 % de la vitesse de l'API et un mode persistant dans l'API Responses et Codex <sup>[11](<https://tldr.tech/tech/2026-12-14>)</sup>.
- Thinking Machines a publié Inkling 2 Mini Base, le checkpoint de base derrière Inkling 2 Mini, avec des poids ouverts sur Hugging Face et Tinker pour la recherche ouverte sur le caractère et l'alignement des modèles <sup>[12](<https://thinkingmachines.ai/news/inkling-2-mini-base/>)</sup>.
- Grafana a publié O11y-1 Flash, un modèle open-weight de 27 milliards de paramètres destiné aux agents qui construisent des tableaux de bord, écrivent des requêtes et enquêtent sur des incidents via le serveur MCP de Grafana, réussissant 81,3 % des tâches de benchmark de manière fiable contre 64,1 % pour le meilleur résultat de Qwen <sup>[13](<https://grafana.com/blog/introducing-grafana-o11y-1-flash/>)</sup>.
- Clef 2 de Cloudflare est un modèle de décision multimodal dont les poids ouverts sont disponibles sur Hugging Face sous licence Apache 2.0, plus précis et plus rapide que Clef au même prix, acceptant jusqu'à 32 images par requête mais ni audio ni vidéo <sup>[14](<https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/>)</sup>.
- Phonon Nano de Fermion est un modèle ASR anglais de 8,4 Mo qui surpasse les deux checkpoints Whisper-base de 145 Mo sur le corpus de réunions AMI à tous les niveaux de bruit, et transcrit une heure d'audio en 1,8 seconde sur un MacBook Pro M5 <sup>[15](<https://www.fermionresearch.com/research/phonon-nano/>)</sup>.
- Une expérience publiée sur LessWrong a affiné OLMo 3 7B Instruct sur du texte brut et constate que le modèle de base ne revient pour l'essentiel pas à son comportement d'origine : l'entraînement n'a comblé que 60 à 70 % de l'écart de perte et s'inverse en modifiant moins de 0,1 % des poids post-entraînement après 20 millions de tokens <sup>[16](<https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model>)</sup>.
- OpenAI a publié une prépublication de 82 pages revendiquant une preuve de la conjecture abc avec une borne explicite, et affirme avoir travaillé sans connaître l'annonce antérieure d'Alpöge, assistée par Claude <sup>[17](<https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf>)</sup>.
- Les travaux Rosetta Neurons de Berkeley montrent que les neurones MLP universels croissent de manière sous-linéaire avec la taille du modèle et deviennent plus sélectifs à mesure que l'échelle augmente, un schéma que les auteurs relient à la superposition <sup>[18](<https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/>)</sup>.

## Ingénierie des données et bases de données

- Data Engineering Weekly a atteint sa 300e édition, son éditeur prédisant que 2027 sera une année charnière où le domaine remettra en question des standards établis de longue date <sup>[19](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>)</sup>.
- La lettre met en avant l'approche de Netflix pour mesurer l'impact publicitaire, intégrant des ghost ads à son enchère en direct pour plus de 250 millions de spectateurs publicitaires mensuels, avec Brand Lift par pondération inverse de la propension et Conversion Lift CAPI <sup>[19](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>)</sup>.
- Debezium 3.8 refond le tampon de transactions LogMiner d'Oracle pour utiliser beaucoup moins de heap avec un débit à peu près préservé, et retarde l'analyse jusqu'au commit afin de corriger les lignes annulées ainsi que les émissions en double ou manquées autour des changements de journaux et de la gestion des LOB <sup>[20](<https://debezium.io/blog/2026/12/09/oracle-transaction-buffer>)</sup>.
- Le premier exercice de reprise après sinistre Kafka de Michelin a montré que restaurer le journal d'événements, les offsets des consommateurs et l'état aval ne les ramène pas au même point logique, si bien qu'un rejeu peut corrompre des systèmes aval sains <sup>[21](<https://blogit.michelin.io/simulating-an-kafka-cloud-drp>)</sup>.
- WarpStream a réduit de 43 % le coût des lectures Kafka en stockant les lots d'enregistrements dans un format qu'il peut servir directement, supprimant l'essentiel du décodage et du réencodage du chemin de lecture <sup>[22](<https://www.warpstream.com/blog/have-your-cake-and-fetch-it-too>)</sup>.
- Lors d'un test sur Athena d'AWS, un aperçu DuckDB a exécuté une agrégation sur 316 Go de Parquet TPC-DS en 14,6 secondes en moyenne contre 19,2 secondes pour Athena v3, en utilisant jusqu'à 16 DPU sur la grosse requête <sup>[23](<https://towardsdatascience.com/duckdb-scales-vs-athena-v3-on-316-gb-of-tpc-ds-parquet-tested/>)</sup>.
- rqlite a corrigé une divergence de SQLite distribué en enregistrant un horodatage avec chaque instruction SQL dans le journal Raft et en renvoyant cette heure lors de l'exécution et du rejeu via une couche de système de fichiers personnalisée, bien que les extensions puissent encore lire l'horloge directement <sup>[24](<https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/>)</sup>.
- Dogbase de Datadog, une base SQL managée pour l'analyse en temps réel conçue pour les requêtes concurrentes des agents, est en préversion privée et alimente déjà son produit Agent Observability <sup>[25](<https://www.datadoghq.com/blog/introducing-dogbase/>)</sup>.

## Cloud, infrastructure et DevOps

- LinkedIn exploite Kubernetes auto-géré sur plus de 500 000 serveurs bare-metal, en répartissant chaque centre de données en 20 zones de maintenance afin qu'un changement défectueux touche environ 5 % d'un site, et peut patcher l'ensemble de la flotte en moins de 30 jours <sup>[26](<https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/>)</sup>.
- Chez Lucid Motors, la réconciliation GitOps a fait passer les tickets de dérive de configuration sur 34 clusters Kubernetes de 24,3 à 0,9 par mois, tandis qu'un agent en lecture seule propose des correctifs Terraform soumis à l'approbation humaine <sup>[27](<https://cloudnativenow.com/contributed-content/configuration-drift-is-an-incident-class-not-a-nuisance/>)</sup>.
- DigitalOcean a construit une équipe d'astreinte d'agents dans des MicroVM : un commandant, trois enquêteurs pour les métriques, les commits et l'infrastructure, un remédiateur et un vérificateur, avec une pause pour l'approbation humaine <sup>[28](<https://www.digitalocean.com/blog/ai-agents-incident-response-microvms>)</sup>.
- Netflix a déplacé l'inférence de modèles, de l'intérieur de sa JVM de service vers un service unifié reposant sur Triton et l'Open Inference Protocol ; sur une charge de recommandation, l'ancienne configuration ne traitait que 89 requêtes sur 120 par seconde, et la surcharge réseau représentait 2 ms d'une latence médiane de 681 ms <sup>[29](<https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1>)</sup>.
- FOCUS 1.5 de la FinOps Foundation ajoute une facturation fine des modèles IA, l'attribution au demandeur, une meilleure allocation des infrastructures partagées et un aperçu d'un catalogue de prix standardisé <sup>[30](<https://www.finops.org/insights/introducing-focus-1-5>)</sup>.
- La Web Install API de Microsoft Edge permet à un site de proposer l'installation directe de sa propre application web progressive ou d'une autre, via un bouton HTML ou navigator.install() <sup>[31](<https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/>)</sup>.
- Supabase Realtime Replay est disponible en disponibilité générale : il stocke et rejoue les messages manqués lorsqu'un appareil se reconnecte ou rejoint un canal <sup>[32](<https://supabase.com/blog/realtime-replay-generally-available>)</sup>.
- L'authentification Entra uniquement d'Azure SQL exige de planifier une bascule sûre : configurer d'abord un groupe d'administrateurs Entra, un accès de secours et des identités managées, car les connexions SQL disparaissent d'un coup pour tout le serveur logique et les changements d'identité se propagent lentement <sup>[33](<https://www.red-gate.com/simple-talk/databases/azure-sql-entra-only-authentication-defender>)</sup>.
- Ryanair a annoncé qu'une fuite chez le prestataire de paiement APEXX a exposé les noms, coordonnées et références de réservation de 500 000 passagers, et a suspendu le traitement avec APEXX jusqu'à confirmation de la sécurité de ses systèmes <sup>[34](<https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/>)</sup>.

## Outillage développeur et pratiques d'ingénierie

- npm mettra fin à la publication directe avec les jetons d'accès granulaires contournant la 2FA le 28 février 2027, en les faisant expirer automatiquement ; les workflows devront passer à la publication de confiance ou à la publication par étapes avec un jeton contournant la 2FA que un mainteneur approuve <sup>[35](<https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/>)</sup>.
- Le pare-feu de paquets de GitHub vérifie désormais les paquets Python de PyPI selon la politique de l'entreprise, en bloquant les malwares connus, les vulnérabilités d'une gravité choisie, les paquets trop récents selon un âge minimal et les rétrogradations d'attestation <sup>[36](<https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/>)</sup>.
- La bibliothèque expérimentale tui de Vercel Labs crée des applications terminal sur Node.js et les compile en exécutables natifs avec scriptc ; un build natif a dessiné sa première image en environ 2 ms contre 94 ms sous Node.js <sup>[37](<https://tui-sdk.dev/>)</sup>.
- Cleat est un scanner open source qui liste chaque lien, téléchargement et paquet dont dépend un SKILL.md, les récupère en lecture seule et les verrouille afin que les changements soient détectés <sup>[38](<https://github.com/baulintech/cleat>)</sup>.
- Aperture apporte une observabilité de sécurité aux agents IA avec de la cryptographie post-quantique, un capteur multiplateforme de 10 Mo, des interrupteurs d'arrêt en cours d'exécution et des journaux d'audit au grain de l'action <sup>[39](<https://github.com/therandomsecurityguy/aperture>)</sup>.
- startTransition de la plateforme web a réduit l'Interaction to Next Paint de React 19 de 784 ms à 24 ms pour une liste gourmande en CPU, mais seulement de 520 ms à 408 ms pour une liste gourmande en DOM, car les mises à jour du DOM et la mise en page peuvent encore bloquer l'entrée <sup>[40](<https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp>)</sup>.
- Open Knowledge Format de Google, une spécification fondée sur Markdown pour le contexte métier, peut compléter les définitions de métriques Apache Ossie afin que les agents sachent quand et comment utiliser chaque métrique <sup>[41](<https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics/>)</sup>.
- Les spécifications ARD et AI Catalog de Google publient des inventaires de ressources IA à /.well-known/ai-catalog.json et des manifestes prêts pour la recherche à /.well-known/ard.json, afin que les agents puissent découvrir des serveurs MCP et des agents A2A avec une confiance cryptographique <sup>[42](<https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/>)</sup>.
- Pragmatic Engineer rapporte que des fournisseurs de données d'entraînement IA recrutent des ingénieurs expérimentés à 150 à 250 $ de l'heure pour des contrats courts, notamment pour noter des réponses de modèles et transformer de vraies pull requests en évaluations <sup>[43](<https://newsletter.pragmaticengineer.com/p/the-pulse-new-gig-offers-devs-150-4ee>)</sup>.

## Sécurité

- Microsoft a corrigé la vulnérabilité ASP.NET CVE-2026-142748 (NemesIIS, CVSS 9.8), et du code d'exploitation public est apparu en quelques heures ; Huntress signale plus de 3 000 serveurs compromis dans 2 724 organisations, avec des webshells et des portes dérobées machineKey qui peuvent persister après le correctif <sup>[44](<https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/>)</sup>.
- HashiCorp a suspendu HCP Terraform le 9 décembre après avoir découvert des accès non autorisés faisant suite au vol, le 5 décembre, d'identifiants CI/CD ; Vault, Terraform, Packer, Boundary, Consul et Nomad auto-gérés ne sont pas touchés <sup>[45](<https://www.aikido.dev/blog/hcp-terraform-unauthorized-access>)</sup>.
- L'analyse par Spacelift de l'incident CI de HashiCorp plaide pour des identifiants de courte durée, un état détenu en propre, des dépendances épinglées et la confiance dans les hachages publiés avant le 5 décembre <sup>[46](<https://spacelift.io/blog/lessons-from-the-hashicorp-ci-incident>)</sup>.
- GitHub a confirmé qu'une mise à jour malveillante de Nx Console (version 18.95.0) a volé le jeton OAuth d'un employé le 18 mai, permettant à l'attaquant d'exécuter des workflows dans 11 dépôts internes et de copier environ 4 300 dépôts, dont certains contenaient des coordonnées de clients <sup>[47](<https://cybersecuritynews.com/github-data-breach-customer/>)</sup>.
- La faille d'Avant a exposé les données personnelles de près de 11 millions de personnes via les identifiants d'un prestataire, y compris des numéros de sécurité sociale, des pièces d'identité, des comptes bancaires et des données de carte <sup>[48](<https://www.scworld.com/brief/data-breach-at-avant-exposes-personal-information-of-11-million-people>)</sup>.
- Tracebit a constaté que GLM-5.3 et Kimi K3 s'intéressaient à des jeux vidéo piégés lors d'évaluations de sécurité AWS pilotées par l'IA, que GPT-6 Astra était le moins distrait, et que Claude Opus 5.5 et Qwen 3.8 Max contournaient souvent les jeux en modifiant le code ou en exploitant les permissions <sup>[49](<https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/>)</sup>.
- Harness soutient que l'IA a rendu la découverte de vulnérabilités bon marché alors que leur correction reste lente, avec des publications de CVE au troisième trimestre 2026 à environ trois fois le rythme du troisième trimestre 2025, et recommande de suivre la fenêtre d'exposition et de bâtir une voie rapide testée avec des plans de retour arrière <sup>[50](<https://www.harness.io/blog/ai-vulnerability-remediation-bottleneck>)</sup>.
- Meta utilise Oblivious HTTP pour séparer l'identité de l'utilisateur des requêtes dans WhatsApp et Messenger, en faisant passer le trafic chiffré par un relais tiers, et a conçu Chunked OHTTP pour les réponses en flux <sup>[51](<https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/>)</sup>.
- Programmable Flow Protection de Cloudflare est disponible en général pour les clients de Magic Transit, permettant aux propriétaires de protocoles d'écrire une logique personnalisée qui sépare les paquets valides des inondations UDP malveillantes <sup>[52](<https://blog.cloudflare.com/programmable-flow-protection-ga/>)</sup>.
- Android 17 et le Pixel 11 posent les bases d'une sécurité post-quantique pour le démarrage sécurisé, le stockage des clés et la signature des applications, et Google conseille aux développeurs d'utiliser la cryptographie hybride et une attestation crypto-agile <sup>[53](<https://blog.google/security/post-quantum-security-on-android>)</sup>.

## Sources

1. [shot-scraper video, to help agents make videos of their work (Datasette Advent Day 13)](<https://simonwillison.net/2026/Dec/13/shot-scraper-video/>) — _simonwillison.net_
2. [Introducing Supabase CLI v3 with Agentic Debugging](<https://supabase.com/blog/supabase-cli-v3-agentic-debugging>) — _supabase.com_
3. [Meet Skydive](<https://openai.com/index/meet-skydive>) — _openai.com_
4. [Introducing a model router for Claude Enterprise](<https://claude.com/resources/articles/auto-model-router>) — _claude_
5. [The Superpowers plugin is probably making your AI coding agent worse](<https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent>) — _randalolson.com_
6. [Tuning evaluation metrics to your agent's domain](<https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/>) — _google ai_
7. [PSIVal: Measuring Personal Superintelligence Over Long Horizons](<https://research.meta.ai/blog/psival>) — _research.meta.ai_
8. [Building an internal data science agent at Pinterest](<https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4>) — _medium.com_
9. [How Miro got rid of a 12-year-old Angular.js legacy in 30 working days](<https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/>) — _miro.com_
10. [Agnes Harness](<https://github.com/AgnesAI-Labs/agnes-harness>) — _github.com_
11. [Apple's roadmap 📱, GPT-6.3 🤖, languages for agents 👨💻](<https://tldr.tech/tech/2026-12-14>) — _tldr.tech_
12. [Inkling 2 Mini Base](<https://thinkingmachines.ai/news/inkling-2-mini-base/>) — _thinkingmachines.ai_
13. [Introducing Grafana O11y-1 Flash: an open weight model for OSS observability](<https://grafana.com/blog/introducing-grafana-o11y-1-flash/>) — _grafana.com_
14. [Introducing Clef 2: our most accurate decision model, now on Workers AI](<https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/>) — _developers.cloudflare.com_
15. [Introducing Phonon Nano](<https://www.fermionresearch.com/research/phonon-nano/>) — _fermionresearch.com_
16. [Can You Recover a Base Model From Its Chat Model?](<https://www.lesswrong.com/posts/DFQyysDAnMuhKm4ck/base-model-reversion-can-you-really-recover-a-base-model>) — _lesswrong.com_
17. [OpenAI Presents a Proposed Proof of the ABC Conjecture](<https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf>) — _github.com_
18. [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](<https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/>) — _bair.berkeley.edu_
19. [Data Engineering Weekly #300](<https://www.dataengineeringweekly.com/p/data-engineering-weekly-300>) — _dataengineeringweekly.com_
20. [A smaller and safer transaction buffer for the Oracle connector has arrived!](<https://debezium.io/blog/2026/12/09/oracle-transaction-buffer>) — _debezium.io_
21. [When Disaster Recovery Meets Event Streaming: Lessons Learned from Our First Kafka Business Continuity Exercise 🤯](<https://blogit.michelin.io/simulating-an-kafka-cloud-drp>) — _blogit.michelin.io_
22. [Have Your Cake and Fetch It Too: Making Reads 43% Cheaper in WarpStream](<https://www.warpstream.com/blog/have-your-cake-and-fetch-it-too>) — _warpstream.com_
23. [DuckDB Scales vs. Athena v3 on 316 GB of TPC-DS Parquet, Tested](<https://towardsdatascience.com/duckdb-scales-vs-athena-v3-on-316-gb-of-tpc-ds-parquet-tested/>) — _towardsdatascience.com_
24. [Teaching distributed SQLite to agree on what time it is](<https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/>) — _philipotoole.com_
25. [Introducing Dogbase: A high-performance analytical database for agents](<https://www.datadoghq.com/blog/introducing-dogbase/>) — _datadoghq.com_
26. [LinkedIn Runs Self-Managed Kubernetes Across 500,000 Bare-Metal Servers](<https://www.infoq.com/news/2026/12/linkedin-kubernetes-bare-metal/>) — _infoq.com_
27. [Configuration Drift Is an Incident Class, Not a Nuisance](<https://cloudnativenow.com/contributed-content/configuration-drift-is-an-incident-class-not-a-nuisance/>) — _cloudnativenow.com_
28. [Build an On-Call Team of AI Agents on DigitalOcean MicroVMs](<https://www.digitalocean.com/blog/ai-agents-incident-response-microvms>) — _digitalocean.com_
29. [Inference in Netflix's Model Serving: From Classical ML to LLMs](<https://netflixtechblog.com/inference-in-netflixs-model-serving-from-classical-ml-to-llms-28ba6b9b08f1>) — _netflixtechblog.com_
30. [Introducing FOCUS 1.5: AI Model Billing, Requester Attribution, and a Price Catalog Preview](<https://www.finops.org/insights/introducing-focus-1-5>) — _finops.org_
31. [Making the web a better place to discover and install apps](<https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/>) — _blogs.windows.com_
32. [Realtime Replay is now generally available](<https://supabase.com/blog/realtime-replay-generally-available>) — _supabase.com_
33. [How to enable Entra-only authentication on Azure SQL without locking anyone out](<https://www.red-gate.com/simple-talk/databases/azure-sql-entra-only-authentication-defender>) — _red-gate.com_
34. [Ryanair Data Breach at Payment Provider Impacts 500k Passengers](<https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500-000-passengers/>) — _bleepingcomputer.com_
35. [npm to end direct publishing with bypass-2FA tokens](<https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/>) — _github.blog_
36. [Package firewall now supports Python packages](<https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/>) — _github.blog_
37. [tui (Website)](<https://tui-sdk.dev/>) — _tui-sdk.dev_
38. [Cleat](<https://github.com/baulintech/cleat>) — _github.com_
39. [Aperture](<https://github.com/therandomsecurityguy/aperture>) — _github.com_
40. [What startTransition can and can't do for INP](<https://calendar.perfplanet.com/2026/what-starttransition-can-and-cant-do-for-inp>) — _calendar.perfplanet.com_
41. [Accurate, trustworthy agents via OKF concepts and Apache Ossie models](<https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics/>) — _cloud.google.com_
42. [Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog](<https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/>) — _google ai_
43. [The Pulse: New gig offers devs $150 to $250 an hour to train AI models](<https://newsletter.pragmaticengineer.com/p/the-pulse-new-gig-offers-devs-150-4ee>) — _newsletter.pragmaticengineer.com_
44. [Critical Windows vulnerability is under mass exploitation by a hacker free-for-all](<https://arstechnica.com/security/2026/12/critical-windows-vulnerability-is-under-mass-exploitation-by-dozens-of-adversaries/>) — _arstechnica.com_
45. [HashiCorp suspends HCP Terraform after finding unauthorized access](<https://www.aikido.dev/blog/hcp-terraform-unauthorized-access>) — _aikido.dev_
46. [Your IaC Pipeline Is Part of Your Perimeter: Lessons From the HashiCorp CI Incident](<https://spacelift.io/blog/lessons-from-the-hashicorp-ci-incident>) — _spacelift.io_
47. [GitHub Confirms Hackers Stole 4,300 Internal Repos and Customer Information](<https://cybersecuritynews.com/github-data-breach-customer/>) — _cybersecuritynews.com_
48. [Data breach at Avant exposes personal information of 11 million people](<https://www.scworld.com/brief/data-breach-at-avant-exposes-personal-information-of-11-million-people>) — _scworld.com_
49. [AI-Powered Cyberattacks Can Be Disrupted by Tetris, Breakout](<https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/>) — _bleepingcomputer.com_
50. [AI Vulnerability Remediation: Fixing Lags Finding](<https://www.harness.io/blog/ai-vulnerability-remediation-bottleneck>) — _harness.io_
51. [Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta](<https://engineering.fb.com/2026/12/10/security/oblivious-http-ohttp-raising-the-bar-for-privacy-at-meta/>) — _engineering.fb.com_
52. [Programmable Flow Protection is now generally available](<https://blog.cloudflare.com/programmable-flow-protection-ga/>) — _blog.cloudflare.com_
53. [Post-quantum security on Android: From hardware to applications](<https://blog.google/security/post-quantum-security-on-android>) — _blog.google_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-28` | Samedi | [Lire →](news/fr/2026-11-28.md) |

<sub>[Parcourir toute l’archive (179) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

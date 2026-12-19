# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-18
<sub>mis à jour le 19 décembre 2026 à 00:00</sub>

## Modèles et recherche en IA

- Anthropic a annoncé Claude Conjectures, une campagne de 11 semaines appliquant des agents Claude aux données génomiques et protéiques publiques : environ 2,3 millions de pistes de recherche estimées ont été générées, 60 000 ont été publiées pour examen humain et 270 ont été sélectionnées manuellement pour l'étude <sup>[1](<https://latent.space/p/ainews-claude-conjectures/>)</sup>.
- OpenAI indique que, hors workflows en masse, le nombre de décisions de conception de recherche prises par Codex a été multiplié par 16 entre avril et novembre, et étudie comment les chercheurs humains supervisent ces décisions prises par les agents <sup>[2](<https://openai.com/index/human-oversight-of-ai-research>)</sup>.
- OpenAI et Etched rapportent que leurs modèles ont écrit un kernel Kimi-K3 Gated MLA numériquement exact pour le matériel d'Etched, atteignant 97 % du roofline en 28 heures, et ont amélioré les performances de prefill et de decode de modèles déjà optimisés sur ce matériel <sup>[3](<https://openai.com/index/faster-inference-with-etched>)</sup>.
- OpenAI a publié GPT-Live-1.2, un modèle vocal full-duplex capable d'écouter, de parler et de voir simultanément, avec vidéo en direct native et partage d'écran ; il est désormais le modèle vocal par défaut pour les utilisateurs Plus, Pro, Business et Enterprise dans ChatGPT <sup>[4](<https://openai.com/index/introducing-gpt-live-1-2>)</sup>.
- Meta a publié Muse Realtime Voice, un modèle speech-to-speech destiné aux agents vocaux, qui maintient la conversation pendant qu'un modèle texte Muse ou l'agent propre au développeur traite les tâches en arrière-plan <sup>[5](<https://research.meta.ai/blog/muse-realtime-voice>)</sup>.
- Thinking Machines a présenté Inkling Interaction, un modèle temps réel qui suit ce que l'utilisateur voit, dit et fait, peut intervenir ou rester silencieux, et exécute des tâches en arrière-plan tout en continuant d'écouter et de parler <sup>[6](<https://thinkingmachines.ai/news/inkling-interaction/>)</sup>.
- Gemini Helium de Google est généralement disponible dans GitHub Copilot pour les forfaits payants avec facturation à l'usage, destiné au codage agentique multi-étapes assisté par outils <sup>[7](<https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/>)</sup>.
- Le fine-tuning de Gemma 4 31B par Google avec Tunix, en GRPO sur TPU, a réduit de 44,4 % le nombre moyen de tokens de raisonnement et de 26,4 % la latence multi-tours pour l'analytique conversationnelle BigQuery, tout en améliorant la précision d'exécution <sup>[8](<https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/>)</sup>.

## Outils pour développeurs et agents de codage

- GitHub a corrigé un bug des métriques d'usage de Copilot qui comptait deux fois les modifications des agents VS Code ; d'après les signalements datés du 11 décembre 2026, chaque modification n'est comptée qu'une fois sous agent_edit, de sorte que les totaux de loc_added_sum, loc_deleted_sum et user_initiated_interaction_count vont diminuer <sup>[9](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>)</sup>.
- L'API des métriques d'usage de GitHub expose désormais la dernière version connue de l'application Copilot par utilisateur (totals_by_copilot_app.last_known_app_version), utile pour suivre les déploiements et repérer les utilisateurs sur d'anciennes versions ; il n'y a pas de rétropopulation <sup>[10](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>)</sup>.
- GitHub Copilot Fusion sélectionne le modèle ou la combinaison de modèles par tâche, au niveau d'effort choisi par l'utilisateur ; GitHub annonce un coût inférieur de 58 % à Opus 5.5 Max avec Claude Code et une énergie inférieure de 41 % <sup>[11](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub a aussi annoncé le Copilot SDK, avec des modèles de décision et l'appel programmatique d'outils, tous deux en préversion publique, pour construire des software factories exécutant des workflows d'agents en continu <sup>[11](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>)</sup>.
- GitHub AI Scan signale désormais dans les alertes de code scanning certains usages faibles ou classiques de la cryptographie, afin d'aider à planifier une migration post-quantique ; en préversion publique et activé par défaut sur GitHub.com <sup>[12](<https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/>)</sup>.
- GitHub Apps ajoute la fédération de charges de travail pour les workflows Actions (préversion publique) : le jeton OIDC d'un workflow peut s'authentifier en tant qu'application, ce qui évite de stocker et de faire tourner les clés privées des apps dans les secrets <sup>[13](<https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/>)</sup>.
- Simon Willison a publié llm-openai-via-codex 0.1a1, un plugin corrigé qui utilise une session Codex/ChatGPT existante pour accéder aux modèles OpenAI facturés sur cet abonnement <sup>[14](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>)</sup>.
- Devin indique que, sur son harnais, Gemini 4 Neon obtient des scores proches d'Opus 5.5 sur les benchmarks de codage, avec un meilleur taux d'achèvement des tâches et moins de plaintes de dépassement de périmètre dans les sessions asynchrones, tandis qu'Opus reste plus performant pour la vérification et le travail d'interface <sup>[15](<https://devin.ai/blog/neon-vs-opus>)</sup>.
- OpenAI décrit comment Intelligent UI dans ChatGPT compile chaque réponse en programme sur le serveur puis la rend avec un runtime client, au-delà du Markdown <sup>[16](<https://openai.com/index/how-we-built-intelligent-ui>)</sup>.
- Une observation de designer sur les outils de design IA : ils génèrent d'abord des fonctionnalités larges et complexes, si bien que les designers retirent de plus en plus de fonctionnalités plutôt que de partir d'un MVP <sup>[17](<https://simonwillison.net/2026/Dec/18/hang-xu/>)</sup>.

## Infrastructure, DevOps et sécurité

- Cilium 1.20.6 corrige des blocages des politiques DNS lorsque de nombreux noms d'hôte résolvent vers peu d'adresses IP, une brève perturbation au démarrage du trafic de service, des champs obsolètes des logs de flux Hubble, et des annonces BGP sur les hôtes multi-interfaces <sup>[18](<https://github.com/cilium/cilium/releases/tag/v1.20.6>)</sup>.
- Redis a confirmé une intrusion : un attaquant a utilisé des jetons GitHub volés pour pousser des workflows malveillants dans neuf dépôts et a extrait 8,4 Mo de sauvegardes de 26 bases de données d'entrée de gamme ; Redis a révoqué les jetons, désactivé Actions dans les dépôts concernés et remplacé sa clé de signature des paquets Open Source, sans altération confirmée des paquets à ce stade <sup>[19](<https://www.scworld.com/brief/redis-reports-security-breach-involving-github-repositories-and-backup-data>), [20](<https://redis.io/blog/security-incident-redis-development-systems-122026/>)</sup>.
- Un incident de novembre chez 1Password a commencé par un faux recruteur proposant un test de programmation, qui a conduit au vol d'un jeton GitHub et à une version non relue déployée en production ; 1Password bloque désormais les accès distants entrants vers les appareils d'entreprise et limite les tags de version à une automatisation approuvée derrière une revue de PR <sup>[21](<https://1password.com/blog/security-incident-root-cause-remediation-nov-2026>)</sup>.
- Citizen Lab a reconstitué BADFRIEND, une chaîne d'exploitation zero-click Candiru sur WeChat Android construite à partir de six bugs de logique ; les utilisateurs doivent passer à WeChat 8.0.80 ou plus récent, et les développeurs embarquant SQLCipher doivent passer à 4.15.0 (CVE-2026-51936) <sup>[22](<https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/>)</sup>.
- Eclypsium documente les backdoors PAM de Linux sur les hôtes de bordure réseau et les jump hosts, et explique comment les trouver : rechercher pam_exec/expose_authtok dans /etc/pam.d, vérifier /etc/ld.so.preload, contrôler les modules avec rpm -V pam ou dpkg --verify, et supprimer les backdoors avant de réinitialiser les mots de passe <sup>[23](<https://eclypsium.com/blog/linux-pam-backdoors-network-edge/>)</sup>.
- CERT Polska a utilisé kosa, un plugin Codex CLI, pour trouver 44 CVE dans les outils CSIRT, avec des correctifs dans RT 5.0.11/6.0.4, MISP 2.5.52, nginx 1.30.7/1.31.9 et MWDB Core 2.19.0 <sup>[24](<https://cert.pl/en/posts/2026/12/csirt-bughunting>)</sup>.
- PgBouncer 1.26.2 corrige 10 CVE, dont une faille permettant de se connecter sous des rôles aux mots de passe expirés ou inexistants via md5 lorsque auth_query renvoie NULL <sup>[25](<https://www.pgbouncer.org/changelog.html#pgbouncer-126x>)</sup>.
- Go 1.26.12 et 1.27.5 vérifient par défaut les signatures Ed25519 et ML-DSA-44 dans la Checksum Database et envoient des parts de clé X25519MLKEM768 et P-384 ; l'équipe Go a mesuré une hausse de 110 % à 175 % de la charge CPU côté client par handshake face à des serveurs sans support post-quantique <sup>[26](<https://go.dev/blog/go-256ecc-pqc>)</sup>.
- Unit 42 relie 16 extensions Solidity typosquattées sur Open VSX à une même campagne qui utilisait une transaction de contrat intelligent Ethereum pour publier son URL C2 sous Windows <sup>[27](<https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/>)</sup>.
- The Hacker News rapporte que des attaquants ont copié des fichiers d'un système d'alerte d'urgence du ministère américain de la Justice via la faille NemesIIS IIS/ASP.NET (CVE-2026-142748, corrigée le 8 décembre) ; Microsoft recommande d'appliquer le correctif, de redémarrer et de remplacer les clés machine volées <sup>[28](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>)</sup>.

## Ingénierie des données et plateformes

- Databricks a publié en open source Unity Ontology, une couche de contexte anciennement appelée Genie Ontology, alors qu'elle s'engage davantage dans les agents d'entreprise <sup>[29](<https://latent.space/p/databricks-unity-ontology/>)</sup>.
- Les prévisions 2027 de Data Engineering Weekly soutiennent que l'architecture des données doit passer de pipelines orchestrés manuellement à des systèmes maintenus en continu, les agents IA devenant les principaux consommateurs des données d'entreprise <sup>[30](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>)</sup>.
- New Relic Federated Logs est devenu généralement disponible et conserve les données de logs dans le compte cloud et la région du client tout en restant interrogeable ; AWS est pris en charge au lancement, GCP et Azure suivront <sup>[31](<https://newrelic.com/blog/news/federated-logs-data-residency>)</sup>.
- Docker a décrit ses travaux 2026 sur Docker Hub, destinés à aider développeurs et agents à trouver des logiciels fiables et à les faire fonctionner rapidement <sup>[32](<https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/>)</sup>.

## L'IA dans l'industrie au sens large

- Nvidia a proposé aux fournisseurs cloud des conditions de partage de revenus pour les puces Vera Rubin 200, prenant environ les premiers 5 dollars par heure du prix dans le cadre d'engagements pluriannuels, actuellement pour les livraisons hors États-Unis uniquement <sup>[33](<https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?amp%3Butm_source=tldrnewsletter>)</sup>.
- Un podcast allemand prévoit que l'IA deviendra sensiblement plus chère pour les clients finaux plutôt que moins chère, les fournisseurs devant fonctionner de manière plus économique <sup>[34](<https://ai-first.ai/podcast/ki-prognosen-2027>)</sup>.
- Gilad Edelman soutient que les soumissions littéraires générées par IA sans déclaration sapent la crédibilité des revues et des éditeurs et désavantagent les auteurs qui font le travail eux-mêmes <sup>[35](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>)</sup>.
- Anthropic et Microsoft auraient commencé à plaider pour des réglementations qui rendraient plus difficile l'accès aux modèles ouverts, alors que ceux-ci sont de plus en plus viables comme substituts aux modèles de pointe dans de nombreux cas d'usage <sup>[36](<https://blog.pragmaticengineer.com/the-pulse-anthropic-microsoft-teaming-up-to-stop-capable-open-models/>)</sup>.

## Sources

1. [\[AINews\] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads](<https://latent.space/p/ainews-claude-conjectures/>) — _latent.space_
2. [Staying in the loop: Measuring human oversight of agent-mediated AI research](<https://openai.com/index/human-oversight-of-ai-research>) — _openai.com_
3. [From better models to faster inference with Etched](<https://openai.com/index/faster-inference-with-etched>) — _openai.com_
4. [Introducing GPT-Live-1.2 with full-duplex video](<https://openai.com/index/introducing-gpt-live-1-2>) — _openai.com_
5. [Meta's Muse Realtime Voice](<https://research.meta.ai/blog/muse-realtime-voice>) — _research.meta.ai_
6. [Inkling Interaction](<https://thinkingmachines.ai/news/inkling-interaction/>) — _thinkingmachines.ai_
7. [Gemini Helium in GitHub Copilot](<https://blog.github.com/changelog/2026-12-18-gemini-helium-in-github-copilot/>) — _github.blog_
8. [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](<https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/>) — _google ai_
9. [Corrected VS Code agent counts in Copilot usage metrics](<https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/>) — _github.blog_
10. [GitHub Copilot app versions now available in the usage metrics API](<https://blog.github.com/changelog/2026-12-17-copilot-app-versions-now-available-in-the-usage-metrics-api-ga/>) — _github.blog_
11. [How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day](<https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/>) — _github.blog_
12. [AI Scan adds alerts for weak and classical cryptography](<https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/>) — _github.blog_
13. [GitHub Apps now trust Actions workflows as credentials](<https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/>) — _github.blog_
14. [llm-openai-via-codex 0.1a1](<https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/>) — _simonwillison.net_
15. [Neon vs Opus: we measured what benchmarks can't tell you](<https://devin.ai/blog/neon-vs-opus>) — _devin.ai_
16. [How we built Intelligent UI in ChatGPT](<https://openai.com/index/how-we-built-intelligent-ui>) — _openai.com_
17. [Quoting Hang Xu](<https://simonwillison.net/2026/Dec/18/hang-xu/>) — _simonwillison.net_
18. [Cilium 1.20.6 (GitHub Release)](<https://github.com/cilium/cilium/releases/tag/v1.20.6>) — _github.com_
19. [Redis reports security breach involving GitHub repositories and backup data](<https://www.scworld.com/brief/redis-reports-security-breach-involving-github-repositories-and-backup-data>) — _scworld.com_
20. [Redis confirms breach: 8.4 MB of backups from 26 customer databases taken](<https://redis.io/blog/security-incident-redis-development-systems-122026/>) — _redis.io_
21. [November 2026 security incident: Root cause and remediation](<https://1password.com/blog/security-incident-root-cause-remediation-nov-2026>) — _1password.com_
22. [BADFRIEND: A Look at Candiru's In-the-Wild Zero-Click Exploit Against Android WeChat Users](<https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/>) — _citizenlab.ca_
23. [Linux PAM Backdoors at the Network Edge and How to Find Them](<https://eclypsium.com/blog/linux-pam-backdoors-network-edge/>) — _eclypsium.com_
24. [Finding vulnerabilities in CSIRT tools with kosa](<https://cert.pl/en/posts/2026/12/csirt-bughunting>) — _cert.pl_
25. [PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'](<https://www.pgbouncer.org/changelog.html#pgbouncer-126x>) — _pgbouncer.org_
26. [Go, 256-bit ECC, and Post-Quantum Cryptography](<https://go.dev/blog/go-256ecc-pqc>) — _go.dev_
27. [Blockchain-Powered Malware: How 16 Open VSX Extensions Turned Ethereum into C2](<https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/>) — _unit42.paloaltonetworks.com_
28. [Hackers Breach US Justice Department Emergency Alert System Using AI-Assisted Attack Tools](<https://thehackernews.com/2026/12/hackers-breach-us-justice-department.html>) — _thehackernews.com_
29. [The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology](<https://latent.space/p/databricks-unity-ontology/>) — _latent.space_
30. [DEW 2027 Predictions — The Year the Data Architecture Changes](<https://www.dataengineeringweekly.com/p/dew-2027-predictions-the-year-the>) — _dataengineeringweekly.com_
31. [New Relic Federated Logs: Data Residency](<https://newrelic.com/blog/news/federated-logs-data-residency>) — _newrelic.com_
32. [What we shipped on Docker Hub in 2026](<https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/>) — _docker.com_
33. [Nvidia Proposes New Revenue-Sharing Terms to Cloud Providers](<https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
34. [KI Prognosen 2027](<https://ai-first.ai/podcast/ki-prognosen-2027>) — _ai first podcast_
35. [Quoting Gilad Edelman](<https://simonwillison.net/2026/Dec/18/gilad-edelman/>) — _simonwillison.net_
36. [Anthropic & Microsoft teaming up to stop capable open models?](<https://blog.pragmaticengineer.com/the-pulse-anthropic-microsoft-teaming-up-to-stop-capable-open-models/>) — _blog.pragmaticengineer.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-12-05` | Samedi | [Lire →](news/fr/2026-12-05.md) |
| `2026-12-04` | Vendredi | [Lire →](news/fr/2026-12-04.md) |
| `2026-12-03` | Jeudi | [Lire →](news/fr/2026-12-03.md) |

<sub>[Parcourir toute l’archive (183) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

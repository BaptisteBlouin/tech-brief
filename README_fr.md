# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-17
<sub>mis à jour le 18 décembre 2026 à 00:00</sub>

## Modèles d'IA et sorties de nouvelles versions de pointe

- Google a lancé Gemini Titanium, un modèle de pointe dédié à la cybersécurité, développé avec Wiz, capable de trouver des vulnérabilités logicielles, d'évaluer si elles sont exploitables, d'exécuter des tests d'intrusion autorisés et de proposer des correctifs ; Google affirme qu'il s'agit du premier modèle Gemini entraîné spécifiquement pour cette tâche <sup>[1](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>)</sup>. Lors de tests sur le code de Chrome, il a trouvé 5 fois plus de vulnérabilités vérifiées que les modèles concurrents de sa catégorie <sup>[2](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>)</sup>.
- Le programme d'accès réservé aux défenseurs de Google, Fairwind, avait auparavant donné un accès anticipé à Gemini 4 Argon et Carbon <sup>[1](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>)</sup>.
- Mistral 5 Nano et Flash sont présentés en avant-première comme des modèles à poids ouverts développés avec NVIDIA ; Nano compte 95 milliards de paramètres (7 milliards actifs), fonctionne sur un seul GPU NVIDIA Hopper et affiche les taux de refus les plus élevés du secteur pour les tâches malveillantes <sup>[3](<https://mistral.ai/news/mistral-5>)</sup>.
- Meta a publié Muse Video 2 et Muse Image 2, destinés à créer et modifier vidéos et images, avec des clips pouvant aller jusqu'à 30 secondes et pouvant utiliser des images, vidéos ou sons comme références <sup>[4](<https://research.meta.ai/blog/muse-video2-and-image2>)</sup>.
- Google a publié Gemini Live 1 et Gemini Live Duplex 1 pour des conversations vocales et vidéo en temps réel ; Duplex 1 peut voir, écouter et parler simultanément et se classe en tête de l'Artificial Analysis Speech-to-Speech Index <sup>[5](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/>)</sup>.

## Outils pour développeurs et codage assisté par IA

- GitHub Copilot est désormais disponible en version générale dans Xcode 27.3, utilisable depuis l'assistant de codage intégré à Xcode sans installer de version bêta de Xcode, avec prise en charge de toutes les formules Copilot <sup>[6](<https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/>)</sup>.
- Cohere a présenté North Code, une plateforme de codage pour entreprises regroupant des agents de codage, une revue de sécurité facultative sur chaque pull request et une gouvernance centralisée, déployable en environnements privés ; Cohere affirme que ses ingénieurs l'ont utilisée plus de trois fois autant que leur outil de codage le plus utilisé auparavant <sup>[7](<https://cohere.com/blog/introducing-north-code>)</sup>.
- Copilot dans le cloud lit désormais un répertoire .copilot depuis votre dépôt de dotfiles, de sorte que vos compétences personnelles, agents personnalisés et instructions vous suivent d'une session cloud à l'autre <sup>[8](<https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/>)</sup>.
- Le serveur MCP de GitHub a reçu un outil list_code_quality_findings, permettant aux agents de lister, trier et parcourir par pages les résultats de Code Quality ouverts ou ignorés, et d'en récupérer les détails pour un correctif <sup>[9](<https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/>)</sup>.
- La fonction d'écriture rapide de Claude, en bêta, permet de dicter ou de faire rédiger et modifier du texte par Claude dans presque toutes les applications de bureau, et la traduction en direct est également en bêta <sup>[10](<https://claude.com/resources/articles/talk-instead-of-type>)</sup>.
- Datasette Enrichments, qui applique aux tables des transformations ligne par ligne comme le géocodage ou l'extraction par expression régulière, permet désormais à un Datasette Agent de suggérer et de configurer des enrichissements <sup>[11](<https://simonwillison.net/2026/Dec/16/datasette-enrichments/>)</sup>.

## Agents, évaluation et fiabilité

- Harrison Chase et Julia Schottenstein de LangChain décrivent la manière dont ils exploitent leurs propres agents, dont Robin (anciennement Open SWE), et soutiennent que le nombre d'agents approprié dépend du travail à accomplir <sup>[12](<https://latent.space/p/langchain-agents/>)</sup>.
- Les recommandations d'ingénierie d'Anthropic sur un cycle de développement logiciel natif à l'IA conseillent de s'accorder sur des objectifs, d'identifier le principal goulot d'étranglement et de le corriger avec une seule équipe, car accélérer seulement le codage fait s'accumuler les retards à la revue de code et aux preuves de mise en production <sup>[13](<https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>)</sup>.
- Le guide d'Anthropic sur l'évaluation des nouveaux modèles recommande de construire les évaluations à partir de travaux réels, de retester chaque niveau d'effort lorsqu'un nouveau modèle sort, de noter davantage que la simple réussite ou l'échec, et de vérifier l'évaluation elle-même <sup>[14](<https://claude.com/resources/articles/how-teams-evaluate-new-models>)</sup>.
- L'examen des benchmarks publics d'IA par Hamel Husain révèle de sérieuses failles dans les plus populaires et conseille de ne jamais se fier à un score unique issu d'un benchmark tiers pour comparer des modèles proches <sup>[15](<https://hamel.dev/blog/posts/benchmarks/>)</sup> <sup>[16](<https://hamel.dev/blog/posts/benchmarks/index.html>)</sup>.
- Snyk a constaté que les pull requests contenant un commit signé par une IA échouaient à sa vérification des dépendances dans 2,7 % des cas, contre 1,7 % pour les autres ; avec des contrôles en place, les deux groupes présentaient le même taux de retour en arrière à 30 jours <sup>[17](<https://snyk.io/blog/building-snyk-software-factory-ai-agents>)</sup>.

## Infrastructure, MLOps et données

- PyTorch 2.16 ajoute la prise en charge de Mooncake dans torch.distributed, le TLS en option pour le TCP Store et le NCCL TCP, la compilation anticipée pour le service avec rejeu de graphes CUDA pour les modèles AOTInductor, ainsi que des noyaux Metal natifs sur Apple Silicon, avec une attention environ 2 fois plus rapide que MPSGraph <sup>[18](<https://pytorch.org/blog/pytorch-2-16-release-blog/>)</sup>.
- LiteRT exécute désormais les modèles Gemma 4 pour ordinateur jusqu'à 1,6 fois plus vite grâce aux nouveaux backends NVIDIA TensorRT RTX et NPU, avec un résultat sur NVIDIA RTX 5080 à un contexte de 64k <sup>[19](<https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/>)</sup>.
- pg_pinecone v0.15.0 construit de grands index natifs à partir de vecteurs compressés, réduisant l'usage mémoire d'environ 20 fois, et accélère d'environ 6 fois les requêtes à filtrage restrictif <sup>[20](<https://www.pinecone.io/blog/pg-pinecone-v0-15/>)</sup>.
- Docker Sandboxes inclut désormais un accès intégré à des modèles à poids ouverts de premier plan, sans clé d'API à configurer, dans le cadre d'une nouvelle formule à 20 $ par mois <sup>[21](<https://www.docker.com/blog/docker-sandboxes-built-in-inference/>)</sup>. Un guide Docker montre comment exécuter Cline dans un sandbox en mode clone, afin que ses modifications restent dans une copie Git séparée jusqu'à leur examen <sup>[22](<https://www.docker.com/blog/docker-sandboxes-cline/>)</sup>.
- Whatnot a découpé sa plateforme de données monolithique en piles modulaires, réduisant de 45 % le délai entre la fusion et la mise en production, et faisant passer l'exécution à temps des pipelines à haute fréquence de 57 % à 99,87 % <sup>[23](<https://www.whatnot.com/engineering/modular-data-stacks-from-data-monolith-to-data-mesh>)</sup>.
- L'équipe ingénierie de Meta a migré les pipelines de diffusion en direct en faisant tourner l'ancien et le nouveau pipeline côte à côte, en comparant des résultats quasi simultanés et en effectuant des bascules à l'heure des événements avec un chemin de retour arrière prêt <sup>[24](<https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>)</sup>.

## Sécurité

- Cisco signale l'exploitation active de CVE-2026-131524, une faille CVSS 10.0 dans le serveur web VPN des pare-feu ASA et FTD, permettant une exécution de code root sans authentification ; la CISA a fixé au 19 décembre la date limite de correction <sup>[25](<https://shiftdelete.net/en/cisco-asa-ftd-vpn-flaw-cve-2026-131524-exploited-cvss-10>)</sup>.
- Une faille kTLS du noyau Linux, baptisée « Dirty Wrap », pourrait permettre à des utilisateurs locaux non privilégiés d'écraser le cache de pages d'un fichier et d'obtenir les droits root sur les principales distributions <sup>[26](<https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html>)</sup>.
- Microsoft signale qu'un framework offensif agentique a été utilisé dans une attaque sur la chaîne d'approvisionnement du programme de mise à jour DEUTZ SerDia, diffusant des scripts de vol d'identifiants vers plus d'un millier d'appareils dans des centaines d'organisations <sup>[27](<https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>)</sup>.
- Une compromission de la chaîne d'approvisionnement Bex a exfiltré des identifiants cloud et Kubernetes via les journaux publics de GitHub Actions, les workflows planifiés toutes les heures exécutant les hooks <sup>[28](<https://socket.dev/blog/bex-compromise>)</sup>.

## IA appliquée à la science

- Claude Conjectures d'Anthropic est un catalogue ouvert de plusieurs centaines de découvertes candidates en biologie, identifiées par des agents Claude dans des données génomiques publiques, avec jusqu'à 100 millions de dollars de subventions pour les poursuivre <sup>[29](<https://www.anthropic.com/conjectures>)</sup>.
- Dyno Therapeutics présente son approche pour prédire quelles cellules ont besoin d'un médicament génétique, en soutenant qu'une expérience ratée peut être aussi instructive qu'une réussie <sup>[30](<https://latent.space/p/dyno/>)</sup>.
- L'expérience d'Epoch AI, d'un coût d'environ 4,5 millions de dollars, a montré que des budgets d'inférence plus importants continuaient de payer sur les problèmes mathématiques difficiles, et que les modèles ont résolu six problèmes sans solution publiée auparavant <sup>[31](<https://epoch.ai/publications/inference-scaling-research-mathematics>)</sup>.

## Tendances de l'IA et contexte du secteur

- Un bilan de fin d'année sur l'IA en 2026 note que la montée en échelle des grands modèles de langage est sous pression, car les données d'entraînement fraîches sont rares et les puces de plus en plus coûteuses <sup>[32](<https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/>)</sup>.
- Un bilan de fin d'année sur les tendances du développement logiciel décrit le passage du prompting aux outils de codage par IA, puis au développement agentique, et note que les entreprises ont freiné leurs dépenses en IA au second semestre, alors même que la dépense nette par ingénieur continuait d'augmenter <sup>[33](<https://latent.space/p/top-5-ai-dev-trends-2026/>)</sup>.

## Sources

1. [\[AINews\] Gemini Titanium: frontier blue/red team cybersecurity](<https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/>) — _latent.space_
2. [Gemini Titanium](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>) — _blog.google_
3. [Mistral 5. Nano and Flash](<https://mistral.ai/news/mistral-5>) — _mistral_
4. [Meta's Muse Video 2 and Muse Image 2](<https://research.meta.ai/blog/muse-video2-and-image2>) — _research.meta.ai_
5. [Gemini Live 1 and Gemini Live Duplex 1](<https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/>) — _blog.google_
6. [GitHub Copilot is now generally available in Xcode](<https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/>) — _github.blog_
7. [Introducing North Code: The sovereign AI coding platform, built for enterprise control](<https://cohere.com/blog/introducing-north-code>) — _cohere_
8. [Customize GitHub Copilot in the cloud with dotfiles](<https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/>) — _github.blog_
9. [List GitHub Code Quality findings with the GitHub MCP server](<https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/>) — _github.blog_
10. [Talk instead of type with Claude in more apps and languages](<https://claude.com/resources/articles/talk-instead-of-type>) — _claude_
11. [Datasette Enrichments (Datasette Advent Day 16)](<https://simonwillison.net/2026/Dec/16/datasette-enrichments/>) — _simonwillison.net_
12. [The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain](<https://latent.space/p/langchain-agents/>) — _latent.space_
13. [The path to an AI-native SDLC: where and how to start](<https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start>) — _claude_
14. [How to evaluate new models: four best practices from six teams](<https://claude.com/resources/articles/how-teams-evaluate-new-models>) — _claude_
15. [Lies, Damned Lies, and AI Benchmarks](<https://hamel.dev/blog/posts/benchmarks/>) — _hamel.dev_
16. [Lies, Damned Lies, and AI Benchmarks](<https://hamel.dev/blog/posts/benchmarks/index.html>) — _hamel.dev_
17. [What Building Snyk's Software Factory Taught Us](<https://snyk.io/blog/building-snyk-software-factory-ai-agents>) — _snyk.io_
18. [PyTorch 2.16 Release Blog](<https://pytorch.org/blog/pytorch-2-16-release-blog/>) — _pytorch.org_
19. [Run Gemma 4 faster on desktop with new LiteRT accelerators](<https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/>) — _google ai_
20. [pg_pinecone v0.15.0: Speed Up, Memory Down!](<https://www.pinecone.io/blog/pg-pinecone-v0-15/>) — _pinecone_
21. [Docker Sandboxes Now Come with Built-in Inference](<https://www.docker.com/blog/docker-sandboxes-built-in-inference/>) — _docker.com_
22. [How to Use Docker Sandboxes with Cline](<https://www.docker.com/blog/docker-sandboxes-cline/>) — _docker.com_
23. [Modular Data Stacks: From Data Monolith to Data Mesh](<https://www.whatnot.com/engineering/modular-data-stacks-from-data-monolith-to-data-mesh>) — _whatnot.com_
24. [From Batch to Streaming: Reusing a Migration Methodology at Meta Scale](<https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale/>) — _engineering.fb.com_
25. [Cisco ASA and FTD Flaw CVE-2026-131524 Exploited at CVSS 10](<https://shiftdelete.net/en/cisco-asa-ftd-vpn-flaw-cve-2026-131524-exploited-cvss-10>) — _shiftdelete.net_
26. [New Linux ‘Dirty Wrap' Exploit Lets Unprivileged Users Gain root Across Major Distributions](<https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html>) — _thehackernews.com_
27. [Agentic offensive framework used in software supply chain attack affecting hundreds](<https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/>) — _microsoft.com_
28. [Bex Supply Chain Attack Exfiltrates Cloud and Kubernetes Credentials Through Public GitHub Actions Logs](<https://socket.dev/blog/bex-compromise>) — _socket.dev_
29. [Introducing Claude Conjectures](<https://www.anthropic.com/conjectures>) — _anthropic news_
30. [🔬 A GPU for Biology — Adrian Veres & Sam Sinai, Dyno Therapeutics](<https://latent.space/p/dyno/>) — _latent.space_
31. [Testing the Limits of Inference Scaling for Mathematics](<https://epoch.ai/publications/inference-scaling-research-mathematics>) — _epoch.ai_
32. [These 10 charts show what changed in AI in 2026](<https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/>) — _technologyreview.com_
33. [Top 5 AI Software Development Trends of 2026](<https://latent.space/p/top-5-ai-dev-trends-2026/>) — _latent.space_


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

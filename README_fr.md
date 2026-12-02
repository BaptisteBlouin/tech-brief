# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-01
<sub>mis à jour le 2 décembre 2026 à 00:00</sub>

## Sécurité et cryptographie

- Anthropic a publié quatre articles mathématiques sur la cryptographie fondée sur les réseaux (lattices), accompagnés d'une formalisation en Lean ; l'article principal propose de nouvelles stratégies contre les problèmes de réseaux qui sous-tendent les algorithmes post-quantiques ML-DSA et ML-KEM <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>), [2](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>), [3](<https://www.wsj.com/tech/cybersecurity/anthropics-ai-finds-crack-in-quantum-proof-encryption-standards-2089f97e?amp%3Breflink=desktopwebshare_permalink%3Futm_source%3Dtldrnewsletter>)</sup>.
- Cloudflare affirme que ces travaux sont purement théoriques et n'affectent pas les cryptosystèmes déployés, en rappelant que 73 % du trafic humain vers Cloudflare est déjà chiffré en post-quantique <sup>[1](<https://blog.cloudflare.com/pq-is-still-safe/>)</sup>.
- Un groupe de revue des incidents cryptographiques, lancé par 21 cryptographes dont Dan Boneh, Matthew Green et Chris Peikert, conseillera sur la divulgation des cassures cryptographiques <sup>[4](<https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622>)</sup>.
- À partir du 1er février 2027, GitHub rejettera les demandes d'autorisation OAuth dont l'URI de redirection contient un fragment d'URL, car les fragments peuvent servir à intercepter les codes ou jetons d'autorisation ; les applications concernées doivent supprimer ce fragment dès maintenant <sup>[5](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>), [6](<https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/>)</sup>.
- Un guide de préparation à une éventuelle cassure de RSA donne la priorité aux canaux où RSA transportait des secrets (TLS 1.2 avec RSA statique, clés de données encapsulées par RSA), puis aux clés de signature, et recommande l'échange de clés hybride ML-KEM ainsi que des certificats Ed25519 ou ECDSA ; aucune cassure de RSA-2048 n'avait été publiée au 29 novembre <sup>[7](<https://piszczek.pl/blog/rsa-break-playbook>)</sup>.
- Un développeur turc a attribué le fonctionnement de Discord sans VPN à TLS post-quantique : la part de clé X25519MLKEM768 a fragmenté le ClientHello sur plusieurs segments TCP, et un bogue d'analyse DPI a laissé passer le trafic <sup>[8](<https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors>)</sup>.
- La recherche agentique de vulnérabilités de Datadog s'appuie sur des « threat packs » validés par des humains (fichiers Markdown décrivant le système, ses invariants de sécurité et les contrôles compensatoires) pour aider un LLM à valider les constats et réduire les faux positifs <sup>[9](<https://www.datadoghq.com/blog/datadogs-agentic-vulnerability-hunting-system/>)</sup>.
- Project C2 d'AWS combine LLMs et raisonnement automatisé ; il a trouvé 800 bogues dans 22 projets open source, et les correctifs ont été transmis aux mainteneurs <sup>[10](<https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss>)</sup>.
- CloudSEK détaille un affilié de Rhysida qui a mené des intrusions via l'agent de programmation IA OpenCode, en exploitant des identifiants VPN divulgués, un mot de passe administrateur par défaut et une injection SQL dans Metabase (CVE-2026-72898) ; les défenseurs doivent imposer le MFA, corriger Metabase et conserver des sauvegardes immuables <sup>[11](<https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks>)</sup>.
- La campagne Countershift du FBI, qui court jusqu'au 1er mars dans ses 55 bureaux régionaux, aide les organisations à se préparer aux intrusions pilotées par l'IA <sup>[12](<https://www.fbi.gov/investigate/cyber/countershift>)</sup>.

## Ingénierie des données

- Atlan a migré sa plateforme de données vers DuckDB exécuté en processus sur des tables Parquet et Apache Iceberg dans Amazon S3, remplaçant StarRocks par un service DuckDB à calcul éphémère, pour un coût inférieur d'environ 40 % ; plusieurs de ses correctifs auraient été intégrés à DuckDB 2.0 <sup>[13](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>)</sup>.
- DuckLabs a annoncé DuckDB comme service managé dans Amazon Athena (préversion, disponibilité générale prévue en 2027) ainsi que DuckDB Scales, une extension de mise à l'échelle horizontale au-delà de 100 To, dont la publication open source est prévue pour le premier semestre 2027 <sup>[14](<https://duckdb.org/2026/12/01/duckdb-scales.html>)</sup>.
- Pinterest a construit une recherche propulsée par LLM couvrant 20 langues, avec un entraînement minimal <sup>[15](<https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search>)</sup>.

## Modèles, outils LLM et recherche

- Anthropic a reporté le pré-entraînement de son prochain modèle de novembre à janvier pour traiter des questions de sécurité et d'alignement ; Dario Amodei a proposé des mesures de rythme, comme un délai de 14 jours après l'entraînement de chaque modèle de pointe avant de l'utiliser pour la R&D en IA <sup>[16](<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>), [17](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>), [18](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>)</sup>.
- OpenAI propose la perte de pré-entraînement (perplexité) comme métrique standardisée pour comparer les modèles entre laboratoires <sup>[19](<https://thezvi.wordpress.com/2026/11/30/openai-shares-perplexity-as-measure-of-intelligence/>)</sup>.
- Gemini 4 Neon est sorti après une présentation de Google DeepMind sur le post-entraînement, qui évalue les sorties d'agents comme le ferait un relecteur d'ingénierie, ainsi que sur des tâches d'ingénierie agentique s'étalant sur plusieurs jours <sup>[20](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>)</sup>.
- Sur OpenRouter, les utilisateurs ont dépensé davantage pour les modèles de Google que pour ceux d'Anthropic, pour la première fois en 2026 <sup>[21](<https://x.com/OpenRouter/status/2127441848339988867>)</sup>.
- Voxtral Transcribe 3 de Mistral étend la transcription à 53 langues, avec une variante Small basée sur Mistral Small 4 et une variante Mini à 0,003 $/min, et ajoute la diarisation et le biais contextuel <sup>[22](<https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive>)</sup>.
- CellGemma, un nouveau modèle ouvert de DeepMind, prédit comment les cellules humaines réagissent à des traitements candidats ; il a contribué à identifier des médicaments rendant sensibles à la thérapie CAR T des cellules tumorales résistantes, vérifié en laboratoire <sup>[23](<https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/>)</sup>.
- Allen AI a publié DR Tulu 2, un agent ouvert de recherche approfondie entraîné dans des environnements simulés <sup>[24](<https://huggingface.co/blog/allenai/dr-tulu2>)</sup>, et Olmicro, une famille de petits modèles de langage hybrides entièrement ouverts destinés à du matériel modeste <sup>[25](<https://allenai.org/blog/olmicro>)</sup>.
- Les modèles en boucle (looped) peuvent prédire plusieurs tokens futurs ; la méthode de décodage auto-spéculatif « Floodgates » atteint une accélération sans perte allant jusqu'à 7,5x <sup>[26](<https://arxiv.org/abs/2611.33896>)</sup>.
- Airbnb a réduit le cycle d'itération d'évaluation des LLM de quelques semaines à environ un jour en mettant en cache les références générées et les scores des juges pour disposer d'une base stable <sup>[27](<https://medium.com/airbnb-engineering/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on-14e2d35198b4>)</sup>.
- La conception des harnais d'agents (permissions d'outils, stockage des sessions, mémoire, ordonnancement) diffère entre Pi, OpenCode, Hermes et OpenClaw, même avec le même modèle <sup>[28](<https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses>)</sup>.

## Outils pour développeurs et génie logiciel

- Cursor a été rebaptisé Grok Build ; à partir du 7 décembre, les utilisateurs doivent mentionner @Build au lieu de @Cursor dans Slack et GitHub <sup>[29](<https://simonwillison.net/2026/Dec/1/josh-dunsterville/>), [30](<https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/>)</sup>.
- GitHub a reconstruit la revue de code Copilot : plusieurs relecteurs IA indépendants, basés sur des modèles différents, exécutent la revue et fusionnent leurs constats <sup>[31](<https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>)</sup>.
- La palette de commandes de GitHub est désormais disponible en général, avec une navigation au clavier et des corrections d'accessibilité <sup>[32](<https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/>)</sup>.
- GitHub met fin à la préversion des règles de modèles ciblées par organisation, qui prendra fin le 12 janvier 2027 <sup>[33](<https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/>)</sup> ; il introduira également des limites de plateforme pour les organisations et les entreprises à partir du 5 janvier 2027 (limite souple de 25 000 utilisateurs par organisation, limite stricte de 50 000) <sup>[34](<https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/>)</sup>.
- Docker VMM est disponible en général pour Docker Desktop sur macOS, Windows et Linux, avec des tâches courantes environ deux fois plus rapides et une restitution automatique de la mémoire <sup>[35](<https://www.docker.com/blog/announcing-docker-vmm-ga/>)</sup>.
- Le vérificateur de types ty d'Astral a atteint la version 1.0 ; chez OpenAI, il a donné un gain médian de vitesse de 24x et une mémoire de pointe inférieure de 73 % par rapport au vérificateur précédent <sup>[36](<https://simonwillison.net/2026/Dec/1/ty/>)</sup>.
- L'Orchestrator de Google Antigravity change de modèle au sein d'une même tâche ; il s'est approché du taux de réussite de Carbon sur Terminal-Bench 4.0 tout en terminant 19 % plus vite <sup>[37](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>)</sup>.
- Safari 27 embarque un serveur MCP natif dans safaridriver, utilisable par Claude Code, Codex et Cursor <sup>[38](<https://flaviocopes.com/safari-mcp/>)</sup>.
- OpenSRE examine les exécutions CI échouées en lisant les journaux et propose des correctifs, et distingue les instabilités d'infrastructure des régressions <sup>[39](<https://github.com/Tracer-Cloud/opensre>)</sup>.
- Une configuration auto-hébergée fait tourner des agents de programmation dans des machines virtuelles Proxmox jetables, reconstruites avec cloud-init et Ansible et pilotées par les étiquettes des tickets Forgejo <sup>[40](<https://kudmitry.com/articles/self-hosted-software-development-factory/>)</sup>.
- TorchTLX apporte des noyaux spécifiques à l'architecture à TorchInductor sur NVIDIA Hopper/Blackwell et AMD MI300X/MI350X/MI450X, avec des gains allant jusqu'à 1,2x grâce aux modèles GEMM et d'attention, et jusqu'à 1,5x grâce à une fusion plus riche <sup>[41](<https://pytorch.org/blog/torchtlx/>)</sup> ; TLX.ops annonce des noyaux GEMM jusqu'à 1,4x plus rapides que cuBLAS/hipBLASLt <sup>[42](<https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/>)</sup>.
- Ramp a développé en interne son propre harnais de programmation, son routeur de modèles et son environnement d'exécution d'agents, et commercialise désormais une partie de cette infrastructure sous forme de produits autonomes <sup>[43](<https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation>)</sup>.
- Les versions de Ladybird et de Datasette, ainsi que d'autres outils courants, sont omises car routinières.

## Infrastructure, cloud et matériel

- Docker VMM et le projet de centre de données flottant de Samsung Heavy au Texas (deux unités de 50 MW, refroidies par la rivière) illustrent des conceptions alternatives de centres de données <sup>[44](<https://www.bloomberg.com/news/articles/2026-11-30/samsung-heavy-hopes-to-build-world-s-first-large-floating-data-center-in-texas?amp%3Butm_source=tldrnewsletter>)</sup>.
- Amazon lance une offre multimilliardaire pour vendre ses propres puces d'IA à d'autres entreprises, afin de concurrencer Nvidia <sup>[45](<https://www.bloomberg.com/news/features/2026-11-29/amazon-s-ai-chip-ambitions-set-it-on-a-course-to-compete-with-nvidia?amp%3Butm_source=tldrnewsletter>)</sup>.
- AWS Quick a ajouté Quick Docs, Sheets et Slides, pour que personnes et agents puissent modifier ensemble les mêmes fichiers <sup>[46](<https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html>), [47](<https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work>)</sup>.
- Les réseaux d'entreprise subissent une charge accrue : les tâches d'IA agentique génèrent environ 450 % de trafic réseau en plus que les tâches menées par des humains, selon une estimation <sup>[48](<https://www.technologyreview.com/2026/12/01/1148091/raising-the-stakes-for-enterprise-networks-with-ai-modernization/>)</sup>.
- Le projet d'agent de connaissances personnelles de Google pour la recherche en 2027 a été annoncé <sup>[49](<https://www.seroundtable.com/google-search-personal-knowledge-agent-42644.html>)</sup>.

## Sources

1. [Post-quantum cryptography is still safe](<https://blog.cloudflare.com/pq-is-still-safe/>) — _blog.cloudflare.com_
2. [Anthropic’s bombshell cryptography breakthrough is kind of fine, actually](<https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/>) — _technologyreview.com_
3. [Anthropic's AI Finds Crack in Quantum-Proof Encryption Standards](<https://www.wsj.com/tech/cybersecurity/anthropics-ai-finds-crack-in-quantum-proof-encryption-standards-2089f97e?amp%3Breflink=desktopwebshare_permalink%3Futm_source%3Dtldrnewsletter>) — _wsj.com_
4. [Leading cryptography researchers launch group for disclosing cryptographic breaks](<https://www.theblock.co/news/ecosystems/2026-11-29-leading-cryptography-researchers-launch-group-for-disclosing-cryptographic-breaks-447622>) — _theblock.co_
5. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps>) — _github.blog_
6. [Deprecating redirect URI fragments for OAuth and GitHub Apps](<https://blog.github.com/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/>) — _github.blog_
7. [What to Do If RSA Is Broken: A Playbook for the First Hour, Week, Quarter and Year](<https://piszczek.pl/blog/rsa-break-playbook>) — _piszczek.pl_
8. [Post-quantum cryptography is breaking government censors](<https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors>) — _xetera.dev_
9. [How We Built Datadog's Agentic Vulnerability Hunting System](<https://www.datadoghq.com/blog/datadogs-agentic-vulnerability-hunting-system/>) — _datadoghq.com_
10. [Project C2: new AWS technique spots the rare bugs the most advanced models miss](<https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss>) — _aboutamazon.com_
11. [Caught in 4K: The Rhysida Files](<https://www.cloudsek.com/blog/rhysida-ransomware-ai-assisted-cyberattacks>) — _cloudsek.com_
12. [FBI Launches Campaign Against AI-Enabled Cyberattacks](<https://www.fbi.gov/investigate/cyber/countershift>) — _fbi.gov_
13. [How Atlan Moved Its Data Platform from Spark and StarRocks to DuckDB on S3](<https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb.html>) — _duckdb.org_
14. [DuckDB Scales and DuckDB in Amazon Athena](<https://duckdb.org/2026/12/01/duckdb-scales.html>) — _duckdb.org_
15. [How Pinterest Built LLM-Powered Search in 20 Languages With Minimal Training](<https://blog.bytebytego.com/p/how-pinterest-built-llm-powered-search>) — _blog.bytebytego.com_
16. [Dario Amodei Calls to Pace the Frontier](<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>) — _darioamodei.com_
17. [Anthropic delays AI model training to address safety, “self improvement” concerns](<https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/>) — _arstechnica.com_
18. [Anthropic CEO Delays Model Training, Urges AI Guardrails](<https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay>) — _axios.com_
19. [OpenAI Shares Perplexity As Measure of Intelligence](<https://thezvi.wordpress.com/2026/11/30/openai-shares-perplexity-as-measure-of-intelligence/>) — _thezvi.wordpress.com_
20. [How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero](<https://latent.space/p/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero/>) — _latent.space_
21. [Yesterday, OpenRouter users spent more on models from Google than from Anthropic for the first time in 2026](<https://x.com/OpenRouter/status/2127441848339988867>) — _x.com_
22. [Voxtral Transcribe 3: Under the hood.](<https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive>) — _mistral_
23. [CellGemma: Predicting cell responses to help accelerate cancer research](<https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/>) — _deepmind.google_
24. [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](<https://huggingface.co/blog/allenai/dr-tulu2>) — _huggingface.co_
25. [Olmicro: Efficient Hybrid Models](<https://allenai.org/blog/olmicro>) — _allenai.org_
26. [Looped Models are Fast Multi-Token Predictors](<https://arxiv.org/abs/2611.33896>) — _arxiv 2611.33896_
27. [From weeks to a day: how we made LLM evaluation fast enough to iterate on](<https://medium.com/airbnb-engineering/from-weeks-to-a-day-how-we-made-llm-evaluation-fast-enough-to-iterate-on-14e2d35198b4>) — _medium.com_
28. [A Visual Guide to Agent Harnesses](<https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses>) — _newsletter.maartengrootendorst.com_
29. [Quoting Josh Dunsterville](<https://simonwillison.net/2026/Dec/1/josh-dunsterville/>) — _simonwillison.net_
30. [Cursor has been officially Grok-ified](<https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/>) — _engadget.com_
31. [Inside GitHub Copilot Code Review](<https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/>) — _github.blog_
32. [The GitHub command palette, rebuilt](<https://blog.github.com/changelog/2026-12-01-a-rebuilt-command-palette-is-now-generally-available/>) — _github.blog_
33. [Targeted organization model rules are closing down](<https://blog.github.com/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/>) — _github.blog_
34. [Upcoming GitHub platform limits protect the customer experience](<https://blog.github.com/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/>) — _github.blog_
35. [Announcing Docker VMM GA](<https://www.docker.com/blog/announcing-docker-vmm-ga/>) — _docker.com_
36. [ty 1.0](<https://simonwillison.net/2026/Dec/1/ty/>) — _simonwillison.net_
37. [How agents are reshaping software engineering](<https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/>) — _blog.google_
38. [Safari's built-in MCP server for AI coding agents](<https://flaviocopes.com/safari-mcp/>) — _flaviocopes.com_
39. [OpenSRE](<https://github.com/Tracer-Cloud/opensre>) — _github.com_
40. [Self-hosted software development factory](<https://kudmitry.com/articles/self-hosted-software-development-factory/>) — _kudmitry.com_
41. [TorchTLX](<https://pytorch.org/blog/torchtlx/>) — _pytorch.org_
42. [TLX.ops: Bridging Kernel Research and Real-World Performance](<https://pytorch.org/blog/tlx-ops-bridging-kernel-research-and-real-world-performance/>) — _pytorch.org_
43. [Inside Ramp's AI Transformation](<https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation>) — _newsletter.pragmaticengineer.com_
44. [Samsung Heavy Aims for World's First Large Floating Data Center](<https://www.bloomberg.com/news/articles/2026-11-30/samsung-heavy-hopes-to-build-world-s-first-large-floating-data-center-in-texas?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
45. [Amazon Angles to Take On Nvidia With Its Own AI Chip Business](<https://www.bloomberg.com/news/features/2026-11-29/amazon-s-ai-chip-ambitions-set-it-on-a-course-to-compete-with-nvidia?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
46. [Amazon unveils AI-powered word processor, spreadsheet apps to challenge Microsoft](<https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html>) — _cnbc.com_
47. [AWS Quick's New AI-Native Productivity Tools](<https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work>) — _aboutamazon.com_
48. [Raising the stakes for enterprise networks with AI modernization](<https://www.technologyreview.com/2026/12/01/1148091/raising-the-stakes-for-enterprise-networks-with-ai-modernization/>) — _technologyreview.com_
49. [Google Search To Transform Into Personal Knowledge Agent In 2027](<https://www.seroundtable.com/google-search-personal-knowledge-agent-42644.html>) — _seroundtable.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-17` | Mardi | [Lire →](news/fr/2026-11-17.md) |

<sub>[Parcourir toute l’archive (168) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

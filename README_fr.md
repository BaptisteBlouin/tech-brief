# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-08
<sub>mis à jour le 9 décembre 2026 à 00:01</sub>

## Modèles d'IA et recherche

- NeurIPS 2026 se tient actuellement à Sydney avec 30 709 soumissions à la piste principale, soit 42 % de plus que l'an dernier <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. Un épisode de latent.space a rassemblé les choix de plusieurs chercheurs pour des articles marquants, dont Recursive Language Models, où le modèle dispose d'un REPL et peut écrire du code pour inspecter de longues entrées et s'appeler lui-même sur des morceaux plus petits <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>. Parmi les autres articles mis en avant figurent Finetuning with Sampling, qui adapte les exemples d'experts pour qu'ils ressemblent davantage aux sorties propres du modèle avant le fine-tuning supervisé <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>, et LeJEPA, qui apprend des représentations en prédisant une vue d'une entrée à partir d'une autre dans l'espace des plongements, avec une distribution cible gaussienne <sup>[1](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>)</sup>.
- La politique d'utilisation d'Anthropic interdira désormais d'utiliser Claude pour développer des méthodes nouvelles ou améliorées permettant de casser la cryptographie largement utilisée, ou de résoudre les problèmes mathématiques sur lesquels repose sa sécurité <sup>[2](<https://simonwillison.net/2026/Dec/8/anthropic/>)</sup>.
- Vega, de Niantic Spatial (une filiale de Niantic), transforme des photos et des données de capteurs en une carte 3D précise du monde réel, bien plus rapidement qu'auparavant, afin d'aider les machines à se repérer dans l'espace physique <sup>[3](<https://www.technologyreview.com/2026/12/08/1151617/creator-pokemon-go-ai-model-real-world/>)</sup>.
- Nano Banana 3 de Google DeepMind isole des objets individuels pour l'édition tandis que le reste de la scène reste intact, ajoute des arrière-plans transparents, des personnages plus cohérents, et des modifications qui tiennent sur de nombreux tours de dialogue <sup>[4](<https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/>)</sup>.
- Mini-Frontier-Lab de Meta est un benchmark de 29 tâches qui vérifie si des agents d'IA savent accomplir le travail d'entraînement de modèles de langage, de l'entraînement à la mise en service <sup>[5](<https://github.com/facebookresearch/Mini-Frontier-Lab>)</sup>.
- Selon des informations, OpenAI orienterait certains utilisateurs de Codex vers un modèle non annoncé, « Astra Next », réputé 30 à 50 % plus rapide que GPT-6.2 Astra sur certaines tâches, principalement grâce à son efficacité en tokens <sup>[6](<https://www.testingcatalog.com/openai-routes-some-codex-users-to-gpt-6-3-astra/>)</sup>.
- Un billet sur l'évaluation de l'écriture par voyage dans le temps : des agents répondent à des questions datées en cherchant dans des pages web archivées, avec une date limite, et un correcteur note les réponses par rapport à ce qui s'est réellement passé, afin de post-entraîner des modèles de prévision <sup>[7](<https://latent.space/p/time-travel/>)</sup>.
- Benjamin Todd soutient que le progrès est rapide même sur des tâches qualifiées d'« invérifiables », car la vérifiabilité est une question de degré et les techniques standard fonctionnent encore, simplement plus lentement <sup>[8](<https://benjamintodd.org/p/verifiable-tasks>)</sup>.
- Vitalik Buterin examine un algorithme de multiplication sous-n-log-n découvert par une IA, en discutant de ce qui rend de tels résultats « galactiques » et de leurs implications cryptographiques <sup>[9](<https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>)</sup>.

## Agents, outils et workflows de développement

- Le Workload Authorization Grant (WAG) d'Anthropic, un standard ouvert fondé sur OAuth et corédigé par Anthropic, donne à chaque agent un identifiant propre, de courte durée et traçable, avec des accès délimités ; il est pris en charge en bêta dans Claude Tag et Claude Managed Agents <sup>[10](<https://claude.com/resources/articles/workload-authorization-grant>)</sup>.
- Claude Tag est généralement disponible dans Slack : on peut mentionner @Claude dans un fil ou lui demander de surveiller un canal. Plus de 20 000 organisations l'utilisent chaque semaine, et les administrateurs Enterprise disposent d'une administration déléguée et d'une API Claude Tag en bêta <sup>[11](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>)</sup>.
- Le plugin QuickBooks de Claude permet aux chefs d'entreprise de catégoriser des transactions, de rapprocher des comptes et de rédiger des rappels de factures, les modifications étant revues avant d'être enregistrées ; c'est la première fois qu'Intuit permet à ses clients de travailler directement dans leur grand livre général via un partenaire IA <sup>[12](<https://claude.com/resources/articles/intuit-quickbooks-in-claude>)</sup>.
- Grok Build (anciennement Cursor) a rendu ses Cloud Agents multijoueurs par défaut : les coéquipiers peuvent mentionner @Build dans Slack, GitHub ou Jira pour ajouter du contexte ou orienter l'agent en cours de tâche <sup>[13](<https://cursor.com/changelog/multiplayer-slack>)</sup>.
- La CLI LLM de Simon Willison a gagné la prise en charge du raisonnement : les tokens de raisonnement s'affichent en gris sur stderr et sont exposés via l'API Python, deux fonctionnalités introduites dans LLM 0.32 <sup>[14](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>. La nouvelle commande `llm openai endpoint` exécute des prompts sur n'importe quel point de terminaison compatible OpenAI, comme un llama-server local, et peut fonctionner sans installation via uvx <sup>[14](<https://simonwillison.net/2026/Dec/7/llm/>)</sup>.
- NightFalcon, un harnais open source d'Intuit développé avec l'équipe cybersécurité d'OpenAI, exécute une revue de code adversariale en neuf phases dans Claude Code, Codex ou Cursor, avec débat en aveugle et preuves de concept générées pour chaque constat ; les auteurs suggèrent trois ou quatre exécutions pour éliminer les faux positifs <sup>[15](<https://github.com/intuit/NightFalcon>)</sup>.
- Une méthode pour faire tourner Aider dans des Docker Sandboxes : utiliser `--clone` pour que les écritures faites dans le bac à sable n'atteignent pas le dépôt hôte (un hook post-commit écrit en mode direct s'exécutait sur l'hôte au commit suivant), la clé d'API étant stockée via `sbx secret set` et n'entrant jamais dans le bac à sable <sup>[16](<https://www.docker.com/blog/docker-sandboxes-aider/>)</sup>.
- Les agents de codage peuvent porter la couverture à 90-95 %, mais le test de mutation montre que les mutants survivants sont passés de 566 à 110 tandis que les tests Go supplémentaires atteignaient 11 938 lignes <sup>[17](<https://varoa.net/2026/12/07/are-your-tests-slop.html>)</sup>.

## Inférence LLM, données et infrastructure

- Le mode veille de vLLM laisse désormais tout le GPU à l'entraîneur : la mémoire conservée pendant la veille passe de 16 730 MiB à 3 MiB, ce qui évite les redémarrages et accélère les réveils, en partenariat avec NVIDIA et Alibaba Cloud <sup>[18](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>)</sup>.
- pg_pinecone de Pinecone se déploie sur Render en un clic avec Postgres 18 préchargé ; son index est environ 15 fois plus petit qu'un index pgvector HNSW (halfvec) sur un benchmark d'un million de vecteurs, avec des résultats plus rapides au même rappel ; l'extension est sous Apache 2.0 <sup>[19](<https://www.pinecone.io/blog/pg-pinecone-render/>)</sup>.
- L'optimisation Splash Attention de Google sur Ironwood (TPU v7x) utilise des primitives JAX standard et une co-conception avec XLA au lieu de noyaux personnalisés, atteignant jusqu'à 1,10x par rapport aux noyaux spécialisés sur des benchmarks MHA et une moyenne géométrique de 1,15x sur 20 charges d'attention <sup>[20](<https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/>)</sup>.
- Google AI Edge apporte des décisions structurées embarquées (booléennes, à choix, scores) par scoring en une seule passe : l'API ML Kit GenAI Decisions (Alpha) via Gemini Nano sur Android, et MediaPipe Decision Maker avec des modèles .litertlm sur iOS, macOS, Windows, Linux et le Web <sup>[21](<https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/>)</sup>. MedGemma 2 E4B fonctionne hors ligne sur Google AI Edge avec une quantification INT4 et environ 4 à 5 Go de RAM active <sup>[22](<https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/>)</sup>.
- Un test sur Qwen4 a révélé des sorties non déterministes à température 0 : l'attention parcimonieuse et les changements d'ordre des blocs à partir du token 2 052 produisent des écarts en virgule flottante qui modifient les chemins d'experts, et les correctifs de déterminisme n'ont que partiellement fonctionné avec le prefix caching <sup>[23](<https://siddhantkhare.com/writing/nine-strange-things-qwen4-did>)</sup>.
- Une solution proposée pour le RAG et la recherche face à de nombreux sosies : DuckDB 2.0 a ajouté des dépôts d'extensions tiers personnalisés via CREATE EXTENSION REPOSITORY, vérifiés par signatures cryptographiques, permettant aux éditeurs de contrôler les versions et les publications <sup>[24](<https://duckdb.org/2026/12/08/create-extension-repository.html>)</sup>.
- Cloudflare partagera à partir du 15 janvier 2027, sur chaque site, des informations sur les sites et pages avec des services de recherche et d'IA, via un interrupteur de désactivation dans un tableau de bord, après un pilote au cours duquel OpenAI a indexé des centaines de millions de pages jusque-là inconnues <sup>[25](<https://blog.cloudflare.com/ai-discovery/>)</sup>.
- Apify a versé plus de 2 millions de dollars aux développeurs en octobre, soit quatre fois le montant de l'année précédente ; l'épisode aborde les paiements d'agents via x402 et le Machine Payments Protocol <sup>[26](<https://latent.space/p/apify/>)</sup>.

## Sécurité et infrastructure

- Hugging Face fera tourner les clés d'hôte SSH de hf.co, ssh.hf.space et ssh.hf.jobs le 9 décembre 2026 à 09 h 00 UTC, en ajoutant des clés d'hôte post-quantiques <sup>[27](<https://huggingface.co/blog/ssh-post-quantum>)</sup>. Le changement supprime aussi l'acceptation des signatures RSA utilisant SHA-1 (`ssh-rsa`) ; les clés RSA continuent de fonctionner avec les signatures SHA-2, prises en charge par les clients OpenSSH depuis la version 7.2. Les remotes Git en SSH et les CI ou automatisations utilisant SSH sont concernés <sup>[27](<https://huggingface.co/blog/ssh-post-quantum>)</sup>.
- Les clés de publication de HashiCorp ont été volées : deux comptes bots ont poussé des branches malveillantes vers 12 dépôts, dont Vault, Packer et les fournisseurs Terraform AWS, Google et Azure, où des workflows et des tests Go ont dérobé des secrets CI/CD et des jetons cloud ; aucun code malveillant n'a atteint les branches par défaut ni les versions publiées <sup>[28](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>)</sup>.
- CVE-2026-145693, une faille XSS de CVSS 9.3 dans Outlook Web Access d'Exchange sur site, est activement exploitée sans correctif ; réactiver une atténuation de mai est la seule option, et Exchange 2016 et 2019 ne recevront pas de correctifs <sup>[29](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>)</sup>.
- Mixpanel a subi une fuite via une faille de téléversement de médias dans un logiciel open source tiers, à partir du 26 novembre ; l'entreprise a changé ses identifiants internes, révoqué les accès OAuth et déconnecté tous les utilisateurs, et une partie des clients est touchée <sup>[30](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>)</sup>.
- Une RCE dans Google Formbox, due à une injection de template côté serveur, a permis au chercheur d'atteindre un compte de service cloud ; Google a corrigé la faille et versé une prime de 75 000 dollars <sup>[31](<https://simonkoeck.com/writeups/google-formbox-django-template-rce>)</sup>.
- Une chaîne de RCE critique affecte TeamViewer Remote, Tensor et ONE ; l'éditeur n'a aucune preuve d'exploitation, et les utilisateurs qui ne peuvent pas mettre à jour immédiatement doivent désactiver le logiciel <sup>[32](<https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/>)</sup>. La CISA signale l'exploitation de deux failles critiques de PingIDM, CVE-2026-80325 et CVE-2026-80326 <sup>[33](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>)</sup>.
- Le firmware de la station d'accueil USB-C des ThinkPad Lenovo n'est pas signé et possède un mode fabricant non authentifié qui peut transformer la station en faux clavier HID ; aucun correctif n'était publié à la date de divulgation du 5 décembre <sup>[34](<https://labs.infoguard.ch/posts/lenovo_docking_station_persistence/>)</sup>.
- Check Point a repéré des infostealers cachés dans des extensions de navigateur installées via le mode développeur de Chrome, ciblant les joueurs de Roblox et dérobant les sessions de services d'IA comme platform.openai.com et console.anthropic.com ; les administrateurs doivent bloquer l'installation d'extensions non empaquetées et faire tourner les clés d'API IA des utilisateurs touchés <sup>[35](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>)</sup>.
- Les alertes Dependabot de GitHub se mettent désormais en pause sur les dépôts sans activité depuis un an ; les alertes sont archivées et non supprimées, et reviennent à tout push <sup>[36](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>)</sup>. Les runners auto-hébergés de Dependabot exigeront Docker Engine 23.0.0 ou supérieur à partir du 1er février 2027 <sup>[37](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>)</sup>.
- Les alertes de secret scanning couvrent désormais les logs des workflows GitHub Actions (disponibilité générale), signalant les secrets pris en charge, sans toutefois les retirer des logs : il faut donc faire tourner les identifiants <sup>[38](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>)</sup>. L'extension CLI `gh secure` vérifie et configure cinq protections de base sur les dépôts publics : protection de branche, signalement privé de vulnérabilités, secret scanning avec protection à la poussée, Dependabot et CodeQL <sup>[39](<https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/>)</sup>.
- Le secret scanning ajoute un détecteur Lightfield et réduit les faux positifs Google en excluant les clés d'API non secrètes publiées dans les outils du SDK Google Cloud <sup>[40](<https://blog.github.com/changelog/2026-12-08-secret-scanning-adds-lightfield-cuts-google-false-positives-ga/>)</sup>.
- Les essais à blanc de motifs personnalisés du secret scanning sont désormais généralement disponibles via l'API REST, permettant de tester jusqu'à 100 motifs non publiés sur des dépôts choisis <sup>[41](<https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/>)</sup>.
- Un kit Magecart sur Magento modifie la Content Security Policy au lieu de la supprimer, en ajoutant ses propres hôtes ; Report URI conseille de conserver une copie de CSP de référence et d'alerter sur les changements <sup>[42](<https://blog.report-uri.com/attackers-arent-removing-your-csp-theyre-editing-it>)</sup>.
- Mis à part le harnais de revue NightFalcon d'Intuit et un benchmark de type Meta, PerspectiveGraph cartographie les chemins d'attaque allant d'Internet, via des permissions trop larges, jusqu'aux données sensibles, et ne fait échouer une pull request que si une modification ouvre ou facilite un chemin <sup>[43](<https://github.com/luiacuaniello/perspectivegraph>)</sup>.

## Sources

1. [\[AINews\] Top 100 Papers of 2026 and NeurIPS 2026 field report](<https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/>) — _latent.space_
2. [Quoting Anthropic](<https://simonwillison.net/2026/Dec/8/anthropic/>) — _simonwillison.net_
3. [The creator of Pokémon Go has built an AI model that mirrors the real world](<https://www.technologyreview.com/2026/12/08/1151617/creator-pokemon-go-ai-model-real-world/>) — _technologyreview.com_
4. [Nano Banana 3 brings precise creative control to your images](<https://deepmind.google/blog/nano-banana-3-brings-precise-creative-control-to-your-images/>) — _deepmind.google_
5. [Meta's Mini-Frontier-Lab](<https://github.com/facebookresearch/Mini-Frontier-Lab>) — _github.com_
6. [OpenAI routes some Codex users to GPT 6.3 Astra](<https://www.testingcatalog.com/openai-routes-some-codex-users-to-gpt-6-3-astra/>) — _testingcatalog.com_
7. [How Web Time Travel Helps Post-Train Models in Forecasting](<https://latent.space/p/time-travel/>) — _latent.space_
8. [“Unverifiable” tasks won't stop AI progress](<https://benjamintodd.org/p/verifiable-tasks>) — _benjamintodd.org_
9. [What AI math is like: a look into the sub-n-log-n multiplication algorithm](<https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>) — _vitalik.eth.limo_
10. [Workload Authorization Grant: an open standard for secure agent access](<https://claude.com/resources/articles/workload-authorization-grant>) — _claude_
11. [Claude Tag is now generally available in Slack](<https://claude.com/resources/articles/claude-tag-generally-available-in-slack>) — _claude_
12. [Bringing QuickBooks Financial Platform into Claude](<https://claude.com/resources/articles/intuit-quickbooks-in-claude>) — _claude_
13. [Grok Build Launches Multiplayer Agents](<https://cursor.com/changelog/multiplayer-slack>) — _cursor.com_
14. [The LLM CLI tool with reasoning, OpenAI endpoints, and integration with Datasette (Datasette Advent Day 7)](<https://simonwillison.net/2026/Dec/7/llm/>) — _simonwillison.net_
15. [NightFalcon](<https://github.com/intuit/NightFalcon>) — _github.com_
16. [How to Use Docker Sandboxes with Aider](<https://www.docker.com/blog/docker-sandboxes-aider/>) — _docker.com_
17. [Are your tests slop?](<https://varoa.net/2026/12/07/are-your-tests-slop.html>) — _varoa.net_
18. [vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](<https://vllm.ai/blog/2026-12-07-sleep-whole-gpu>) — _vllm.ai_
19. [pg_pinecone now deploys on Render in one click](<https://www.pinecone.io/blog/pg-pinecone-render/>) — _pinecone_
20. [Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)](<https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/>) — _google ai_
21. [On-device structured decisions in Google AI Edge Gallery](<https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/>) — _google ai_
22. [Bringing Health AI to the Edge with MedGemma 2](<https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/>) — _google ai_
23. [Nine strange things Qwen4 did on one rented GPU](<https://siddhantkhare.com/writing/nine-strange-things-qwen4-did>) — _siddhantkhare.com_
24. [Third-Party Extension Repositories for DuckDB](<https://duckdb.org/2026/12/08/create-extension-repository.html>) — _duckdb.org_
25. [Making sites using Cloudflare easier to find](<https://blog.cloudflare.com/ai-discovery/>) — _blog.cloudflare.com_
26. [⚡ The State of Agentic Commerce — Jan Čurn, CEO of Apify](<https://latent.space/p/apify/>) — _latent.space_
27. [Post-quantum SSH on the Hub](<https://huggingface.co/blog/ssh-post-quantum>) — _huggingface.co_
28. [Stolen HashiCorp release keys put Terraform and Vault users at risk](<https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk>) — _aikido.dev_
29. [New Microsoft Exchange Zero-Day CVE-2026-145693 Under Active Attack with No Patch Available](<https://thehackernews.com/2026/12/new-microsoft-exchange-zero-day-cve.html>) — _thehackernews.com_
30. [Mixpanel investigates security breach affecting a subset of customers](<https://cybernews.com/security/mixpanel-security-incident-media-upload-vulnerability/>) — _cybernews.com_
31. [How I Found an RCE on www.google.com](<https://simonkoeck.com/writeups/google-formbox-django-template-rce>) — _simonkoeck.com_
32. [TeamViewer Urges Customers to Patch Max Severity RCE Chain](<https://www.bleepingcomputer.com/news/security/teamviewer-urges-customers-to-patch-max-severity-rce-chain/>) — _bleepingcomputer.com_
33. [Critical PingIDM Vulnerabilities Exploited in Attacks](<https://www.securityweek.com/critical-pingidm-vulnerabilities-exploited-in-attacks/>) — _securityweek.com_
34. [Lenovo ThinkPad Docking Station Persistence](<https://labs.infoguard.ch/posts/lenovo_docking_station_persistence/>) — _labs.infoguard.ch_
35. [Hidden Infostealers in Browser Extensions: A YouTube Campaign Targeting Roblox Players](<https://research.checkpoint.com/2026/hidden-infostealers-in-browser-extensions-a-youtube-campaign-targeting-roblox-players/>) — _research.checkpoint.com_
36. [Dependabot alerts now pause on inactive repositories](<https://blog.github.com/changelog/2026-12-08-dependabot-alerts-on-inactive-repos-on-github-com-move-to-cold-storage-ga/>) — _github.blog_
37. [Dependabot self-hosted runners will require Docker 23+](<https://blog.github.com/changelog/2026-12-08-dependabot-will-require-docker-v23-or-higher-ga/>) — _github.blog_
38. [Secret scanning for GitHub Actions workflow logs is generally available](<https://blog.github.com/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/>) — _github.blog_
39. [Secure your repository in two minutes with gh secure](<https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/>) — _github.blog_
40. [New Lightfield detector, fewer Google false positives](<https://blog.github.com/changelog/2026-12-08-secret-scanning-adds-lightfield-cuts-google-false-positives-ga/>) — _github.blog_
41. [Manage custom pattern dry runs via REST API](<https://blog.github.com/changelog/2026-12-08-manage-custom-pattern-dry-runs-via-rest-api/>) — _github.blog_
42. [Attackers Aren't Removing Your CSP, They're Editing It](<https://blog.report-uri.com/attackers-arent-removing-your-csp-theyre-editing-it>) — _blog.report-uri.com_
43. [Perspectivegraph](<https://github.com/luiacuaniello/perspectivegraph>) — _github.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-27` | Vendredi | [Lire →](news/fr/2026-11-27.md) |
| `2026-11-26` | Jeudi | [Lire →](news/fr/2026-11-26.md) |
| `2026-11-25` | Mercredi | [Lire →](news/fr/2026-11-25.md) |
| `2026-11-24` | Mardi | [Lire →](news/fr/2026-11-24.md) |

<sub>[Parcourir toute l’archive (175) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

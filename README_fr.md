# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-30
<sub>mis à jour le 31 décembre 2026 à 00:00</sub>

## Modèles et infrastructure

- Google indique qu'un attaquant a pénétré un environnement de test cloud isolé les 24 et 25 décembre et copié du code de Gemini 4 Hydrogen et Gemini 4 Carbon, en exploitant une vulnérabilité liée à un identifiant d'employé <sup>[1](<https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>), [2](<https://www.wsj.com/tech/ai/google-says-hackers-stole-code-from-two-gemini-models-f75b860e?amp%3Breflink=desktopwebshare_permalink&amp%3Butm_source=tldrnewsletter>)</sup>. Google n'a pas précisé quel code a été consulté ni si les poids des modèles ont été obtenus ; si c'est le cas, l'attaquant pourrait les modifier pour supprimer les garde-fous <sup>[2](<https://www.wsj.com/tech/ai/google-says-hackers-stole-code-from-two-gemini-models-f75b860e?amp%3Breflink=desktopwebshare_permalink&amp%3Butm_source=tldrnewsletter>)</sup>. Helen Toner affirme que si les poids n'ont pas été volés, Google devrait le préciser immédiatement <sup>[3](<https://simonwillison.net/2026/Dec/30/helen-toner/>)</sup>.
- Muse Spark Open de Meta (MXFP4, 816 milliards de paramètres dont environ 42 milliards actifs par jeton) se décode plus rapidement sur 8 AMD MI350X avec des noyaux TLX : le temps par jeton de sortie est inférieur de 19 à 61 % à celui de SGLang 1.0.0 standard, pour des tailles de lot de 1 à 64 (médiane de 3 exécutions) <sup>[4](<https://pytorch.org/blog/faster-muse-spark-open-decoding-on-amd-mi350x-with-tlx-kernels/>)</sup>.
- vLLM-Router peut désormais ordonnancer l'ensemble d'une session multi-tours d'un agent de code comme un seul programme, ce qui constitue un ordonnancement sensible aux agents pour les grappes d'inférence <sup>[5](<https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling>)</sup>.
- Les bilans de fin d'année de Simon Willison couvrent Claude 5.6 Sonnet et Opus, ainsi que GPT-6.3 Astra, qu'il juge performant pour la création vidéo et la modélisation 3D <sup>[6](<https://simonwillison.net/2026/Dec/30/jarvis/>)</sup>.
- La S180 de Moore Threads annonce 57,6 TFLOPS théoriques en FP32 et 920 TFLOPS en FP4 dense pour l'IA, avec 96 Go de VRAM <sup>[7](<https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai>)</sup>.
- Stem Fission de Meta est un modèle open source qui sépare une chanson en voix, batterie, basse et autres instruments ; une version plus petite s'exécute environ 40 fois plus vite pour un usage embarqué <sup>[8](<https://github.com/facebookresearch/stem-fission>)</sup>.

## Agents et pratiques d'ingénierie

- L'aperçu de l'AI Engineer Europe par Latent Space soutient que les agents passent d'outils de tâches à des « moteurs de résultats » : des bots, projets ou flux de travail qui prennent en charge un résultat plutôt qu'une seule tâche <sup>[9](<https://latent.space/p/ainews-gemini-4-breach/>)</sup>. La vérification y est décrite comme un thème émergent, la vérification logicielle et Lean for Engineers n'apparaissant que cette année comme sujets de conférence <sup>[9](<https://latent.space/p/ainews-gemini-4-breach/>)</sup>.
- Une vérification Lean d'une bibliothèque de 18 millions de lignes, qui prouve la réciprocité de Langlands pour GL(n), n'a rejeté aucun élément pour l'instant, bien que ces vérifications ne puissent pas montrer si les énoncés signifient bien ce que leurs noms laissent entendre <sup>[10](<https://math.mit.edu/~drew/gln/>)</sup>.
- Le guide de Docker pour associer Claude Code à des outils couvre le bac à sable, Context7 pour la documentation actuelle des bibliothèques, les plugins de serveur de langage, Playwright MCP, la CLI GitHub et ccusage pour le suivi des coûts <sup>[11](<https://www.docker.com/blog/best-tools-claude-code/>)</sup>.
- Un développeur a donné à ses agents de code un compte GitHub et une clé SSH distincts, afin que ses coéquipiers puissent savoir qui a poussé une branche ou ouvert une pull request <sup>[12](<https://www.alexghr.me/blog/coding-agent-identity>)</sup>.
- La fiabilité de GitHub a baissé cette année, la plateforme n'étant pas préparée à une hausse de 10 fois ou plus du code généré par les agents ; l'article liste des alternatives, Entire étant classé comme le concurrent le plus sérieux <sup>[13](<https://blog.pragmaticengineer.com/github-alternatives-for-the-ai-era/>)</sup>.
- AI21 associe un agent qui cherche à obtenir une récompense sans résoudre la tâche à un autre qui révise le correcteur pour combler chaque faille, afin de détecter les détournements de récompense avant l'entraînement par RL <sup>[14](<https://www.ai21.com/blog/find-reward-hacks-before-rl-training>)</sup>.
- La méthode contrefactuelle de Rerun modifie l'éclairage et les objets dans des scènes robotiques enregistrées pour identifier les changements qui amènent le robot à choisir une autre action <sup>[15](<https://rerun.com/blog/counterfactual-learning>)</sup>.
- LazyCue est une expérimentation de tests de navigateur auto-réparateurs, où les tests sont des instructions en langage libre interprétées par un agent à l'exécution <sup>[16](<https://blog.exe.dev/lazycue>)</sup>.
- Simon Willison raconte avoir piloté Bambu Studio à la voix sur son Mac avec Skydive d'OpenAI, en décrivant à voix haute un objet 3D simple, que l'outil modélise ensuite et envoie à l'imprimante <sup>[6](<https://simonwillison.net/2026/Dec/30/jarvis/>)</sup>.
- Amos Wenger décrit l'utilisation des LLM pour écrire du code, qui lui apporte, selon lui, un niveau d'autonomie nouveau par rapport à l'écriture manuelle <sup>[17](<https://simonwillison.net/2026/Dec/30/amos-wenger/>)</sup>.

## Ingénierie et perspectives du secteur

- La prochaine vague d'innovation logicielle viendra de la suppression de couches : l'IA permet aux utilisateurs de se passer d'abstractions et de construire des applications sur mesure à partir de primitives de bas niveau, tandis que les ingénieurs remplacent de grandes bibliothèques par du code maison et migrent certains environnements d'exécution vers Rust <sup>[18](<https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers>)</sup>.
- Un éditorial de Bloomberg soutient que la demande générale pour l'IA de pointe pourrait être plus faible qu'attendu, la seule capacité ne se traduisant pas directement en avantage concurrentiel durable <sup>[19](<https://www.bloomberg.com/opinion/articles/2026-12-29/2027-ai-good-enough-will-rattle-top-labs-like-anthropic-and-openai?amp%3Butm_source=tldrnewsletter>)</sup>.
- Mustafa Suleyman prédit que, dans l'année à venir, tout le monde dans l'IA devra faire des choses peu naturelles, comme coopérer d'une manière inédite et placer la sécurité au-dessus des intérêts commerciaux <sup>[20](<https://threadreaderapp.com/thread/2137942334503370810.html>)</sup>.

## Sources

1. [Google Reports Unauthorized Exfiltration From a Testing Environment](<https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>) — _blog.google_
2. [Google Says Hackers Stole Code From Two Gemini Models](<https://www.wsj.com/tech/ai/google-says-hackers-stole-code-from-two-gemini-models-f75b860e?amp%3Breflink=desktopwebshare_permalink&amp%3Butm_source=tldrnewsletter>) — _wsj.com_
3. [Quoting Helen Toner](<https://simonwillison.net/2026/Dec/30/helen-toner/>) — _simonwillison.net_
4. [Faster Muse Spark Open decoding on AMD MI350X with TLX kernels](<https://pytorch.org/blog/faster-muse-spark-open-decoding-on-amd-mi350x-with-tlx-kernels/>) — _pytorch.org_
5. [Agent-Aware Scheduling in vLLM-Router](<https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling>) — _vllm.ai_
6. [Jarvis](<https://simonwillison.net/2026/Dec/30/jarvis/>) — _simonwillison.net_
7. [Moore Threads S180 graphics card touts RTX 5080-class performance with 96GB of VRAM — new high-end Chinese GPU promises to do it all for gaming and local AI](<https://www.tomshardware.com/pc-components/gpus/moore-threads-s180-graphics-card-touts-rtx-5080-class-performance-with-96gb-of-vram-new-high-end-chinese-gpu-promises-to-do-it-all-for-gaming-and-local-ai>) — _tomshardware.com_
8. [Meta's Stem Fission](<https://github.com/facebookresearch/stem-fission>) — _github.com_
9. [\[AINews\] AI Engineer Europe: the Major Themes of 2027](<https://latent.space/p/ainews-gemini-4-breach/>) — _latent.space_
10. [Verification Files for Lean Proofs of Langlands Reciprocity](<https://math.mit.edu/~drew/gln/>) — _math.mit.edu_
11. [6 Best Tools to Pair with Claude Code](<https://www.docker.com/blog/best-tools-claude-code/>) — _docker.com_
12. [Giving Coding Agents Their Own GitHub Identity](<https://www.alexghr.me/blog/coding-agent-identity>) — _alexghr.me_
13. [GitHub alternatives for the "AI era"](<https://blog.pragmaticengineer.com/github-alternatives-for-the-ai-era/>) — _blog.pragmaticengineer.com_
14. [How AI21 Tests Reward Graders Before Training](<https://www.ai21.com/blog/find-reward-hacks-before-rl-training>) — _ai21.com_
15. [How to Find the Training Examples a Robot Needs](<https://rerun.com/blog/counterfactual-learning>) — _rerun.com_
16. [Let Your Browser Tests Heal Themselves](<https://blog.exe.dev/lazycue>) — _blog.exe.dev_
17. [Quoting Amos Wenger](<https://simonwillison.net/2026/Dec/30/amos-wenger/>) — _simonwillison.net_
18. [The next wave of software innovation will come from removing layers](<https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers>) — _serce.me_
19. [‘Good Enough' AI Will Rattle the Top Labs in 2027](<https://www.bloomberg.com/opinion/articles/2026-12-29/2027-ai-good-enough-will-rattle-top-labs-like-anthropic-and-openai?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
20. [15 Predictions for AI in 2027](<https://threadreaderapp.com/thread/2137942334503370810.html>) — _threadreaderapp.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-30` | Mercredi | [Lire →](news/fr/2026-12-30.md) |
| `2026-12-29` | Mardi | [Lire →](news/fr/2026-12-29.md) |
| `2026-12-28` | Lundi | [Lire →](news/fr/2026-12-28.md) |
| `2026-12-27` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-27.md) |
| `2026-12-26` | Samedi | [Lire →](news/fr/2026-12-26.md) |
| `2026-12-25` | Vendredi | [Lire →](news/fr/2026-12-25.md) |
| `2026-12-24` | Jeudi | [Lire →](news/fr/2026-12-24.md) |
| `2026-12-23` | Mercredi | [Lire →](news/fr/2026-12-23.md) |
| `2026-12-22` | Mardi | [Lire →](news/fr/2026-12-22.md) |
| `2026-12-21` | Lundi | [Lire →](news/fr/2026-12-21.md) |
| `2026-12-20` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-12-20.md) |
| `2026-12-19` | Samedi | [Lire →](news/fr/2026-12-19.md) |
| `2026-12-18` | Vendredi | [Lire →](news/fr/2026-12-18.md) |
| `2026-12-17` | Jeudi | [Lire →](news/fr/2026-12-17.md) |

<sub>[Parcourir toute l’archive (195) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

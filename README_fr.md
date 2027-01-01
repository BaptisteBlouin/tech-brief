# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-31
<sub>mis à jour le 1 janvier 2027 à 00:01</sub>

## Modèles d'IA, capacités et benchmarks

- Alibaba livre Qwen Image 3.5, qui se classe au troisième rang des meilleurs modèles d'image derrière OpenAI et MAI, ainsi que Qwen Audio 4, qui se positionne comme le meilleur modèle de synthèse vocale au monde devant Mistral Voxtral, Fish Audio et ElevenLabs v4 <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- Alibaba publie Qwen Image 3.5 et Qwen Audio 4 sans poids ouverts par défaut et ne fournit aucun détail sur l'entraînement <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- Le nouveau modèle d'image d'Alibaba peut combiner des personnes, des produits, des arrière-plans et des styles provenant de jusqu'à 10 images de référence en une seule requête, et permet aux utilisateurs de modifier une image plus de 100 fois tout en maintenant la cohérence des zones non touchées <sup>[2](<https://www.qwencloud.com/models/qwen-image-3.5>)</sup>.
- Le modèle vocal Qwen Audio 4 Live d'Alibaba permet aux utilisateurs d'interrompre une réponse pour modifier une requête ou ajouter des instructions, en utilisant les pauses, l'intonation et le contexte conversationnel pour distinguer une interruption d'une hésitation ou d'un accusé de réception rapide <sup>[3](<https://www.qwencloud.com/models/qwen-audio-4-live>)</sup>.
- Grok 5 dépasse tous les modèles de pointe publiés publiquement sur certains benchmarks réels de Tesla et SpaceX, avec une version bêta désormais ouverte à certains utilisateurs pour recueillir leurs commentaires <sup>[4](<https://threadreaderapp.com/thread/2138440381725319215.html>)</sup>.
- Anthropic, OpenAI et Google se situent sur la frontière de Pareto de l'intelligence par rapport au temps par tâche, GPT-6 Luna étant noté comme le plus rapide <sup>[5](<https://threadreaderapp.com/thread/2138440325429616781.html>)</sup>.

## Infrastructure d'IA, matériel et sécurité d'entreprise

- Le responsable des puces d'OpenAI envisage de passer au tout vertical avec des puces internes Jalapeño conçues autour d'une mémoire à large bande passante pour réduire les coûts d'inférence et augmenter les marges, soutenues par des connexions optiques plus rapides et plus économes en énergie dans les nouvelles constructions de centres de données <sup>[6](<https://www.semafor.com/article/12/30/2026/openais-chip-guru-considers-going-full-vertical>)</sup>.
- SpaceX et Anthropic ont réglé un litige concernant l'accès aux modèles d'IA après qu'Anthropic s'est plaint que des ingénieurs de SpaceX avaient utilisé secrètement Claude pour améliorer Grok pendant plus d'un an <sup>[7](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>), [8](<https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation>)</sup>. Elon Musk a déclaré que le nombre d'exemples de code utilisés pour l'entraînement était microscopique et insignifiant, et a confirmé que l'accès de SpaceX avait été rétabli <sup>[7](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>)</sup>.
- Anthropic a réaffecté du personnel chargé des capacités pour faire de la sécurité sa priorité absolue en janvier et soutient une législation liant la R&D en IA en matière de calcul à des normes de sécurité claires <sup>[9](<https://threadreaderapp.com/thread/2138418069097906601.html>)</sup>.
- La NSA a confirmé des faiblesses mathématiques dans DSA, a déprécié les groupes Diffie-Hellman, la cryptographie basée sur les couplages de courbes elliptiques, ainsi que les courbes elliptiques sur corps premier autres que P-384 et P-521, et recommande une atténuation immédiate pour les algorithmes les plus vulnérables <sup>[10](<https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/>)</sup>.

## RAG, agents et robotique

- Le modèle vision-langage ouvert d'Ant Group, LLaDA3.0-Air-Preview, génère plusieurs jetons en parallèle et les vérifie en un seul passage sans modèle de génération distinct, fonctionnant 3.27 fois plus vite sur des tâches générales que la génération d'un jeton à la fois <sup>[11](<https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview>)</sup>.
- L'évaluation par apprentissage heuristique utilise une boucle fixe où un modèle écrit un programme, l'exécute, lit le résultat et le révise, classant les modèles selon les programmes qu'ils produisent sous des tâches et des budgets fixes <sup>[12](<https://www.wangxisen.com/blogs/hl-for-llm-eval>)</sup>.
- Une équipe de robotique a déployé un robot qui a plié 850 serviettes en un jour avec un taux de réussite de 99.4 pour cent et sans intervention humaine, fonctionnant à environ 60 pour cent de la vitesse humaine <sup>[13](<https://itcanthink.substack.com/p/is-robot-learning-over>)</sup>.
- Xiaomi a indiqué que des robots exécutant son modèle XR-2 ont plié de manière autonome 3 294 boîtes lors d'un test en usine de 20 heures, et ont suivi des instructions en langage naturel pour plus de 200 tâches dans des environnements non familiers sans entraînement supplémentaire <sup>[14](<https://github.com/XiaomiRobotics/Xiaomi-Robotics-2>)</sup>.

## Génie logiciel et outils de développement

- Des développeurs inspectant les versions macOS récentes de Claude Desktop (versions 20.3155.2 et 20.10192.1) ont identifié un fingerprinting d'appareil supplémentaire suite au retrait préalable d'Umber Finch <sup>[1](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>)</sup>.
- L'exécution de plusieurs agents de code en parallèle sur 132 espaces de travail Git a consommé 82 Go d'espace disque et n'a laissé que 115 Mo libres dans un dépôt de test <sup>[15](<https://discuss.huggingface.co/t/ten-coding-agents-one-repo-what-breaks-first/194935>)</sup>.
- La compétence d'IA Wet Pixels permet aux agents de générer des jeux en pixel art dans Godot ou d'autres moteurs <sup>[16](<https://github.com/DeadInternetStudios/wet-pixels>)</sup>.
- Ladybird a publié une version native pour Windows qui utilise le même moteur que les versions macOS et Linux tout en s'intégrant aux services Windows tels que la correction orthographique et les contrôles multimédias <sup>[17](<https://ladybird.org/posts/windows-alpha/>)</sup>.
- Le kit de graphiques pour terminal (tgk) fournit des graphiques interactifs et animés haute performance directement à l'intérieur du terminal <sup>[18](<https://github.com/terminal-graphics/tgk>)</sup>.

## Sources

1. [\[AINews\] Alibaba ships the #3 Image model (and the #1 TTS model): Qwen Image 3.5 and Qwen Audio 4... but no longer open](<https://latent.space/p/ainews-alibaba-ships-the-3-image-model-and-the-1-tts-model-qwen-image-3-5-and-qwen-audio-4-but-no-lo/>) — _latent.space_
2. [Qwen-Image-3.5 Takes 10 Reference Images](<https://www.qwencloud.com/models/qwen-image-3.5>) — _qwencloud.com_
3. [Qwen-Audio-4-Live Listens While It Speaks](<https://www.qwencloud.com/models/qwen-audio-4-live>) — _qwencloud.com_
4. [Grok 5](<https://threadreaderapp.com/thread/2138440381725319215.html>) — _threadreaderapp.com_
5. [Almost every model on the Intelligence vs Time per Task frontier was released in the last month](<https://threadreaderapp.com/thread/2138440325429616781.html>) — _threadreaderapp.com_
6. [OpenAI's chip guru considers going ‘full vertical'](<https://www.semafor.com/article/12/30/2026/openais-chip-guru-considers-going-full-vertical>) — _semafor.com_
7. [Musk Says SpaceX's Anthropic Access Restored After Dispute](<https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
8. [Musk Disputes Report on Grok's Use of Claude](<https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation>) — _thenextweb.com_
9. [Anthropic is making security its top priority in the new year](<https://threadreaderapp.com/thread/2138418069097906601.html>) — _threadreaderapp.com_
10. [NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography](<https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/>) — _bleepingcomputer.com_
11. [Ant's LLaDA Drafts Tokens in Parallel](<https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview>) — _huggingface.co_
12. [Heuristic Learning as LLM Evaluation](<https://www.wangxisen.com/blogs/hl-for-llm-eval>) — _wangxisen.com_
13. [What's Left for Robot Learning?](<https://itcanthink.substack.com/p/is-robot-learning-over>) — _itcanthink.substack.com_
14. [Xiaomi's Robots Fold 3,294 Boxes](<https://github.com/XiaomiRobotics/Xiaomi-Robotics-2>) — _github.com_
15. [Ten Coding Agents, One Repo](<https://discuss.huggingface.co/t/ten-coding-agents-one-repo-what-breaks-first/194935>) — _discuss.huggingface.co_
16. [Wet Pixels](<https://github.com/DeadInternetStudios/wet-pixels>) — _github.com_
17. [Ladybird is now available for Windows](<https://ladybird.org/posts/windows-alpha/>) — _ladybird.org_
18. [tgk: Terminal Graphics Kit](<https://github.com/terminal-graphics/tgk>) — _github.com_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2026-12-31` | Jeudi | [Lire →](news/fr/2026-12-31.md) |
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

<sub>[Parcourir toute l’archive (196) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

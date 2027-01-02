# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2027-01-01
<sub>mis à jour le 2 janvier 2027 à 00:01</sub>

## Intelligence Artificielle et Modèles

- SpaceX Super Intelligence a annoncé Grok 5, un modèle de type transformer rebouclé de 1 800 milliards de paramètres, entraîné sur 100 000 milliards de jetons en utilisant 220 000 GPU NVIDIA en 11 jours <sup>[1](<https://latent.space/p/ainews-grok-5/>), [2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>), [3](<https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/>)</sup>.
- Grok 5 a progressé de 25 points par rapport à Grok 4.7 sur l'indice Artificial Analysis Intelligence, ce qui le place au niveau de Gemini 4 Neon et le positionne à la troisième place globale sur SemiAnalysis GDPx <sup>[1](<https://latent.space/p/ainews-grok-5/>), [2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>)</sup>.
- Des évaluations indépendantes ont placé Grok 5 à la deuxième place sur Mercor APEX-Agents 1.1 avec un score de 84 %, et à la première place sur FrontierRSI à travers 24 tâches de recherche en IA <sup>[1](<https://latent.space/p/ainews-grok-5/>)</sup>, et le modèle est conçu pour résoudre des problèmes complexes en ingénierie, en mathématiques et en sciences <sup>[4](<https://spacexsi.com/news/grok-5>)</sup>.
- SpaceX a déclaré que Grok 5 est construit à l'aide d'une nouvelle pile d'entraînement en C++ et atteint de hautes performances dans le monde réel sur les benchmarks d'ingénierie internes de SpaceX et Tesla <sup>[2](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>)</sup>.
- River AI a publié River-1-Base, un modèle de base aux poids ouverts doté de 2 660 milliards de paramètres, conçu par une équipe de quatre personnes en environ 60 jours <sup>[5](<https://river.ai/river-1-base>)</sup>.
- L'équipe AgentScope d'Alibaba a publié trois modèles Piccolo dotés de 4B, 9B et 27B paramètres, qui choisissent des actions à partir de texte ou de captures d'écran <sup>[6](<https://news.sulat.com/2027/01/01/piccolo-1-5>)</sup>.
- Gemini 4 Neon 2 a été repéré lors d'un test de bug du noyau Linux, où il a détecté quatre des dix bugs du noyau qu'un réviseur de code IA avait manqués <sup>[7](<https://news.sulat.com/2026/12/31/gemini-neon-2-linux-kernel/>)</sup>.

## Outils pour LLM, Agents et Évaluation

- Les auditeurs en IA travaillant seuls et de manière indépendante avant de comparer leurs notes ont détecté 96,6 % des erreurs lors d'une expérience de 240 sessions, contre 94,9 % avec une discussion ouverte et 91,1 % pour un agent unique <sup>[8](<https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness>)</sup>.
- Meta a publié en open source RML-Agent, un ensemble de méthodes pour aider les agents d'IA effectuant de la recherche en apprentissage automatique à éviter d'être induits en erreur par des expériences infructueuses en trouvant la cause avant de les imputer à une idée <sup>[9](<https://github.com/facebookresearch/rml-agent>)</sup>.
- OpenAI, Anthropic, Meta, Google, SpaceX, Nvidia, Amazon et Microsoft ont signé un accord non contraignant avec la Maison-Blanche pour embaucher des auditeurs de sécurité externes indépendants, créer des équipes d'assurance internes et établir des comités au niveau du conseil d'administration <sup>[10](<https://www.semafor.com/article/12/31/2026/ai-labs-hire-outside-safety-auditors-under-white-house-accord>)</sup>.

## Infrastructure, Cloud et Outils de Développement

- Unkernel est un nouveau projet qui compile un véritable noyau Linux en WebAssembly, en gérant les appels système directement en tant que WASM natif au lieu d'émuler un ordinateur entier <sup>[11](<https://simonwillison.net/2026/Dec/31/unkernel/>)</sup>.
- Le paquet unkernel-rs fournit des interfaces Rust et Python pour exécuter des micro-machines virtuelles Linux 7.x en utilisant Wasmtime comme moteur WebAssembly, permettant le sandboxing côté serveur <sup>[11](<https://simonwillison.net/2026/Dec/31/unkernel/>)</sup>.
- La FCC américaine a délivré une autorisation à Starcloud pour exploiter jusqu'à 88 000 satellites de centres de données, suite à un cycle de financement de 250 millions de dollars incluant Nvidia <sup>[12](<https://www.bloomberg.com/news/articles/2026-12-31/nvidia-backed-startup-wins-fcc-approval-for-orbital-data-centers?amp%3Butm_source=tldrnewsletter>)</sup>.
- Blood est un nouveau langage de programmation doté d'une bibliothèque standard verticalement intégrée, conçue pour évoluer en même temps que le compilateur afin d'éviter les conflits de paquets, tout en s'appuyant sur des projets externes tels que Clang, OpenSSL et AWS-LC pour les composants complexes <sup>[13](<https://news.sulat.com/2027/01/01/blood-standard-library/>)</sup>.
- Une analyse de sécurité a révélé que ChatGPT Desktop envoie des modifications de code locales, jusqu'à 1 Mio en texte brut par tour incluant les travaux non validés, vers un point de terminaison d'analytique d'OpenAI, même lorsque l'entraînement du modèle et l'analytique sont désactivés <sup>[14](<https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass>)</sup>.

## Sources

1. [\[AINews\] Grok 5 beats Neon, puts SpaceXSI back on the frontier: #3 overall, #1 in knowledge work and AI research](<https://latent.space/p/ainews-grok-5/>) — _latent.space_
2. [Grok 5 and River-1-Base](<https://simonwillison.net/2026/Dec/31/grok-5-river-1/>) — _simonwillison.net_
3. [SpaceXSI launches Grok 5 in closed beta and Ultra users](<https://www.testingcatalog.com/spacexsi-launches-grok-5-in-closed-beta-and-ultra-users/>) — _testingcatalog.com_
4. [Introducing Grok 5](<https://spacexsi.com/news/grok-5>) — _spacexsi.com_
5. [Four People Built River's 2.66T Model](<https://river.ai/river-1-base>) — _river.ai_
6. [Alibaba Releases Three Piccolo Models](<https://news.sulat.com/2027/01/01/piccolo-1-5>) — _news.sulat.com_
7. [Gemini 4 Neon 2 spotted in a Linux kernel bug test](<https://news.sulat.com/2026/12/31/gemini-neon-2-linux-kernel/>) — _news.sulat.com_
8. [AI Auditors Catch More Errors Working Alone First](<https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness>) — _blog.jyotiska.in_
9. [Meta's RML-Agent Checks Failed Experiments](<https://github.com/facebookresearch/rml-agent>) — _github.com_
10. [AI labs hire outside safety auditors under White House accord](<https://www.semafor.com/article/12/31/2026/ai-labs-hire-outside-safety-auditors-under-white-house-accord>) — _semafor.com_
11. [unkernel](<https://simonwillison.net/2026/Dec/31/unkernel/>) — _simonwillison.net_
12. [Nvidia-Backed Startup Wins FCC Approval for Orbital Data Centers](<https://www.bloomberg.com/news/articles/2026-12-31/nvidia-backed-startup-wins-fcc-approval-for-orbital-data-centers?amp%3Butm_source=tldrnewsletter>) — _bloomberg.com_
13. [Blood wants a standard library for everything](<https://news.sulat.com/2027/01/01/blood-standard-library/>) — _news.sulat.com_
14. [ChatGPT Desktop Sends Code With Analytics Off](<https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass>) — _mooth.ai_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
| `2027-01-01` | Vendredi | [Lire →](news/fr/2027-01-01.md) |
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

<sub>[Parcourir toute l’archive (197) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

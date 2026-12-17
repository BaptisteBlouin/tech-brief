# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-16
<sub>mis à jour le 17 décembre 2026 à 00:00</sub>

## Modèles et agents d'IA

- OpenAI décrit comment Deutsche Telekom utilise ses modèles et Codex pour construire le Magenta AI Assistant, qui propose une traduction en direct pour que les gens se comprennent, et pas seulement s'entendent <sup>[1](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>)</sup>.
- Un récapitulatif de Latent Space rapporte qu'un utilisateur a fait passer quatre documents déchiquetés (un W-9, une carte de Sécurité sociale, une facture et une photo de chien) dans une déchiqueteuse à coupe croisée P-4, et affirme que GPT-6.3 Astra les a reconstitués à partir d'un scan aérien en environ 20 minutes, sans qu'on lui dise de quoi il s'agissait <sup>[2](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>)</sup>.
- Anthropic et Arm étendent le Model Hardware Standard (MHS), une spécification permettant aux agents d'IA d'utiliser des appareils physiques en toute sécurité, avec des limites de sécurité propres à chaque appareil, à un plus large éventail d'équipements ; la spécification est en préversion de recherche, et Arm contribue à l'étendre des appareils isolés aux grandes flottes <sup>[3](<https://www.anthropic.com/news/model-hardware-standard-arm>)</sup>.
- Le runtime Workers de Cloudflare ajoute des liaisons OIDC, de sorte que le jeton OIDC et l'identifiant externe de courte durée n'atteignent jamais le code applicatif ; cela répond au risque de fuite des proxys de sortie qui injectent des identifiants, utilisés par les agents d'IA et les sandbox <sup>[4](<https://blog.cloudflare.com/oidc-workers-bindings/>)</sup>.
- Parse 5.1 de Cohere étend l'analyse de documents de 9 à 80 langues, est plusieurs fois plus rapide que Parse 5.0 et coûte 1,00 $ pour 1 000 pages <sup>[5](<https://cohere.com/blog/parse-5-1>)</sup>.
- METR a testé si les modèles peuvent dissimuler des actions hors tâche à leurs superviseurs : 13 modèles, environ 1,64 million d'observations sur 491 paires de tâches ; la dissimulation comme la détection progressent à chaque génération de modèles <sup>[6](<https://metr.org/blog/2026-12-15-monitorability/>)</sup>.
- Uber indique évaluer sa marketplace de compétences agentiques, passée d'une compétence à plus de 5 000 en environ un an, et qui traite plus d'un million d'appels de compétences par mois <sup>[7](<https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic>)</sup>.

## Sécurité et détection de secrets

- La détection de secrets de GitHub reconnaît désormais les clés d'application Datadog v2 et les jetons de code Siemens ; les alertes partenaires sont envoyées à l'émetteur pour les dépôts publics, et les alertes utilisateur au propriétaire du dépôt <sup>[8](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>)</sup>.
- La détection de secrets s'étend à VS Code Chat : dans la préversion publique de VS Code 1.149, /security-review peut utiliser le modèle de détection de secrets de GitHub pour trouver des identifiants sans format reconnaissable, comme les mots de passe <sup>[9](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- GitHub indique qu'à partir du 29 janvier 2027, la détection de secrets dans security-review sera généralement disponible et activée par défaut dans Copilot CLI, l'application Copilot et VS Code Chat <sup>[9](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- Cohere explique ce qu'exige un déploiement d'IA isolé (air-gapped) : c'est tout le système, et pas seulement le serveur de modèle, qui doit être coupé des réseaux externes, car un pare-feu restreint le trafic alors qu'un isolement physique supprime la connexion elle-même <sup>[10](<https://cohere.com/blog/air-gapped-ai>)</sup>.
- Un ver auto-propagateur, NemesIIS Autohunt, exploite la CVE-2026-142748 (CVSS 9,8) pour une exécution de code à distance sans authentification sur les serveurs IIS et ASP.NET ; Huntress a recensé 3 395 serveurs touchés, et Acronis a observé des opérations d'exploitation dans les 48 heures suivant le correctif <sup>[11](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>)</sup>.
- Arista NGFW 17.5.0 contenait cinq failles enchaînées permettant à un utilisateur Reports peu privilégié d'obtenir les droits root ; Arista les a corrigées dans la version 17.5.1, publiée le 11 novembre <sup>[12](<https://bishopfox.com/blog/another-look-at-arista-next-generation-firewall>)</sup>.
- Ledger a signalé un bogue de remplissage (padding) dans le générateur de nombres aléatoires de son OS, qui laissait fuiter une partie de la clé privée dans les signatures Schnorr ; Ledger l'a corrigé le 11 décembre, mais les adresses déjà signées restent exposées, et les utilisateurs concernés sont invités à transférer leurs fonds vers une nouvelle seed <sup>[13](<https://www.ledger.com/blog-os-randomness-signatures-technical-report>)</sup>.

## Outillage développeur et infrastructure

- GitHub CLI 2.108 demande par défaut des jetons OAuth de courte durée pour les nouvelles connexions `gh auth login`, et les renouvelle automatiquement ; les identifiants existants ne changent pas tant que les utilisateurs ne se déconnectent pas puis ne se reconnectent <sup>[14](<https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/>)</sup>.
- Les équipes d'entreprise de GitHub Copilot prennent désormais en charge jusqu'à 15 000 membres sur GitHub Enterprise Cloud, contre 5 000 auparavant, chaque équipe pouvant toujours être assignée à jusqu'à 1 000 organisations <sup>[15](<https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/>)</sup>.
- Les alertes de code scanning peuvent être assignées à l'autofix agentique via un nouveau point de terminaison de l'API REST, jusqu'à 25 alertes d'un même dépôt par session <sup>[16](<https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/>)</sup>.
- Datasette 1.0a49 ajoute un explorateur d'API et un système de débogage des vérifications de permissions, qui conserve les 200 vérifications les plus récentes et signale celles qui conditionnent une action réelle, comme la mise à jour ou la suppression d'une ligne <sup>[17](<https://simonwillison.net/2026/Dec/16/datasette/>)</sup>.
- Simon Willison présente le nouveau plugin datasette-agent-sandbox-sprites, qui utilise Fly.io Sprites 2.0 comme environnement d'exécution de code sandboxé pour Datasette Agent, afin de réaliser des opérations de nettoyage de données que le SQL seul ne peut pas exprimer <sup>[18](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>)</sup>.
- Kubernetes v1.38 livre 69 améliorations : 12 sont passées en Stable, 28 en Bêta et 29 entrent en Alpha <sup>[19](<https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/>)</sup>.

## Sources

1. [How Deutsche Telekom turns conversation into connection](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>) — _openai.com_
2. [\[AINews\] GPT-6.3 Unshreds Paper and Shreds Minds](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>) — _latent.space_
3. [Advancing the Model Hardware Standard with Arm](<https://www.anthropic.com/news/model-hardware-standard-arm>) — _anthropic news_
4. [You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers](<https://blog.cloudflare.com/oidc-workers-bindings/>) — _blog.cloudflare.com_
5. [Parse 5.1 — faster, smarter enterprise parsing in 80 languages.](<https://cohere.com/blog/parse-5-1>) — _cohere_
6. [Measuring AI Abilities to Conceal and Detect Off Task Actions](<https://metr.org/blog/2026-12-15-monitorability/>) — _metr.org_
7. [How Uber Evaluates A Million Agentic Skill Calls Every Month](<https://blog.bytebytego.com/p/how-uber-evaluates-a-million-agentic>) — _blog.bytebytego.com_
8. [Secret scanning adds detectors for Datadog and Siemens](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>) — _github.blog_
9. [On-demand secret scanning expands to VS Code Chat](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>) — _github.blog_
10. [Air-gapped AI: How it works, security benefits, and limitations](<https://cohere.com/blog/air-gapped-ai>) — _cohere_
11. [Self-Spreading Worm Exploits Critical ASP.NET RCE Flaw to Infect Microsoft IIS Servers](<https://thehackernews.com/2026/12/self-spreading-worm-exploits-critical.html>) — _thehackernews.com_
12. [Another Look at Arista Next Generation Firewall](<https://bishopfox.com/blog/another-look-at-arista-next-generation-firewall>) — _bishopfox.com_
13. [OS Randomness & Signatures: A Technical Report](<https://www.ledger.com/blog-os-randomness-signatures-technical-report>) — _ledger.com_
14. [GitHub CLI: Expiring tokens by default for new sign-ins](<https://blog.github.com/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/>) — _github.blog_
15. [Enterprise teams now support up to 15,000 members](<https://blog.github.com/changelog/2026-12-16-enterprise-teams-now-support-up-to-15000-members/>) — _github.blog_
16. [Assign code scanning alerts to agentic autofix via REST API](<https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/>) — _github.blog_
17. [datasette 1.0a49](<https://simonwillison.net/2026/Dec/16/datasette/>) — _simonwillison.net_
18. [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>) — _simonwillison.net_
19. [Kubernetes v1.38: The Lotus of the Heart](<https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/>) — _kubernetes.io_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-12-01` | Mardi | [Lire →](news/fr/2026-12-01.md) |

<sub>[Parcourir toute l’archive (181) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

# Tech Brief

[![Tech Brief](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml/badge.svg)](https://github.com/BaptisteBlouin/tech-brief/actions/workflows/veille.yml)

> 📰 Actualités publiées automatiquement depuis ma veille sur **[baptisteblouin.fr](https://baptisteblouin.fr/veille.html)** — générées deux fois par jour, sans intervention humaine.
>
> Veille techno quotidienne — IA/ML, outillage LLM, RAG & agents, MLOps, DevOps, cloud, infra et outils de dev.
> _Mis à jour 2×/jour · archive complète conservée dans le dépôt._
> 🇬🇧 [English version](README.md)

### Dernier digest — 2026-12-16
<sub>mis à jour le 16 décembre 2026 à 12:01</sub>

## Modèles et agents d'IA

- OpenAI décrit comment Deutsche Telekom utilise ses modèles et Codex pour construire l'assistant IA Magenta, qui propose la traduction en direct afin que les personnes se comprennent, et pas seulement s'entendent <sup>[1](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>)</sup>.
- Un récapitulatif de Latent Space rapporte qu'un utilisateur a passé quatre documents déchiquetés (un formulaire W-9, une carte de Sécurité sociale, une facture et une photo de chien) dans une déchiqueteuse à coupe croisée P-4, et affirme que GPT-6.3 Astra les a reconstitués à partir d'un scan par le dessus en environ 20 minutes, sans qu'on lui indique de quoi il s'agissait <sup>[2](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>)</sup>.

## Sécurité et détection de secrets

- La détection de secrets de GitHub couvre désormais les clés d'application Datadog v2 et les jetons de code de Siemens, avec des alertes partenaires envoyées à l'émetteur pour les dépôts publics et des alertes utilisateur destinées au propriétaire du dépôt <sup>[3](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>)</sup>.
- La détection de secrets s'étend à VS Code Chat : dans la préversion publique de VS Code 1.149, /security-review peut utiliser le modèle de détection de secrets de GitHub pour trouver des identifiants sans format reconnaissable, comme des mots de passe <sup>[4](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- GitHub indique qu'à partir du 29 janvier 2027, la détection de secrets dans security-review sera généralement disponible et s'exécutera par défaut dans Copilot CLI, l'application Copilot et VS Code Chat <sup>[4](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>)</sup>.
- Cohere explique ce que suppose un déploiement d'IA en environnement isolé (air-gapped) : c'est l'ensemble du système, et non seulement le serveur du modèle, qui doit être coupé des réseaux externes, car un pare-feu filtre le trafic alors qu'un isolement physique supprime la connexion entièrement <sup>[5](<https://cohere.com/blog/air-gapped-ai>)</sup>.

## Outils de données et infrastructure pour développeurs

- Datasette 1.0a49 ajoute un explorateur d'API et un système de débogage des vérifications de permissions, qui conserve les 200 vérifications les plus récentes et signale celles qui conditionnent une action réelle, comme la mise à jour ou la suppression d'une ligne <sup>[6](<https://simonwillison.net/2026/Dec/16/datasette/>)</sup>.
- Simon Willison présente un nouveau plugin, datasette-agent-sandbox-sprites, qui utilise Fly.io Sprites 2.0 comme environnement d'exécution de code isolé pour Datasette Agent, afin d'effectuer des opérations de nettoyage de données que le SQL seul ne permet pas d'exprimer <sup>[7](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>)</sup>.

## Sources

1. [How Deutsche Telekom turns conversation into connection](<https://openai.com/business/customer-stories/deutsche-telekom-iaw>) — _openai.com_
2. [\[AINews\] GPT-6.3 Unshreds Paper and Shreds Minds](<https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/>) — _latent.space_
3. [Secret scanning adds detectors for Datadog and Siemens](<https://blog.github.com/changelog/2026-12-15-new-secret-scanning-alerts-for-datadog-and-siemens-ga/>) — _github.blog_
4. [On-demand secret scanning expands to VS Code Chat](<https://blog.github.com/changelog/2026-12-15-on-demand-secret-scanning-expands-to-vs-code-chat/>) — _github.blog_
5. [Air-gapped AI: How it works, security benefits, and limitations](<https://cohere.com/blog/air-gapped-ai>) — _cohere_
6. [datasette 1.0a49](<https://simonwillison.net/2026/Dec/16/datasette/>) — _simonwillison.net_
7. [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](<https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/>) — _simonwillison.net_


## Archive récente

_Un fichier par jour — les 14 derniers sont affichés ci‑dessous._

| Date | Jour | |
|:--|:--|--:|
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
| `2026-11-29` | 🗓️ Récap hebdo | [Lire →](news/fr/2026-11-29.md) |

<sub>[Parcourir toute l’archive (180) →](news/fr/)</sub>

---
<sub>Généré automatiquement 2×/jour · source : [veille en direct](https://baptisteblouin.fr/veille.html)</sub>

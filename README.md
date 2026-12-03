# MeshCore - Bot Météo pour Home Assistant

Bot météo pour réseau [MeshCore](https://meshcore.co.uk) via Home Assistant.
Répond aux messages sur des canaux configurés, avec un cache de dernière ville par utilisateur.
Données : [wttr.in](https://wttr.in) (aucune clé API requise).

## Commandes

| Commande | Effet |
|---|---|
| `wx <ville>` / `wx <code postal>` | Météo actuelle |
| `wx.` | Météo de la dernière ville utilisée |
| `wx+1` / `wx demain` | Prévisions demain |
| `wx+2` / `wx après-demain` | Prévisions J+2 |
| `wx?` | Debug (id, ville sauvegardée, requête) |
| `help` / `aide` | Aide |

Alias acceptés : `!meteo`, `!météo`, `meteo`, `météo`, `!weather`, `weather`, `!wx`, `/wx`, `wx`.

## Prérequis

- Home Assistant avec l'intégration MeshCore (événement `meshcore_message`, service `meshcore.send_channel_message`)
- Accès internet vers `wttr.in`

## Installation

1. Ajoute le contenu de `configuration.example.yaml` à ton `configuration.yaml` (`input_text` + `rest_command`).
2. Redémarre Home Assistant.
3. Importe `automation/meshcore_weather_bot.yaml` (Paramètres → Automatisations → ⋮ → Modifier en YAML).
4. Adapte les canaux écoutés (`['2', '3']`) et la ville par défaut (`Houdain`).

## Configuration

| Paramètre | Où | Défaut |
|---|---|---|
| Canaux écoutés | condition 1 de l'automation | `2`, `3` |
| Ville par défaut | variable `ville` | `Houdain` |
| Cache | 5 utilisateurs max, 255 caractères | `input_text.mesh_weather_cache` |

## Limites

- Le cache `input_text` est limité à 255 caractères (≈ 5 utilisateurs).
- wttr.in peut être lent ou indisponible : timeout de 10-15 s.
- Mode `queued` (max 5) + délai de 5 s entre réponses pour ne pas saturer le réseau radio.

## Licence

MIT

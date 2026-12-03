# Commandes

| Commande | Effet | Exemple de réponse |
|---|---|---|
| `wx Lille` | Météo actuelle | `[Meteo] Lille: ☀️ +8°C (ressenti +5°C) 70% humid. ↗12km/h` |
| `wx 62150` | Météo par code postal | idem |
| `wx.` | Dernière ville de l'utilisateur | idem |
| `wx+1 Lille` | Prévision demain | `[Meteo demain] Lille: 4/9C, nuageux, pluie 1.2mm, vent 20km/h` |
| `wx+2 Lille` | Prévision après-demain | `[Meteo J+2] ...` |
| `wx?` | Debug (id, ville, requête) | `id=... \| saved=... \| ville=...` |
| `help` | Aide | `Meteo: wx [ville\|CP] \| ...` |

Alias acceptés : `!meteo`, `!météo`, `meteo`, `météo`, `!weather`, `weather`, `!wx`, `/wx`.

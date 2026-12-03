# MeshCore Weather Bot (Home Assistant)

Bot météo pour réseau [MeshCore](https://meshcore.co.uk), basé sur une automation Home Assistant.
Il répond aux demandes `wx` sur des canaux MeshCore, avec un cache par utilisateur et une coordination entre bots pour éviter les réponses en double.

## À propos

Ce dépôt partage du code créé avec l'aide de l'IA (Gemini et Claude).
Le bot répond à des commandes pour donner la météo locale sur un réseau MeshCore et tourne sur Home Assistant.

> ⚠️ Le code est fourni tel quel, sans garantie. Testez-le avant de
> l'utiliser sur votre installation et adaptez les canaux et la ville par
> défaut à votre cas.

## Fonctionnalités

- `wx <ville|CP>` : météo actuelle
- `wx.` : dernière ville utilisée par l'utilisateur
- `wx+1` / `wx+2` : prévisions demain / après-demain
- `wx?` : debug
- `help` : aide
- Cache par utilisateur (5 entrées max) dans `input_text.mesh_weather_cache`
- Écoute avant réponse (3-12 s) : si un autre bot répond avant, le sien se tait
- Préfixe standard `[Meteo]` sur toutes les réponses

## Exemple d'utilisation ET debug puis help

<img src="docs/exemple-wx.jpeg" alt="Exemple d'échange avec le bot météo" width="400">

<img src="docs/debug-help.jpeg" alt="Exemple d'échange avec le bot météo" width="400">

## Prérequis

- Home Assistant avec l'intégration MeshCore (événement `meshcore_message`, action `meshcore.send_channel_message`)
- Un **nœud compagnon MeshCore** connecté à Home Assistant (même réseau, USB ou Bluetooth selon l'intégration). Sans lui, aucun message n'est reçu ni envoyé.
- Accès internet vers [wttr.in](https://wttr.in)

## Installation

1. Copier `config/weather_package.yaml` dans `/config/packages/`
   (et activer les packages : `homeassistant: packages: !include_dir_named packages`).
   Il crée `input_text.mesh_weather_cache`, `input_number.mesh_last_wx_reply` et les deux `rest_command`.
2. Vérifier la configuration, puis redémarrer Home Assistant.
3. Créer une nouvelle automation, passer en mode YAML et coller `automation/meshcore_bot_meteo.yaml`.
4. Adapter :
   - les canaux écoutés (`['2', '3']`)
   - la ville par défaut (`Houdain`)

## Coordination entre bots

Voir [docs/coordination.md](docs/coordination.md).

## Commandes

Voir [docs/commandes.md](docs/commandes.md).

## Sécurité

Ne jamais publier de token Home Assistant, d'adresse IP locale ou de `secrets.yaml`.
Si un token a été exposé, révoquez-le immédiatement.

## Licence

MIT, voir [LICENSE](LICENSE).

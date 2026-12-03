# Protocole de coordination entre bots météo

Objectif : si plusieurs bots écoutent le même canal, une seule réponse doit partir.

## Règles

1. **Préfixe standard** : toute réponse commence par `[Meteo]`.
2. **Écoute avant réponse** : à la réception d'un `wx`, le bot attend un délai aléatoire de 3 à 12 secondes.
3. **Vérification** : si un message `[Meteo]` a été vu sur le canal pendant l'attente, le bot ne répond pas.
4. **Pas de réponse aux réponses** : un message qui commence par `[Meteo` est ignoré comme requête.
5. **Mémoire** : l'heure de la dernière réponse `[Meteo]` vue est stockée dans `input_number.mesh_last_wx_reply`.

## Pourquoi un délai aléatoire ?

Il évite que deux bots répondent exactement en même temps. Le plus rapide répond, les autres entendent sa réponse et se taisent.

## Adopter le protocole dans un autre bot

Même si votre bot n'est pas basé sur Home Assistant, il suffit de :
- préfixer ses réponses par `[Meteo]`
- attendre 3-12 s aléatoires avant de répondre
- annuler sa réponse si un `[Meteo]` apparaît entre-temps

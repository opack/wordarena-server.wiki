# Version
La version doit être indiquée dans l'URL.
Exemple : http://[host]:[port]/wordarena-server/1.0/[collection]...
* 1.0 : Version initiale
# Sécurité
Utiliser un token OAuth2, récupéré à partir de [la méthode Google Play](http://android-developers.blogspot.fr/2013/01/verifying-back-end-calls-from-android.html) ou à partir du user/pwd du joueur (comme ça au moins s'il y a des appels frauduleux on sait qui a donné son compte pour ça).
# Collection des joueurs `players`
# Collection des parties `games`
## Chercher une partie `GET games`
## Rejoindre une partie `games/join`
## Quitter une partie `games/leave`
## Envoyer un message
## Push une notification
# Collection des mots `words`
## Suggérer un mot pour validation
## Ajouter un mot (fonctionnalité admin)
## Retirer un mot (fonctionnalité admin)
## Valider un mot
## Valider un début de mot
Cette fonction permet de savoir si des mots débutant par une certaine chaîne existent.
## Rechercher tous les mots commençant par une chaine
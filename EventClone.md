# Descriptif:

Ce script fournit une fonction pour cloner un événement de la carte actuelle et créer une nouvelle instance à des coordonnées spécifiées. 
Il inclut également une option pour activer/désactiver les logs de débogage.



# Utilisation:

Pour cloner un événement, appelez la fonction suivante dans un script :
* $game_map.spawn_event(original_event_id, x, y)

Où :
*    original_event_id : L'ID de l'événement à cloner sur la carte.
*    x               : La coordonnée X où le clone sera placé.
*    y               : La coordonnée Y où le clone sera placé.



# Configuration:

La variable globale $enable_event_cloning_logs permet d'activer ou de désactiver les logs de débogage. 
Définissez là à 'true' pour activer les logs et à false pour les désactiver.



# Notes:

* Assurez-vous que l'événement avec l'ID spécifié existe sur la carte.
* Le clone aura les mêmes pages d'événement que l'original.



# Exemple:

Dans un premier temps, crée les un événement dans une zone inaccessible a l'utilisateur.
Cette événement servira d'événement source.
![](https://github.com/phoenixnoirdev/RpgMakerXp_Asset/blob/main/EventClone/Screen/Event%20clone%20origine.png)


Ensuite il suffit de crée l'événement qui contiendra les appel pour cloner l'événement sources.
![](https://github.com/phoenixnoirdev/RpgMakerXp_Asset/blob/main/EventClone/Screen/Event%20clone%20appel%20script%20in%20event.png)


Maintenant place au test.
On peu observer sur le jeux lancer en bas a droite mes évènement sources pour différents essais.
Ainsi que les clone qui sont disperser sur la maps, d'un des évènement sources.

Sur la vision éditeur a gauche on peu observer que le seul événement dans la zone jouable, est l'événement sur le feu de camp.
Cet événement contient les appel pour crée les instance d'événement source.
Et bien sure le point de spawn.
En dehors de ses éléments aucun autre événement n'es présent dans cette zone la, on peu observer la différences entre les deux vue.
![](https://github.com/phoenixnoirdev/RpgMakerXp_Asset/blob/main/EventClone/Screen/Event%20clone%20Test.png)
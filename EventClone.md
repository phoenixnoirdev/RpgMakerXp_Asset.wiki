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


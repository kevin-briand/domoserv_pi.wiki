# Web Socket
## Fonctionnement
1. Le client se connecte au serveur via son IP et port configuré préalablement
2. Le serveur répond au client par sa clé publique de cryptage généré aléatoirement
3. Le client génère une clé privé en fonction du mot de passe saisie par l'utilisateur
4. Le client est prêt à dialogué avec le serveur
Note : Si le serveur ne comprend pas ce que le client transmet celui-ci sera éjecté

# Requêtes
Le requêtes ce présente sous les formes suivante : 
* Classe|Fonction
* Classe|Fonction=Valeur

# Requêtes Disponible
[Gestionnaire Chauffage](https://github.com/firedream89/domoserv_pi/wiki/Gestionnaire-chauffage)

La classe de cryptage est disponible [ici](https://github.com/firedream89/cryptofire)
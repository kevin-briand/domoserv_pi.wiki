## {GENERAL}
Chauffage Actif=TRUE **Active/Désactive le gestionnaire chauffage(TRUE, FALSE)**

Log Actif=TRUE **Active/Désactive les logs(TRUE, FALSE)**

## {SERVEUR}
Admin Port=49152 **Port d'écoute du serveur administrateur**

Admin Actif=TRUE **Active/Désactive le serveur administrateur**

Admin Password=admin **Mot de passe du serveur administrateur**

User WebSocket=TRUE **Type de serveur utilisateur(TRUE = WebSocket, FALSE = TCP)**

Admin WebSocket=TRUE **Type de serveur administrateur(TRUE = WebSocket, FALSE = TCP)**

User Port=49155 **Port d'écoute du serveur utilisateur**

User Password=user **Mot de passe du serveur utilisateur**

User Crypto= Taille clé=50 Taille code=4 Type=UTF16 **Modifie la crypto du serveur utilisateur(clé = taille de la clé, code = change la complexité de la clé, type = format de la clé(UTF-8, UTF-16))**

Admin Crypto= Taille clé=50 Taille code=4 Type=UTF16 **Modifie la crypto du serveur administrateur(clé = taille de la clé, code = change la complexité de la clé, type = format de la clé(UTF-8, UTF-16))**

## {CHAUFFAGE}
Priorité=0 **CHange la priorité(0 = Horloge seul, 1 = Horloge+réseau(Recherche hôte pour le passage en confort), 2 = Réseau(Switch entre confort et éco suivant présence hôte))**

Interval ping=30000 **Temps entre chaque recherche d'hôte en ms**

GPIO Zone1 Eco=0 
**Défini le port GPIO pour la zone 1 mode Eco**

GPIO Zone1 HorsGel=1
GPIO Zone2 Eco=2
GPIO Zone2 HorsGel=3
GPIO Inverser On/Off=TRUE
Compteur Actif=FALSE
Heures creuses Actif=FALSE
GPIO Impulsion Compteur=4
GPIO Heures creuses=5
Wh/impulsion=1

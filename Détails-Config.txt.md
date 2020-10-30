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

GPIO Zone1 HorsGel=1 **Défini le port GPIO pour la zone 1 mode Hors gel**

GPIO Zone2 Eco=2 **Défini le port GPIO pour la zone 2 mode Eco**

GPIO Zone2 HorsGel=3 **Défini le port GPIO pour la zone 2 mode Hors gel**

GPIO Inverser On/Off=TRUE **Inverse les ports GPIO, si Vrai, On = Off et Off = On**

Compteur Actif=FALSE **Active/Désactive l'enregistrement de la consommation**

Heures creuses Actif=FALSE **Active/Désactive le GPIO Heure creuse**

GPIO Impulsion Compteur=4 **Défini le port GPIO pour l'entrée du comptage**

GPIO Heures creuses=5 **Défini le port GPIO pour l'entrée des heures creuses**

Wh/impulsion=1 **Défini à combien de Watt/heure correspond une impulsion du compteur**

Prog= Jour=01 Heure=17:00 Zone=0 Etat=Confort **Défini une programmation horaire(jour 01 à 07, zone 0 = Zone1 1 = Zone 2, Etat = Confort ou Eco)**

Ip=192.168.1.25 **Défini un hôte qui servira au passage en Confort**

## {TEMPERATURE}
Temp= Exterieur=28-011316560aad **Défini une sonde de température extérieur**

Temp= Interieur=28-011316101448 **Défini une sonde de température intérieur**

Disponible=28-011316101448 (t=20 degrés Celcius) **Affiche les sondes de température disponible**


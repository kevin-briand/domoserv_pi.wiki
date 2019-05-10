Cette classe est nommée CVOrder

# Requêtes disponibles via le Web Socket
## SET (x = Zone)
Formulation de la requête 'CVOrder|SetZ1Order=Valeur', le serveur répondra avec la requête GET correspondante
* SetZxOrder : Change l'ordre de la zone x
* SetZxStatus : Change le status de la zone x
* ABS : Active le mode Absence, la valeur est en jours(min : 1 max : 30 Annulation : 0)
## GET (x = Zone)
Formulation de la requête 'CVOrder|GetZ1Order', réponse attendu 'CVOrder|GetZ1Order=Valeur'
* GetZxOrder : Récupère l'ordre actuel de la zone x
* GetZxStatus : Récupère le status de la zone x
* GetABS : Récupère le nombre de jours restant
* GetRemainingTimeZx : Récupère le temps restant avant la prochaine bascule de la zone x
* GetRemainingTimeABS : Récupère le temps restant avant la fin de l'absence
* GetLog : Récupère les logs de basculement des ordres(date=dd-MM-yyyy;zone=x;order=x)
* GetDataCPTEnergy : Récupère les logs de consommation des chauffages(yyyy-MM-dd hh:00|x) x = total impulsion

## Valeurs possible Zone
* 1 : Zone 1
* 2 : Zone 2
## Valeurs possible Ordre
* 0 : Confort
* 1 : Eco
* 2 : Hors gel
## Valeurs possible Status
* 0 : Auto
* 2 : Manuel
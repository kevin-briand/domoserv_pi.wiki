Cette classe est nommée CVOrder

# Requêtes disponibles via le Web Socket
## SET
Formulation de la requête 'CVOrder|SetZ1Order=Valeur', le serveur répondra avec la requête GET correspondante
* SetZ1Order : Change l'ordre de la zone 1
* SetZ2Order : Change l'ordre de la zone 2
* SetZ1Status : Change le status de la zone 1
* SetZ2Status : Change le status de la zone 2
* ABS : Active le mode Absence, la valeur est en jours(min : 1 max : 30 Annulation : 0)
## GET
Formulation de la requête 'CVOrder|GetZ1Order', réponse attendu 'CVOrder|GetZ1Order=Valeur'
* GetZ1Order : Récupère l'ordre actuel de la zone 1
* GetZ2Order : Récupère l'ordre actuel de la zone 2
* GetZ1Status : Récupère le status de la zone 1
* GetZ2Status : Récupère le status de la zone 2
* GetABS : Récupère le nombre de jours restant
## Valeurs possible Ordre
* 0 : Confort
* 1 : Eco
* 2 : Hors gel
## Valeurs possible Status
* 0 : Auto
* 2 : Manuel
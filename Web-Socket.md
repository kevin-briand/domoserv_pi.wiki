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

# Fonction Cryptage
```C++
QString Encrypt(QString text)
{
    QString crypt;
    QStringList k = PKEY.split(" ");
    int idk(0);
    for(int i = 0;i<text.count();i++)
    {
        if(idk == k.count())
        {
            idk = 0;
        }
        int t = text.at(i).unicode();
        t -= k.at(idk).toInt();
        if(t > 250)
        {
            t = t - 250;
        }
        else if(t < 0)
        {
            t = t + 250;
        }
        if(t == 34)//si '
        {
            t = 251;
        }
        else if(t == 39)//ou "
        {
            t = 252;
        }
        crypt += QChar(t).toLatin1();
        idk++;
    }
    return crypt;
}
```
# Fonction Décryptage
```C++
QString Decrypt(QString text)
{
    QString decrypt;
    QStringList k = PKEY.split(" ");
    int idk(0);
    for(int i = 0;i<text.count();i++)
    {
        if(idk == k.count())
        {
            idk = 0;
        }
        int t = text.at(i).unicode();
        if(t == 251)//retour a '
        {
            t = 34;
        }
        else if(t == 252)//retour a "
        {
            t = 39;
        }
        t += k.at(idk).toInt();
        if(t < 0)
        {
            t = t + 250;
        }
        else if(t > 250)
        {
            t = t - 250;
        }
        decrypt += QChar(t).toLatin1();
        idk++;
    }
    return decrypt;
}
```
# Web Socket Sécurisé
## Fonctionnement
1. Le client se connecte au serveur via son IP et port configuré préalablement
2. Le client envoie au serveur le mot de passe, si celui est faux le serveur rejetera le client sinon il sera prêt à recevoir des requêtes.
3. Le client peux envoyer des requêtes

# Web Socket non Sécurisé
## Fonctionnement
1. Le client se connecte au serveur via son IP et port configuré préalablement
2. Le client envoie au serveur le mot de passe, si celui est faux le serveur rejetera le client
3. Le serveur répond au client par la clé de cryptage
4. Le client peux envoyer des requêtes préalablement crypté avec la clé, le serveur répondra également en crypté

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
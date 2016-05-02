# Qu'est-ce qu'un DNS : 

Le Domain Name System (ou DNS, système de noms de domaine) est un service permettant de traduire un nom de domaine en informations de plusieurs types qui y sont associées, notamment en adresses IP de la machine portant ce nom.

# Installation : 

### Première étape télécharger l'image : 
> docker pull sameersbn/bind:latest

### Lancer le container : 

> docker run -d --name=bind --dns=127.0.0.1 \

> --publish=53:53/udp --publish=10000:10000 \ 

> --volume=/home/"$USER"/wt5/wt5-bind/:/data \ 

> --env='ROOT_PASSWORD=gorlier258/' \

> sameersbn/bind:latest

-d spécifie que le container tourne en background

-p Les ports que l'on utilise (10000 pour webmin)

-v Volume partage fichier entre container et machine

--env Password webmin à modifier

### Configurer BIND via webmin : 

![sign in](http://i.imgur.com/Za6KoNA.png)

Se connecter via _https://ipduvps:10000_ 

Pour connaître l'ip du vps : 

> hostname -i 


![MasterZone](http://i.imgur.com/McrrfmJ.png)

Se rendre dans Servers > BIND DNS Server > Créer une master zone (wt5.ephec-ti.be)

![MasterZone](http://i.imgur.com/SkYS5rs.png)

Se rendre dans Edit Master Zone : 

![EditMasterZone](http://i.imgur.com/SDVLPvH.png)

Se rendre dans Address Records : 

![AddressRecords](http://i.imgur.com/iPyPZGF.png)
Ici entrez les noms de domain que l'on veut associer aux IP.

_Ne pas oublier Apply Zone & Apply Configuration !!_



### Configurer BIND via Console : 

> sudo vi /home/"$USER"/wt5/wt5-bind/bind/etc/named.conf.local

Pour ajouter notre forward zone

![named.con.local](http://i.imgur.com/i011TiH.png)

![forwardzone](http://i.imgur.com/sQC3IfW.png)

Edit le fichier au nom de la forward zone (wt5.ephec-ti.be.hosts) : 

> sudo vi /home/"$USER"/wt5/wt5-bind/bind/lib/wt5.ephec-ti.be.hosts

![wt5.ephec-ti.be.hosts](http://i.imgur.com/xQIV0rL.png)

Ici ajouter les noms de domaines avec les IP




### Maintenance : 

Arrêter le container : 

> docker stop bind 

Fonctione avec le --name du container

Supprimer le container arrêter : 

> docker rm bind

Accèder au container en mode console : 

> docker exec -it bind bash 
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

### Maintenance : 

Arrêter le container : 

> docker stop bind 

Fonctione avec le --name du container

Supprimer le container arrêter : 

> docker rm bind

Accèder au container en mode console : 

> docker exec -it bind bash 
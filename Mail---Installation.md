## Installation 

On s'est basé sur ce tutoriel et cette image : https://github.com/tomav/docker-mailserver.

Il faut d'abord télécharger l'image avec la commande: 

`docker pull tvial/docker-mailserver:latest`

Ensuite il faut récupérer les fichiers:
 
        * docker-compose.yml:
           curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
        * .env:
           curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist
        * setup.sh:
           curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh
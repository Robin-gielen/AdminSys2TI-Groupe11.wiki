On s'est basé sur ce tutoriel et cette image : https://github.com/tomav/docker-mailserver.

## Installation

Il faut d'abord télécharger l'image avec la commande: 
`docker pull tvial/docker-mailserver:latest`
Ensuite il faut récupérer les fichiers:
 
        * docker-compose.yml:
           curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
        * .env:
           curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist
        * setup.sh:
           curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

Maintenant on peut modifier le fichier .env que l'on a récupérer (vi .env)

Création de compte mail : 
`./setup.sh email add user@domain`

Création des clés DKIM
`./setup.sh config dkim`

Et enfin on peut lancer le conteneur en utilisant la commande suivante : 
(avant ça il faut être sur d'avoir installer docker-compose et de s'être donner les droits sur docker compose : chmod a+x)
docker-compose up -d mail  
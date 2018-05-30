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

## Configuration


* Modifier le fichier .env que l'on a récupéré avec les spécifications voulues
* Création des clés DKIM
`./setup.sh config dkim`
* Ajouter dans le fichier de zone la clé générée DKIM
* Demarrer le container en faisant
`docker-compose up -d mail`

Pour créer une adresse mail, voici la commande : 
`./setup.sh email add user@domain`

Pour supprimer une adresse : 
`./setup.sh email del user@domain`

Nous utilisons Thunderbird comme client mail, voici la configuration pour ajouter un utilisateur

![](https://image.noelshack.com/fichiers/2018/22/3/1527667892-telechargement-6.png)

Voici la liste des adresses mail crées 

* conctact@wt11.ephec-ti.be
contact


* directeur@wt11.ephec-ti.be
directeur

* secretaire@wt11.ephec-ti.be
secretaire


* comptable1@wt11.ephec-ti.be
comptable1

* comptable2@wt11.ephec-ti.be
comptable2

* commercial1@wt11.ephec-ti.be
commercial1

* commercial2@wt11.ephec-ti.be
commercial2

* ouvrier@wt11.ephec-ti.be
ouvrier


## Troubleshooting

https://www.mail-tester.com/

`./setup.sh debug show-mail-logs
`
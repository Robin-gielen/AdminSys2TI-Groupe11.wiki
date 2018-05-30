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

Voici la liste des adresses mail crées avec leur mot de passe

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

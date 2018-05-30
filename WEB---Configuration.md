Changer la configuration du serveur web peut vouloir dire deux choses différentes :
-	Changer l’apparence des pages web

Changer l’apparence des pages web se fait en changeant directement les fichiers html/php ou autres. 

Etant donné que nous utilisons un volume pour faciliter la modification des fichiers, ces fichiers sont à placer dans un dossier /html qui sera référencé par l’option -v de la commande docker run (`-v /path/to/html/files/:/var/www/html`). 

-	Changer les pages web disponibles (ajout/suppression/modification du comportement)

Pour changer les pages web qui sont disponibles ou le comportement du serveur web, il est nécessaire de modifier le Dockerfile et de build l’image par après. 

En effet, les différents sites doivent être placés dans un dossier /sites (au même endroit que le Dockerfile), et ajoutés via les commandes « COPY » et « RUN ln » dans le Dockerfile.

Par exemple, si on veut ajouter la page accueil.wt11.ephec-ti.be : 
1)	Créer la page html pour l’accueil et la placer dans le dossier html
2)	Créer le fichier accueil.wt11.ephec-ti.be et écrire dedans la configuration du site
3)	Ajouter les deux lignes suivantes au Dockerfile : 

- `COPY ./sites/accueil.wt11.ephec-ti.be /etc/nginx/sites-available/`

- `RUN ln -s /etc/nginx/sites-available/accueil.wt11.ephec-ti.be /etc/nginx/sites-enabled/`

4)	Build l’image et la lancer via docker

Des infos supplémentaires sur le fonctionnement du serveur web peuvent être trouvées dans les logs. 

Pour ce qui est en lien avec NGINX: 

`/var/log/nginx/error.log
/var/log/nginx/access.log`

De plus, il est possible d’activé l’option « debug » de NGINX pour sauvegarder plus d’informations sur les bugs éventuels.

Pour cela, il faut modifier le Dockerfile afin d’ajouter l’option debug dans la commande de lancement de NGINX.

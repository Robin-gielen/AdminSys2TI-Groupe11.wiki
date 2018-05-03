### Installation
Nous avons décidé de travailler avec mysql server. Voici l'image (et la commande) que nous avons utilisé.
* docker pull `mysql/mysql-server:latest`
* Ensuite, il faut lancer le container. On va utiliser la commande run + quelques options.
`docker run --name=mysql1 -e MYSQL_ROOT_PASSWORD=ephec -d mysql/mysql-server:latest`
* Enfin, pour pouvoir naviguer dans ce container, il faut exécuter cette commande :
* `docker exec -it mysql bash`
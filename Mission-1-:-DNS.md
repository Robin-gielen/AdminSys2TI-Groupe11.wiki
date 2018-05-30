## Installation 

Nous avons décidé de travailler avec Bind. Voici l'image (et la commande) que nous avons utilisé.

* `sudo docker pull sameersbn/bind:latest`

Ensuite, il faut lancer le container. On va utiliser la commande _run_ + quelques options. 

* `docker run --name bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp -v /home/nomUser/bind/:/data sameersbn/bind:latest`

Enfin, pour pouvoir naviguer dans ce container, il faut exécuter cette commande :  

* `docker exec -it bind bash`

## Configuration

[Voici les fichiers afin de configurer le dns](https://github.com/Robin-gielen/AdminSys2TI-Groupe11/tree/master/DNS)




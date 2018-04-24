## Installation 

Nous avons décidé de travailler avec Bind. Voici l'image (et la commande) que nous avons utilisé.

* sudo docker pull sameersbn/bind:latest

Ensuite, il faut lancer le container. On va utiliser la commande _run_ + quelques options. 

* docker run --name bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp -v /home/nomUser/bind/:/data sameersbn/bind:latest

Enfin, pour pouvoir naviguer dans ce container, il faut exécuter cette commande :  

* docker exec -it Bind bash

## Configuration

* Dans /dns/bind/etc , modifier le fichier named.conf.options
modifier la ligne forwarders en 8.8.8.8
et ajouter à la fin une ligne : listen-on { any;};

* Dans /etc/bind, modifier le fichier named.conf.local
Mettre uniquement 
zone "wt11.ephec-ti.be." {
        type master;
        file "/etc/bind/zones/fichierDeZone";




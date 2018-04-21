* docker pull sameersbn/bind:latest

* docker run -d --name=bind --dns=127.0.0.1 \
  --publish=172.17.0.1:53:53/udp --publish=172.17.0.1:10000:10000 \
  --volume=/srv/docker/bind:/data \
  --env='ROOT_PASSWORD=SecretPassword' \
  sameersbn/bind:latest

* Dans /dns/bind/etc , modifier le fichier named.conf.options
modifier la ligne forwarders en 8.8.8.8
et ajouter à la fin une ligne : listen-on { any;};

* Dans /etc/bind, modifier le fichier named.conf.local
Mettre uniquement 
zone "wt11.ephec-ti.be." {
        type master;
        file "/etc/bind/zones/fichierDeZone";




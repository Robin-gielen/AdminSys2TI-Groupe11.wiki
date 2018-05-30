Les fichiers suivants sont les fichiers de configuration de BIND :

Déclaration des ACL et des deux fichiers de zone 

`/etc/bind/named.conf.local `

Fichiers de zone utilisés :

`/etc/bind/zones/zones-internal -> trafic interne au réseau.`

`/etc/bind/zones/zones-external -> trafic externe au réseau.`


Etant donné que nous utilisons un volume pour faciliter la modification des fichiers, ces fichiers sont à placer dans un dossier /config qui sera référencé par l’option -v de la commande docker run (-v /path/to/config/:/data).

Attention, un redémarrage du container est nécessaire après certaines modifications.


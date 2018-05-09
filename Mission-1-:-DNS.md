## Installation 

Nous avons décidé de travailler avec Bind. Voici l'image (et la commande) que nous avons utilisé.

* `sudo docker pull sameersbn/bind:latest`

Ensuite, il faut lancer le container. On va utiliser la commande _run_ + quelques options. 

* `docker run --name bind -d --restart=always --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp -v /home/nomUser/bind/:/data sameersbn/bind:latest`

Enfin, pour pouvoir naviguer dans ce container, il faut exécuter cette commande :  

* `docker exec -it bind bash`

## Configuration

Il y a 2 fichiers à modifier et 1 à créer.

### 1. Tout d'abord, le fichier named.conf.options

Son chemin est /dns/bind/etc.

Voici ce que le fichier doit contenir comme ligne

<pre><code>options { `
        `directory "/var/cache/bind";`

        `// If there is a firewall between you and nameservers you want`
        `// to talk to, you may need to fix the firewall to allow multiple`
        `// ports to talk.  See http://www.kb.cert.org/vuls/id/800113`

        `// If your ISP provided one or more IP addresses for stable`
        `// nameservers, you probably want to use them as forwarders.`
        `// Uncomment the following block, and insert the addresses replacing`
        `// the all-0's placeholder.`

        `// forwarders {`
                `8.8.4.4;`
        `// };`

        `//======================================================================                                                                                                             ==`
        `// If BIND logs error messages about the root key being expired,`
        `// you will need to update your keys.  See https://www.isc.org/bind-keys`
        `//======================================================================                                                                                                             ==`
        `dnssec-validation auto;`

        `auth-nxdomain no;    # conform to RFC1035`
        `listen-on {any;};`
        `listen-on-v6 { any; };`
`};</code></pre>
Ca va servir à rajouter l'adresse DNS de Google afin d'avoir accès à internet. On a également ajouté la ligne listen on pour mettre l'ip pour le DNS interne de l'entreprise.

### 2. Ensuite, le fichier named.conf.local

Voici le contenu du fichier

<pre><code> //
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";
zone "wt11.ephec-ti.be." {
         type master;
         file "/etc/bind/zones/db.wt11.ephec-ti.be";
}; </code></pre>

3. Enfin, le fichier de zone

<pre><code>$TTL 1d
$ORIGIN wt11.ephec-ti.be.
@    1D    IN        SOA       ns.wt11.ephec-ti.be. root.wt11.ephec-ti.be. (
                               1                ; Serial
                              3H                ; Refresh
                              15                ; Retry
                              1w                ; Expiree
                              3h )              ; Negative Cache TTL
; Name servers, type NS
                         IN      NS      ns.wt11.ephec-ti.be.

; Name servers, type A
ns                      IN      A       54.37.65.77

; Services Web
serverWeb               IN      A       54.37.65.77
www                     IN      CNAME   serverWeb
b2b                     IN      CNAME   serverWeb
intranet                IN      CNAME   serverWeb



wt11.ephec-ti.be.                    IN                NS                   ns.wt11.ephec-ti.be.
ns.wt11.ephec-ti.be.                 IN                A                    54.37.65.77</code></pre>




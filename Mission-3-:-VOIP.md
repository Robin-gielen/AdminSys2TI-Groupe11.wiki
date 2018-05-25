Nous allons utiliser ce tutoriel qui fournit l'image : https://hub.docker.com/r/matiuso/debisterisk/ et ce tutoriel qui explique comment utiliser Asterisk https://www.networklab.fr/configuration-basique-dasterisk/

Donc tout d'abord, il faut installer l'image : 
`docker pull matiuso/debisterisk`

Et ensuite l'a lancer : 
`docker run -dti --name=voip2 -p 5060:5060 -p 5060:5060/udp matiuso/debisterisk`

## users.conf

Ce fichier va nous permettre de créer des utilisateurs

<pre><code>
[default_template](!)              ; Nom du template . Le « ! » indique qu’il s’agit d’un Template
type=friend                        ; Type d'objet SIP (friend = utilisateur)
host=dynamic                       ; L’utilisateur n’est pas associé à une IP fixe
dtmfmode=rfc2833                   ; Mode DTMF
disallow=all                       ; Interdit tous les codecs
allow=ulaw                         ; Autorise le codec ulaw
nat=never                          ; L'utilisateur ne se trouve pas derrière un NAT
hassip=yes                         ; L’utilisateur possède un compte SIP
hasiax=no                          ; L’utilisateur ne possède pas de compte iax
callwaiting = yes                  ; L’utilisateur peut mettre des appels en attente
transfer=yes                       ; L’utilisateur peut transférer des appels
canpark=yes                        ; L’utilisateur peut mettre des appels dans le parking
hasvoicemail=yes                   ; L’utilisateur possède une boîte vocale


[100](default_template)        ; Numéro SIP et Template utilisé
fullname = Directeur           ; Nom complet de l'utilisateur us
username = directeur           ; Nom d'utilisateur
secret=password                ; Mot de passe
mailbox = 100                  ; N° de boîte vocale
context= Direction                 ; Contexte de l’utilisateur

[110](default_template)
fullname = Secretaire
username = secretaire
secret = password
mailbox = 110
context = Direction


[200](default_template)
fullname = Comptable 1
username = comptable1
secret = password
mailbox = 200
context = Administration

[201](default_template)
fullname = Comptable 2
username = comptable2
secret = password
mailbox = 200
context = Administration

[210](default_template)
fullname = Commercial 1
username = commercial1
secret = password
mailbox = 210
context = Administration

[211](default_template)
fullname = Commercial 2
username = commercial2
secret = password
mailbox = 211
context = Administration

[300](default_template)        ; Numéro SIP et Template utilisé
fullname = Ouvrier            ; Nom complet de l'utilisateur
username = ouvrier             ; Nom d'utilisateur
secret=password                ; Mot de passe
mailbox = 200                  ; N° de boîte vocale
context=Ouvrier                 ; Contexte de l’utilisateur
</code></pre>


## voicemail.conf

<pre><code>
[general]
maxmsg=100          ; Nombre max de message sur la Voicemail. Si elle est pleine, il n'est pas possible de rajouter des messages
maxsecs=0           ; Durée max d'un message. "0" = pas de limite
minsecs=2           ; Durée minimum d'un message
maxlogins=3         ; Nombre max d'erreur de login
review=no           ; Permet à l'appelant de réécouter son message avant de le transmettre à la Voicmail. Accessible en terminant le message par #
saycid=no           ; Dicte le numéro de l'appelant avant de jouer le message qu'il a laissé

[Direction]
100 => 1234, Direction
110 => 1234, Secretaire

[Administration]
200 => 1234, Comptable 1
200 => 1234, Comptable 2

210 => 1234, Commercial 1
211 => 1234, Commercial 2

[Ouvrier]
300 => 1234, Ouvrier
</code></pre>

## Dial Plan

<table>
    <thead>
        <tr>
            <th>Services/Personnels</th>
            <th align="center">Numéro</th>
            <th align="right">Ligne min-max</th>
            <th>utilité</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Directeur</th>
            <td align="center">100</td>
            <td align="right">100</td>
            <td> Il peut joindre l'intérieur et l'extérieur. Il ne peut être joignable que par le secretaire.</td>
        </tr>
        <tr>
            <th>Secretaire</th>
            <td align="center">110</td>
            <td align="right">110</td>
            <td> Peut joindre n'importe qui. Les appels vers le directeur transitent par le secretaire.</td>
        </tr>
        <tr>
            <th>Comptables</th>
            <td align="center"></td>
            <td align="right">200-209</td>
            <td>Ils se trouvent à 2 endroits différents. Ils peuvent appeler l'exterieur et l'interieur sauf le directeur. L'appel se fait sur les 2 lignes, le 1er qui décroche a l'appel.</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">200</td>
            <td align="right"></td>
        </tr>
        <tr>
            <td></td>
            <td align="center">201</td>
            <td align="right"></td>
        </tr>
        <tr>
            <th>Commerciaux</th>
            <td align="center"></td>
            <td align="right">210-299</td>
            <td> Peuvent joindre l'exterieur et l'interieur sauf le directeur.</td>
        </tr>
        <tr>
            <td></td>
            <td align="center">210</td>
            <td align="right"></td>
        </tr>
        <tr>
            <td></td>
            <td align="center">211</td>
            <td align="right"></td>
        </tr>
        <tr>
            <th>Ouvrier</th>
            <td align="center">300</td>
            <td align="right">300-399</td>
            <td> Poste fixe pour appeler en interne sauf le directeur </td>
        </tr>
    </tbody>
</table>
## Installation

Nous allons utiliser ce tutoriel qui fournit l'image : https://hub.docker.com/r/matiuso/debisterisk/ et ce tutoriel qui explique comment utiliser Asterisk https://www.networklab.fr/configuration-basique-dasterisk/

Donc tout d'abord, il faut installer l'image : 
`docker pull matiuso/debisterisk`

Et ensuite l'a lancer : 
`docker run -dti --name=voip2 -p 5060:5060 -p 5060:5060/udp matiuso/debisterisk`
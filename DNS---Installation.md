Installation 

	Téléchargement de l’image :

docker pull sameersbn/bind :latest

Lancement de l’image :

`docker run --name bind -d \' 

'-p 53:53/tcp \'

'-p 53:53/udp \'

'-p 10000:10000/tcp \'

'-v /path/to/config/:/data \'

'sameersbn/bind:latest`

Options :

--name : Spécifie le nom du containeur après lancement

-d : Détache l’invite de commande après avoir lancer le containeur

-p : Spécifie au containeur sur quel port écouter

-v : Créer un volume entre les fichiers du vps et du containeur

Sameersbn/bind : Image docker utilisée  


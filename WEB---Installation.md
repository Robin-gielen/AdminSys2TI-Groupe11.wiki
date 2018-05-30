Téléchargement de l’image :

`docker pull robingielen/webserver`

Lancement de l’image : 

`docker run –name web -d 
	-p 80 :80 
	-p 443 :443 
	-v /path/to/html/files/:/var/www/html 
robingielen/webserver`

Options :

--name : Spécifie le nom du containeur après lancement

-d : Détache l’invite de commande après avoir lancer le containeur

-p : Spécifie au containeur sur quel port écouter

-v : Créer un volume entre les fichiers du vps et du containeur

robingielen/webserver : Image docker utilisée
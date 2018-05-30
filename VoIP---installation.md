Téléchargement de l’image :

`docker pull robingielen/voip`

Lancement de l’image :

`docker run --name voip -d 
-p 5060:5060/udp
-v /path/to/config/:/data 
robingielen/voip`

Options :

--name : Spécifie le nom du containeur après lancement

-d : Détache l’invite de commande après avoir lancer le containeur

-p : Spécifie au containeur sur quel port écouter

-v : Créer un volume entre les fichiers du vps et du containeur

robingielen/voip : Image docker utilisée
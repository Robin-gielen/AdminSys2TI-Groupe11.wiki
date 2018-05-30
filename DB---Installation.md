Téléchargement de l’image :

`docker pull robingielen/mysql-server`

Lancement de l’image : 

`docker run –name mysql -d 
	-e ‘DB_USER=username’ 
	-e ‘DB_PASS=passwd’ 
	-e ‘DB_NAME=woodytoys’ 
	-v /path/to/files/:/var/lib/mysql 
robingielen/mysql-server`

Options :

--name : Spécifie le nom du containeur après lancement

-d : Détache l’invite de commande après avoir lancer le containeur

-e : Permet de paramétrer un utilisateur et d’initialiser la base de données

- Il est bien évidemment nécessaire de remplacer username et passwd par le nom d’utilisateur et le mot de passe souhaités.

-v : Créer un volume entre les fichiers du vps et du containeur

robingielen/mysql-server: Image docker utilisée

Après avoir téléchargé et lancé l’image, il est nécessaire de créer les différentes tables dans la base de données. 

De plus, un script de remplissage de la base de données avec des données fictives est disponible, dans le cas où l’utilisateur souhaiterait avoir un certain échantillon de données disponible.

Pour cela, il faut effectuer les commandes suivantes :

1)	`docker exec -ti mysql bash `                -> mysql étant le nom du containeur utilisé
2)	`mysql -u username -p < /var/lib/mysql/config/create_db.sql` 	-> changer username par le nom d’utilisateur choisi
3)	Entrer le mot de passe précédemment choisi
4)	`mysql -u username -p < /var/lib/mysql/config/fill_db.sql`
5)	Entrer le mot de passe précédemment choisi 

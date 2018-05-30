La base de données peut être configurée via la modification du fichier create_db.sql. 

En effet, ce fichier va créer les différentes tables de la base de données. Dès lors, si l’utilisateur souhaite modifier la structure de la base de données, il lui suffira de modifier ce fichier et de build l’image ensuite. 

Le fichier fill_db.sql devra évidemment être modifier en conséquence.

Attention cependant, les fichiers de configuration (create_db.sql et fill_db.sql) devront être placés dans un dossier /config, dans le même dossier que le Dockerfile.

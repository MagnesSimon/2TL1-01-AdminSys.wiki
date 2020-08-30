Pour installer le serveur mail, il faut tout d'abord construire l'image Docker de celui-ci grâce à la commande suivante :

Docker build -t nomImage:latest ./Chemin/Dockerfile/

Une fois l'image construite, il suffit de la lancer grâce à la commande suivante:

_Docker run -idt --name nomContainer --net=host nomImage:latest

Lorsque ces deux commandes sont lancées, l'image est crée et démarrée. On peut le vérifier grâce à la commande Docker ps -a qui nous indique les différents containers et si ils sont lancés ou non.

Attention, il faut utilisé les fichier dans le répertoire mail2.
## Installation du serveur web

Pour installer le serveur web, il faut tout d'abord construire l'image Docker de celui-ci grâce à la commande suivante :
> _Docker build -t nomImage:latest ./Chemin/Dockerfile/_

Une fois l'image construite, il suffit de la lancer grâce à la commande suivante: 
> _Docker run -idt --name nomContainer --net=host nomImage:latest

Lorsque ces deux commandes sont lancées, l'image est crée et démarrée. On peut le vérifier grâce à la commande _Docker ps -a_ qui nous indique les différents containers et si ils sont lancés ou non.

Pour le serveur web, nous utilisons une image de serveur Apache.
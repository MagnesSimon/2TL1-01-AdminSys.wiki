# Création de notre web server étapes par étapes

### Etape 1
Nous avons créer le Dockerfile et la page html 

### Etape 2
Il faut contruire l'image, pour ce faire:
* sudo docker build -t NomDeLImage:latest ./Chemin/vers/Le/Dockerfile

### Etape 3
Il faut lancer l'image, pour ce faire:
* sudo docker run -itd NomDeLImage:latest

### Etape 4
Vérifions que le serveur soit bien lancé et correct:
* sudo docker ps (cette commande va nous permettre de récupérer le "NAMES")
* sudo docker inspect NAMES | grep ip (Cette commandes va nous donner l'adresse ip sur laquelle l'images est run)

**_Ici le serveur web nous affiche une page montrant que apache fonctionne mais pas notre page html_**
# Serveur Web

Les 3 sites de l’entreprises WoodyToys seront mise en place sur un VPS
* 	Un site global
* 	Un site B2B
* 	Un site intranet

Toutes les configurations de ces trois sites se trouvent dans un Dockerfile.
Le site b2b aurait dû être créer via php pour pouvoir être en lien avec une base de données mais ceci n’a malheureusement pas été réaliser.

# Serveur DNS

Bind9 a été installer via docker sur le vps et est configurer avec ns.wt1-1.ephec-ti.be comme Name Server. Il fonctionne pour les requêtes externe et interne grâce à des views. Le site intranet n’est lui pas accessible depuis l’extérieur.
	
# Serveur Mail

Nous avons installé Postfix Dovecot apache2 ainsi que php7.4 pour le fonctionnement de notre serveur. Squirrelmail a également été installer.

# Serveur VoIP

Nous avons d’abord commencé par installer Asterisk pour pouvoir installer le serveur VoIP.


Schéma de l’infrastructure réseau :

![infra](https://github.com/MagnesSimon/blagues/blob/master/Capture.PNG)

Schéma du prototype :

![test](https://github.com/MagnesSimon/blagues/blob/master/Sch%C3%A9ma%20prototype.PNG)

# Difficultés rencontrées

## DNS :

Beaucoup de difficulté avec les installations de chaque serveur, mais en particulier avec le serveur DNS. Malgré avoir suivis différents tutoriels il a été compliqué de le faire fonctionner pour pouvoir accéder à aux différents sites depuis un navigateur web. 
Nous ne sommes malheureusement pas parvenus à tout configurer correctement… Il a été très compliqué de trouver des informations sur les problèmes que nous rencontrions.

## Mail :

Coté mail ce serveur a été assez difficile à mettre en place, il y a de nombreux tuto disponible à ce sujet mais beaucoup ne fonctionnait pas ou n’étaient pas assez complets. Nous avons réinstaller plusieurs fois ce serveur pour pouvoir enfin réussir ç créer un docker qui pouvait run sans générer d’erreur, cependant il y a un problème que nous n'avons pas su résoudre car ce serveur 
Sécurisation que nous voulions mettre en place à  été fait dans les dernières heures restantes avant de devoir rendre le projet, le docker est build mais ne reste pas « up ».

## VoIP :

L’installation du serveur à l’aide d’Asterisk a été assez rapide et facile, nous avons alors sous-estimé le temps que prendrait cette tâche. La configuration n’est pas finie nous n’avons pas su mettre en place des numéros de téléphone IP et tester des appels.


# Responsable de mission

## DNS

Simon à énormément travailler sur tout ce qui est de la mise en place et configuration du serveur DNS. Cette tâche à surement été une des plus difficile à commencer étant donné que c’était la première à réaliser et que nous découvrions alors les VPS et Le principe des Docker-file. Quand nous avons rencontré des problèmes de résolveur nous avons alors cherché des solutions au problème à deux en comparant ligne par ligne nos fichiers avec ce que l’on trouvait sur internet.

## Mail

Ce serveur à été mis en place par François pendant que Simon s’occupait encore des problèmes DNS. Pour les configurations nous installation Docker nous avons fait cela en simultanées via Discord pour s’assurer que les paramètres encodé était les bons pour correspondre à notre réseau.


## VoIP

L’installation de ce serveur et Astérisk a été fait par Simon pendant que François configurait toujours le serveurs mail.

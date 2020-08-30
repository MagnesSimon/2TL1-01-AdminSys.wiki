![test](https://github.com/MagnesSimon/blagues/blob/master/Sch%C3%A9ma%20prototype.PNG)

# Introduction

Nous devons concevoir l’infrastructure réseau pour l’entreprise Woodytoys . Ceci comprenant la mise en place de serveurs avec les service adéquat (mail,web voip), ainsi que leur sécurisation pour garantir un réseau sur et fiable.

# Cahier des charges

Dans le cadre de ce projet, nous allons proposer une architecture qui permet la mise en place de plusieurs services web pour lesquels nous allons attribuer un nom de domaine afin de pouvoir mettre le site “www.woodytoys.be” en ligne. 

Notre travail consiste à déployer tous les outils et solution nécessaire pour héberger le site ainsi que le service mail et serveur VoIP. 

Nous aurons donc :
* 	Un site globale qui est www.woodytoys.be acésssible par tous depuis internet.
* 	Un site B2B accessible également depuis internet. Il devra pouvoir avoir accès à une base de données.
* 	Un site intranet, intranet.woodytoys.be accessible depuis un poste employé en interne.


Nous devons également mettre en place une architecture mail fournissant : 

*  Une adresse mail à chaque employé 
*  une adresse mail pour la secrétaire : contact@woodytoys.be
*  une adresse mail pour les commerciaux : b2b@woodytoys.be  

Coté VoIP les employés doivent communiquer entre eux en interne et pouvoir passer des appels externes pour les commerciaux.
Il faudra alors avoir une configuration comme suit :
* 	Un téléphone IP dans l’atelier et un dans le hangar pour que les ouvriers puissent se joindre.
* 	Un poste pour la secrétaire, elle doit pouvoir appelé en externe et interne.
* 	Pour les comptables il leurs faut un numéro chacun pour que l’on puissse joindre le comptable qui est disponible, ils peuvent appeler tout le monde sauf la direction.
* 	Les commerciaux disposent de poste pour appelr en interne et externe à l’exception du directeur, ils ont également un smartphone pour leurs déplacements. 
* La direction peu elle appelé tout le monde en interne ou externe, mais pour les joindre il faudra passer par la secrétaire
* 	Une boite vocale est mise en place pour chacun des employés.
Mise en œuvre

# Serveur web

Nous allons utilisé Apache car c’est un des plus répandu il fourni d’excellents service et offre beaucoup de possibilités de configuration.
Il contient :
* 	Le site d’accueil www.woodytoys.be 
* 	Le site b2b.woodytoys.be
* 	Le site intranet intranet.woodytoys.be

# Serveur DNS

Pour notre serveur DNS notre choix est d’utiliser Bind9 par sa facilité d’installation et configuration par le nombre d’informations disponible sur différentes plateformes.

# Serveur mail

Fonctionne avec Postfix étant la solution la plus courante pour linux le choix était évident léger et facile à configurer. Squirrelmail à également été installer en tant qu’application webmail il est compatible avec les protocoles IMAP et SMPT.
Dovecot à été installer comme agent de distribution de courrier.

# Server VoIP 

Installation d’Asterisk ce choix à été fait pour la rapidité de configuration de ce service.

# Solutions utilisées 

## Serveur Web 
Nous avons choisi d’utiliser apache2 car c’est la technologie la plus répandue et celle-ci est facile à configurer. 

## Serveur de base de données 
MySQL car c’est un système de gestion de base de données distribué par Oracle, simple à mettre en place fort utilisé et donc une grande communauté derrière en cas de problème.
##  
## Serveur DNS 
Nous avons implémenté un serveur DNS avec bind9 ainsi que les fichiers de configurations 
Nous avons choisi cette technologie car elle est très utilisée et il est donc facile de trouver les informations pour la configuration. 
Les deux sites (vitrine et b2b) sont accessible depuis n’importe quel ordinateurs et le site interne n’est accessible qu'en interne.
 
## Serveur Mail 
Pour mettre en place le serveur mail, nous utilisons Postfix car il est très répandu et fiable. 
Pour le moment ce serveur de mail n’est pas encore opérationnel, nous sommes en train de terminer sa configuration.

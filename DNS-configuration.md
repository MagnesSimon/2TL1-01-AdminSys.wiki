Pour la configuration du DNS, il est nécessaire d'adapter les fichiers suivants selon notre configuration.

* db.wt1-1.ephec-ti.be:
Ce fichier contient les adresses IP utilisée par nos différents services associé aux différents nom de domaine.

* db.internals.wt1-1.ephec-ti.be
Ce fichier contient l'adresses ip utilisé pour accéder au site interne associé au domaine interne du site.

* named.conf.local
Dans ce fichier, nous indiquons depuis quelles adresses notre site est accessible. Nous pouvons donc définir une zone interne.

Site vitrine : http://www.wt1-1.ephec-ti.be/

Site b2b : http://b2b.wt1-1.ephec-ti.be/

site interne : http://intranet.wt1-1.ephec-ti.be

http://www.wt1-1.ephec-ti.be/woodytoys_public/index.html
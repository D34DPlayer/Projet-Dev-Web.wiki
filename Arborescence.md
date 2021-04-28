Le dossier principal contient les fichiers concernant le repository mais pas directement le code, càd la licence, le readme le gitignore et les images pour le wiki.
À part ça, un dossier est dédié à chacun des services nécessaires pour le projet :
- [web](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Arborescence#web) (Flask, interface frontend)
- [api](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Arborescence#api) (FastAPI, api backend)
- [caddy](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Arborescence#caddy) (caddy, reverse proxy)
Et finalement on trouve les fichiers docker-compose, pour pouvoir mettre en place ces services en une seule commande et de façon consistante sur tous les environnements.

## web
- Dockerfile : mets en place une image pouvant tourner le service dans ce dossier.
- templates : dossier contenant les fichiers HTML pour toutes les vues.
- static : dossier contenant les fichiers statiques nécessaires pour le frontend (css, js, images...)
- requirements.txt : contient une liste des packages nécessaires par l'application python dans ce dossier.
- app.py : fichier principal du serveur web Flask, il aura juste a mettre en place les routes et fournir les pages HTML.

## api
- Dockerfile : mets en place une image pouvant tourner le service dans ce dossier.
- requirements.txt : contient une liste des packages nécessaires par l'application python dans ce dossier.
- alembic & alembic.ini : fichiers de configuration alembic.
- app.py : définis l'application FastAPI, avec la configuration basique.
- db.py : définis la connexion à la DB.
- models.py : définis les tables de la base de données et des classes pour y faire des requêtes, cf. [Diagramme DB](/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-DB)
- schemas.py : définis les structures pour les input/output de l'API, cf. [Diagramme UML](/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-UML)
- main.py : fichier principal du serveur web FastAPI, mettra en place les routes en se servant des structures des fichiers précédents.
## caddy
- Dockerfile : mets en place une image pouvant tourner le service dans ce dossier.
- Caddyfile : fichier de configuration caddy.
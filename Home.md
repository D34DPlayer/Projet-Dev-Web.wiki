## Liens utiles
Github : https://github.com/D34DPlayer/Projet-Dev-Web

Wiki : https://github.com/D34DPlayer/Projet-Dev-Web/wiki

Github Projects (Trello) : https://github.com/D34DPlayer/Projet-Dev-Web/projects

Clockify : https://clockify.me/projects/601eeb2b8dab8b4dfaea50dd/edit

URL: [boucherie.tk](http://boucherie.tk)

Vidéo présentation : TODO

## Index

- [Description projet](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Description)
- [Description client + interactions](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Client)
- [User Stories triées](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/User-Stories)
- [Arborescence](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Arborescence)
- [Organisation API](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Organisation-API)
- [Diagramme UML](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-UML)
- [Diagramme DB](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-DB)
- [Comment installer](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Comment-installer)
- [Utilisation GitHub](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Utilisation-GitHub)
- [Testing](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Testing)
- [Sécurité](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Securite)
- [Travail en équipe](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Travail-en-equipe)
- [Cadre légal](https://github.com/D34DPlayer/Projet-Dev-Web/wiki/Cadre-legal)

## Technologies utilisées

### Frontend
- Flask : Serveur web pour fournir les pages et ressources. Vu que l'API se chargera du gros du travail et que le framework JS se chargera d'interagir avec cette API, le serveur web n'a pas besoin d'être compliqué, donc un micro-framework dans le langage que l'on maîtrise le mieux est devenu notre premier choix.
- Framework js frontend : À choisir (React, Vue?)
- Framework style :  À choisir (Bootstrap, Materialize?)
### Backend
- Postgresql : Base de données relationnelle, très performante, avec des fonctionnalités très intéressantes et surtout une très bonne intégration dans le langage du backend (python).
- FastAPI : Serveur web qui se chargera de l'API, étant centré API, on obtient des avantages par rapport à un serveur web lambda : vitesse, documentation automatique, possibilité d'avoir plusieurs versions de l'API disponibles en même temps. Il a aussi l'avantage d'utiliser des fonctionnalités avancées python tel que les decorateurs, les coroutines et les annotations de type. 
### Autre
- Docker + docker-compose : Pour faciliter la tâche de développement en équipe avec des OS et environnements différents, on a choisi d'utiliser docker pour tous avoir le même environnement de travail, ceci facilitera aussi énormément le testing et déploiements automatiques. Vu qu'on aura besoin de plusieurs services en même temps (flask, fastapi, db, reverse proxy) on utilise aussi docker-compose pour les lancer tous et les mettre en relation les uns aux autres.
- Caddy : On utilise un reverse proxy pour avoir sur le même port pour accès à frontend et à l'API, pour cela Caddy a été notre choix pour sa facilité de configuration et mise en place de l'HTTPS avec LetsEncrypt
- Alembic : Pour gérer les migrations de base de données.

## Réferences utilisées

- [Utilisation de FastAPI avec une base de donées et docker](https://ahmed-nafies.medium.com/fastapi-with-sqlalchemy-postgresql-and-alembic-and-of-course-docker-f2b7411ee396)
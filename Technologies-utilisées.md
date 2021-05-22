## Technologies utilisées
### Backend
#### Postgresql
Vu que l'information que l'on compte utiliser aura un format bien précis, il nous est plus intéressant d'utiliser une base de données relationnelle pour pouvoir être plus stricts avec les données à stocker et pouvoir mettre des validations côté DB. D'autres fonctionnalités des DB SQL que l'on utilisera sont les foreign keys, JOIN et transactions pour mettre en lien les différents types de données et rendre atomique une série d'actions, avec la possibilité de rollback.

On a donc dû choisir entre MySQL et Postgres, étant les deux db relationnelles les plus utilisées, on a fini par choisir Postgres pour les raisons suivantes : 
- Data types avancés : Postgres prend en charge les types de MySQL et ajoute des types plus avancés tels que du JSON, des Array d'autres types. Alors que pour avoir une rélation 1-N il faudrait normalement faire une table supplémentaire.

- Réplication : Postgres permet d'avoir 2 ou plus DB répliquées, pour avoir du load-balancing et de la redondance.

- Performance en concurrence : Postgres est optimisé pour effectuer des requêtes en parallèle, notamment en lecture grâce aux index. Vu que sur une app web, on aura des connexions simultanées pour chaque utilisateur, cette optimisation est très nécessaire.

- Intégration dans python (async) : Python a une libraire codée en Cython qui implémente les interactions avec l'API postgres de façon asynchrone [asyncpg](https://github.com/MagicStack/asyncpg). FastAPI, notre backend, est optimisé pour travailler en asynchrone, pour pouvoir gérer les requêtes simultanément. MySQL n'a pas cette intégration et donc à chaque intéraction avec la DB, FastAPI devra "attendre" que l'opération soit executée avant de passer à autre chose.

- Légèreté & performances: une base de donnée légère est plus adaptée à notre client et à l'hébergement partagé. Postgres est moins gourmand que ses concurrents, à la fois pour la RAM et également pour le CPU. Malgré une basse consommation de RAM, il reste très puissant comparé à MySQL. [source](https://itnext.io/benchmark-databases-in-docker-mysql-postgresql-sql-server-7b129368eed7)

### Autre
- Docker + docker-compose : Pour faciliter la tâche de développement en équipe avec des OS et environnements différents, on a choisi d'utiliser docker pour tous avoir le même environnement de travail, ceci facilitera aussi énormément le testing et déploiements automatiques. Vu qu'on aura besoin de plusieurs services en même temps (flask, fastapi, db, reverse proxy) on utilise aussi docker-compose pour les lancer tous et les mettre en relation les uns aux autres.
- Caddy : On utilise un reverse proxy pour avoir sur le même port pour accès à frontend et à l'API, pour cela Caddy a été notre choix pour sa facilité de configuration et mise en place de l'HTTPS avec LetsEncrypt
- Alembic : Pour gérer les migrations de base de données.
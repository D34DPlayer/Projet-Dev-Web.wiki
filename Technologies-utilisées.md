## Technologies utilisées
### Autre
- Docker + docker-compose : Pour faciliter la tâche de développement en équipe avec des OS et environnements différents, on a choisi d'utiliser docker pour tous avoir le même environnement de travail, ceci facilitera aussi énormément le testing et déploiements automatiques. Vu qu'on aura besoin de plusieurs services en même temps (flask, fastapi, db, reverse proxy) on utilise aussi docker-compose pour les lancer tous et les mettre en relation les uns aux autres.
- Caddy : On utilise un reverse proxy pour avoir sur le même port pour accès à frontend et à l'API, pour cela Caddy a été notre choix pour sa facilité de configuration et mise en place de l'HTTPS avec LetsEncrypt
- Alembic : Pour gérer les migrations de base de données.
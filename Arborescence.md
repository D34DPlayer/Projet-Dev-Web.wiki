```
├── .env.example  # Fichier exemple avec les variables ENV nécessaires au docker-compose
├── .github/workflows/CICD.yml  # Action GitHub testing + déploiement
├── LICENSE  # License du projet
├── Makefile  # Makefile contenant des "raccourcis" pour des actions commmunes dans notre projet
├── api
│   ├── Dockerfile  # Définition de l'image Docker API
│   ├── alembic  # Là où les revisions alembic sont stockées
│   ├── alembic.ini  # Configuration alembic
│   ├── app.py  # Initialisation de l'app FastAPI
│   ├── db.py  # Connexion à la DB
│   ├── main.py  # Mise en place de l'app FastAPI + lancement
│   ├── models.py  # Modèles DB pour SQLAlchemy et Alembic
│   ├── requirements.txt  # Packages nécessaires à l'API
│   ├── routers  # Dossier avec les routes API, séparées par section
│   ├── schemas.py  # Schémas pour faire abstraction des tables DB derrière
│   └── tests
│       ├── api  # Tests d'intégration de l'API
│       ├── test_schemas.py  # Tests des schémas
│       └── test_schemas_orm.py  # Tests des intéractions avec la DB
├── caddy
│   ├── Caddyfile  # Fichier de configuration Caddy
│   └── Dockerfile  # Définition de l'image Docker Caddy
├── docker-compose.prod.yml  # Docker-compose de production
├── docker-compose.test.yml  # Docker-compose de production
├── docker-compose.yml  # Docker-compose de développement
└── web 
    ├── Dockerfile  # Définition de l'image Docker Frontend en production
    ├── Dockerfile.dev  # Définition de l'image Docker Frontend en développement
    ├── babel.config.js  # Configuration Babel
    ├── jest.config.js  # Configuration Jest
    ├── nginx.conf  # Configuration Nginx
    ├── package.json  # Liste des packages nécessaires au frontend
    ├── public
    │   ├── favicon.ico  # Icône du site
    │   └── index.html  # HTML de base
    ├── src
    │   ├── App.vue  # Component de base du frontend
    │   ├── app.scss  # Style du frontnend
    │   ├── assets  # Images nécessaires au frontend
    │   ├── components  # Dossier contenant tous les components Vue du frontend.
    │   ├── main.js  # Initialisation de Vue et de ses plugins.
    │   ├── router/index.js  # Configuration vue-router
    │   ├── store  # Configuration Vuex
    │   └── views  # Dossier contenant toutes les pages du frontend.
    ├── tests
    │   ├── e2e  # Configuration tests e2e
    │   └── unit  # Dossier contenant les tests unitaires du frontend.
    └── vue.config.js  # Configuration Vue.
```
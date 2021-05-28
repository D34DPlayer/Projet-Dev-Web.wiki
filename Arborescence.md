```
├── .env.example  # Fichier exemple avec les variables ENV nécessaires au docker-compose.
├── .github/workflows/CICD.yml  # Action GitHub testing + déploiement.
├── LICENSE  # License du projet
├── Makefile  # Makefile contenant des "raccourcis" pour des actions commmunes dans notre projet.
├── api
│   ├── Dockerfile  # Définition de l'image Docker API
│   ├── alembic  # Là où les revisions alembic sont stockées
│   ├── alembic.ini  # Configuration alembic
│   ├── app.py  # Initialisation de l'app FastAPI
│   ├── db.py  # Connexion à la DB
│   ├── main.py  # Mise en place de l'app FastAPI + lancement
│   ├── models.py  # Modèles DB pour SQLAlchemy et Alembic
│   ├── requirements.txt  # Packages nécessaires à l'API
│   ├── routers  # Dossier
│   ├── schemas.py
│   └── tests
│       ├── api
│       │   ├── conftest.py
│       │   ├── test_contact.py
│       │   ├── test_horaire.py
│       │   ├── test_products.py
│       │   ├── test_token.py
│       │   └── test_users.py
│       ├── test_schemas.py
│       └── test_schemas_orm.py
├── caddy
│   ├── Caddyfile
│   └── Dockerfile
├── docker-compose.prod.yml
├── docker-compose.test.yml
├── docker-compose.yml
├── images
│   ├── maquette-detail-produit.png
│   ├── maquette-liste-produits-admin.png
│   ├── maquette-liste-produits.png
│   └── maquette-panneau-admin.png
└── web
    ├── Dockerfile
    ├── Dockerfile.dev
    ├── README.md
    ├── babel.config.js
    ├── jest.config.js
    ├── nginx.conf
    ├── package-lock.json
    ├── package.json
    ├── public
    │   ├── favicon.ico
    │   └── index.html
    ├── src
    │   ├── App.vue
    │   ├── app.scss
    │   ├── assets
    │   │   ├── imageNotFound.jpg
    │   │   ├── list-icon.png
    │   │   └── logo.png
    │   ├── components
    │   │   ├── AddImageForm.vue
    │   │   ├── Carousel.vue
    │   │   ├── ContactAdmin.vue
    │   │   ├── ContactForm.vue
    │   │   ├── Footer.vue
    │   │   ├── HoraireForm.vue
    │   │   ├── HoraireTimePicker.vue
    │   │   ├── ItemList.vue
    │   │   ├── NavBar.vue
    │   │   ├── ProductForm.vue
    │   │   ├── ProductsAdmin.vue
    │   │   ├── UserForm.vue
    │   │   └── UsersAdmin.vue
    │   ├── main.js
    │   ├── router
    │   │   └── index.js
    │   ├── store
    │   │   ├── contact.js
    │   │   ├── horaire.js
    │   │   ├── index.js
    │   │   ├── products.js
    │   │   └── users.js
    │   └── views
    │       ├── About.vue
    │       ├── Admin.vue
    │       ├── Contact.vue
    │       ├── Home.vue
    │       ├── Login.vue
    │       ├── Logout.vue
    │       └── Products.vue
    ├── tests
    │   ├── e2e
    │   │   ├── custom-assertions
    │   │   │   └── elementCount.js
    │   │   ├── custom-commands
    │   │   │   ├── customExecute.js
    │   │   │   ├── openHomepage.js
    │   │   │   └── openHomepageClass.js
    │   │   ├── globals.js
    │   │   ├── page-objects
    │   │   │   └── homepage.js
    │   │   └── specs
    │   │       ├── test-with-pageobjects.js
    │   │       └── test.js
    │   └── unit
    │       ├── ItemList
    │       │   └── ItemList.spec.js
    │       ├── ProductForm.spec.js
    │       └── ProductsAdmin.spec.js
    └── vue.config.js
```
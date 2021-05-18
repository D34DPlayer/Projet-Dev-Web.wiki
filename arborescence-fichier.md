```
.
├── .env.example
├── .gitattributes
├── .github
│   └── workflows
│       └── CICD.yml
├── .gitignore
├── LICENSE
├── Makefile
├── README.md
├── api
│   ├── Dockerfile
│   ├── __init__.py
│   ├── alembic
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions
│   │       ├── 09ac3171ba17_ajout_categorie.py
│   │       ├── 346024548c1b_add_product_table.py
│   │       ├── 3b984a3b0939_horaire_table.py
│   │       ├── 53e9c36ef790_ajout_contact.py
│   │       ├── a6ac6640dc48_users_table.py
│   │       ├── b414a3bc46c0_ajout_du_stock.py
│   │       └── d2ed66fb264d_non_optional_fields_user_table.py
│   ├── alembic.ini
│   ├── app.py
│   ├── db.py
│   ├── main.py
│   ├── models.py
│   ├── requirements.txt
│   ├── routers
│   │   ├── __init__.py
│   │   ├── contact.py
│   │   ├── horaire.py
│   │   ├── products.py
│   │   └── users.py
│   ├── schemas.py
│   └── tests
│       ├── api
│       │   ├── conftest.py
│       │   ├── test_contact.py
│       │   ├── test_horaire.py
│       │   ├── test_products.py
│       │   ├── test_token.py
│       │   └── test_users.py
│       ├── test_schemas.py
│       └── test_schemas_orm.py
├── caddy
│   ├── Caddyfile
│   └── Dockerfile
├── docker-compose.prod.yml
├── docker-compose.test.yml
├── docker-compose.yml
├── images
│   ├── maquette-detail-produit.png
│   ├── maquette-liste-produits-admin.png
│   ├── maquette-liste-produits.png
│   └── maquette-panneau-admin.png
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
    │   ├── favicon.ico
    │   └── index.html
    ├── src
    │   ├── App.vue
    │   ├── app.scss
    │   ├── assets
    │   │   ├── imageNotFound.jpg
    │   │   ├── list-icon.png
    │   │   └── logo.png
    │   ├── components
    │   │   ├── AddImageForm.vue
    │   │   ├── Carousel.vue
    │   │   ├── ContactAdmin.vue
    │   │   ├── ContactForm.vue
    │   │   ├── Footer.vue
    │   │   ├── HoraireForm.vue
    │   │   ├── HoraireTimePicker.vue
    │   │   ├── ItemList.vue
    │   │   ├── NavBar.vue
    │   │   ├── ProductForm.vue
    │   │   ├── ProductsAdmin.vue
    │   │   ├── UserForm.vue
    │   │   └── UsersAdmin.vue
    │   ├── main.js
    │   ├── router
    │   │   └── index.js
    │   ├── store
    │   │   ├── contact.js
    │   │   ├── horaire.js
    │   │   ├── index.js
    │   │   ├── products.js
    │   │   └── users.js
    │   └── views
    │       ├── About.vue
    │       ├── Admin.vue
    │       ├── Contact.vue
    │       ├── Home.vue
    │       ├── Login.vue
    │       ├── Logout.vue
    │       └── Products.vue
    ├── tests
    │   ├── e2e
    │   │   ├── custom-assertions
    │   │   │   └── elementCount.js
    │   │   ├── custom-commands
    │   │   │   ├── customExecute.js
    │   │   │   ├── openHomepage.js
    │   │   │   └── openHomepageClass.js
    │   │   ├── globals.js
    │   │   ├── page-objects
    │   │   │   └── homepage.js
    │   │   └── specs
    │   │       ├── test-with-pageobjects.js
    │   │       └── test.js
    │   └── unit
    │       ├── ItemList
    │       │   └── ItemList.spec.js
    │       ├── ProductForm.spec.js
    │       └── ProductsAdmin.spec.js
    └── vue.config.js

```
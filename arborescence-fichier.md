```
|   .env
|   .env.example
|   .gitattributes
|   .gitignore
|   docker-compose.prod.yml
|   docker-compose.test.yml
|   docker-compose.yml
|   LICENSE
|   Makefile
|   README.md
|
+---.github
|   \---workflows
|           CICD.yml
|
+---.idea
|   |   .gitignore
|   |   misc.xml
|   |   modules.xml
|   |   Projet-Dev-Web.iml
|   |   vcs.xml
|   |   workspace.xml
|   |
|   \---inspectionProfiles
|           profiles_settings.xml
|           Project_Default.xml
|
+---api
|   |   .coveragerc
|   |   alembic.ini
|   |   app.py
|   |   db.py
|   |   Dockerfile
|   |   main.py
|   |   models.py
|   |   requirements.txt
|   |   schemas.py
|   |   __init__.py
|   |
|   +---alembic
|   |   |   env.py
|   |   |   script.py.mako
|   |   |
|   |   +---versions
|   |   |   |   09ac3171ba17_ajout_categorie.py
|   |   |   |   2ceb1569205f_add_comments_table.py
|   |   |   |   346024548c1b_add_product_table.py
|   |   |   |   3b984a3b0939_horaire_table.py
|   |   |   |   a6ac6640dc48_users_table.py
|   |   |   |   b414a3bc46c0_ajout_du_stock.py
|   |   |   |   d2ed66fb264d_non_optional_fields_user_table.py
|   |   |   |
|   |   |   \---__pycache__
|   |   |           09ac3171ba17_ajout_categorie.cpython-39.pyc
|   |   |           2ceb1569205f_add_comments_table.cpython-39.pyc
|   |   |           346024548c1b_add_product_table.cpython-39.pyc
|   |   |           3b984a3b0939_horaire_table.cpython-39.pyc
|   |   |           a6ac6640dc48_users_table.cpython-39.pyc
|   |   |           b414a3bc46c0_ajout_du_stock.cpython-39.pyc
|   |   |           d2ed66fb264d_non_optional_fields_user_table.cpython-39.pyc
|   |   |
|   |   \---__pycache__
|   |           env.cpython-39.pyc
|   |
|   +---routers
|   |   |   comments.py
|   |   |   horaire.py
|   |   |   products.py
|   |   |   users.py
|   |   |   __init__.py
|   |   |
|   |   \---__pycache__
|   |           comments.cpython-39.pyc
|   |           horaire.cpython-39.pyc
|   |           messages.cpython-39.pyc
|   |           products.cpython-39.pyc
|   |           users.cpython-39.pyc
|   |           __init__.cpython-39.pyc
|   |
|   +---tests
|   |   |   test_schemas.py
|   |   |   test_schemas_orm.py
|   |   |
|   |   \---api
|   |           conftest.py
|   |           test_horaire.py
|   |           test_products.py
|   |           test_token.py
|   |           test_users.py
|   |
|   \---__pycache__
|           app.cpython-39.pyc
|           db.cpython-39.pyc
|           main.cpython-39.pyc
|           models.cpython-39.pyc
|           schemas.cpython-39.pyc
|           __init__.cpython-39.pyc
|
+---caddy
|       Caddyfile
|       Dockerfile
|
+---images
|       maquette-detail-produit.png
|       maquette-liste-produits-admin.png
|       maquette-liste-produits.png
|       maquette-panneau-admin.png
|
\---web
    |   .browserslistrc
    |   .dockerignore
    |   .eslintrc.js
    |   .gitignore
    |   babel.config.js
    |   Dockerfile
    |   Dockerfile.dev
    |   jest.config.js
    |   nginx.conf
    |   package-lock.json
    |   package.json
    |   README.md
    |   vue.config.js
    |
    +---public
    |       favicon.ico
    |       index.html
    |
    +---src
    |   |   app.scss
    |   |   App.vue
    |   |   main.js
    |   |
    |   +---assets
    |   |       imageNotFound.jpg
    |   |       list-icon.png
    |   |       logo.png
    |   |
    |   +---components
    |   |       Carousel.vue
    |   |       ContactForm.vue
    |   |       Footer.vue
    |   |       HoraireForm.vue
    |   |       HoraireTimePicker.vue
    |   |       ItemList.vue
    |   |       NavBar.vue
    |   |       ProductForm.vue
    |   |       ProductsAdmin.vue
    |   |       UserForm.vue
    |   |       UsersAdmin.vue
    |   |
    |   +---router
    |   |       index.js
    |   |
    |   +---store
    |   |       comments.js
    |   |       horaire.js
    |   |       index.js
    |   |       products.js
    |   |       users.js
    |   |
    |   \---views
    |           About.vue
    |           Admin.vue
    |           Comments.vue
    |           Contact.vue
    |           Home.vue
    |           Login.vue
    |           Logout.vue
    |           Products.vue
    |
    \---tests
        +---e2e
        |   |   .eslintrc.js
        |   |   globals.js
        |   |
        |   +---custom-assertions
        |   |       elementCount.js
        |   |
        |   +---custom-commands
        |   |       customExecute.js
        |   |       openHomepage.js
        |   |       openHomepageClass.js
        |   |
        |   +---page-objects
        |   |       homepage.js
        |   |
        |   \---specs
        |           test-with-pageobjects.js
        |           test.js
        |
        \---unit
            |   ProductForm.spec.js
            |   ProductsAdmin.spec.js
            |
            \---ItemList
                    ItemList.spec.js

```
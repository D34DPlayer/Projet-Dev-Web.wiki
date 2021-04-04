Des images docker sont utilisées pour les différents micro services, ceci pour faciliter l'installation en développement et en production et pour laisser la porte ouverte pour les différents outils d'orchestration.

# Prérequis
- Docker
- docker-compose
- git ou le zip avec les fichiers du repository
- node, seulement en developpement

# Développement
Pour mettre en place l'environnement de développement de zéro :

1. Git clone ce repository, ou à défaut avoir un dossier avec le contenu de ce repository, et y rentrer.

2. Créer un .env avec le .env.example (`cp .env.example .env`) et y changer les valeurs avec celles de l'environnement, les variables sont les suivantes :
    - DB_NAME, DB_USER et DB_PASS : Identifiants de la db postgres
    - WEB_PORT : Le port sur lequel on pourra atteindre le site dans le hôte
    - SECRET_KEY : Clé utilisée pour crypter les JWT (`openssl rand -hex 32` pour générer une nouvelle)

3. Maintenant faut créer les images, pour ça suffit de lancer `docker-compose -p devweb build`, le `-p devweb` donne un nom au projet, ça peut être changé mais ça doit rester consistant.
Le build prend un petit temps la première fois, mais il ne faudra le faire que une seule fois en développement.

4. Vu qu'en développement, nos images utilisent les fichiers dans notre hôte pour l'hot reload, il faut installer les modules node pour le frontend avec `cd web && npm i`

5. Maintenant pour tout lancer, dans le dossier principal, `docker-compose p devweb up -d`, avec le même `-p` que l'étape précédente.

6. Pour arrêter les services suffit de faire `docker-compose p devweb down` et refaire l'étape 5 pour les relancer.

## DB
Avec une nouvelle db, il faut mettre en place les tables et ajouter un utilisateur admin (il faut que les services soit en execution) : 

1. `docker-compose -p devweb exec --workdir /api api alembic upgrade head`, crée les tables en fonction de l'ORM api.
2. `docker-compose -p devweb exec db psql -U $DB_USER $DB_NAME -c "INSERT INTO users (userna      me, email, hashed_password) VALUES ('admin', 'admin@boucherie.tk', '$2b$12$FmDC      DxROtlOb8vNdYSf0nOcoKv67ez1q2w4mWC.DeOSnm5JwpdpbW');""`, ici il faut remplacer les $... avec les valeurs du .env, postgres pour les deux par défaut. Ceci crée un user `admin` avec le mdp `superpassword`.

# Production
En production faut juste sauter l'étape 4 et modifier un peu les différentes commandes `docker-compose` pour désactiver les aides de développement, partout ou il y a un `docker-compose` suffit de l'échanger par un `docker-compose -f docker-compose.prod.yml`.
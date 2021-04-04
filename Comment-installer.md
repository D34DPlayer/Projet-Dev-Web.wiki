Des images docker sont utilisées pour les différents micro services, ceci pour faciliter l'installation en développement et en production et pour laisser la porte ouverte pour les différents outils d'orchestration.

# Prérequis
- Docker
- docker-compose
- git ou le zip avec les fichiers du repository

# Développement
Pour mettre en place l'environnement de développement de zéro :

1. Git clone ce repository, ou à défaut avoir un dossier avec le contenu de ce repository, et y rentrer.

2. Créer un .env avec le .env.example (`cp .env.example .env`) et y changer les valeurs avec celles de l'environnement, les variables sont les suivantes :
    - DB_NAME, DB_USER et DB_PASS : Identifiants de la db postgres
    - WEB_PORT : Le port sur lequel on pourra atteindre le site dans le hôte
    - FLASK_ENV : Nom de domain pour atteindre le site
    - SECRET_KEY : Clé utilisée pour crypter les JWT (`openssl rand -hex 32` pour générer une nouvelle)

3. Maintenant faut créer les images, pour ça suffit de lancer `docker-compose -p devweb build`, le `-p devweb` donne un nom au projet, ça peut être changé mais ça doit rester consistant.
Le build prend un petit temps la première fois, mais il ne faudra le faire que une seule fois en développement.

4. Maintenant pour tout lancer, `docker-compose p devweb up -d`, avec le même `-p` que l'étape précédente.

5. Pour arrêter les services suffit de faire `docker-compose p devweb down` et refaire l'étape 4 pour les relancer.

# Développement
En production faut juste modifier un peu les différentes commandes `docker-compose` pour désactiver les aides de développement, partout ou il y a un `docker-compose` suffit de l'échanger par un `docker-compose -f docker-compose.prod.yml`.
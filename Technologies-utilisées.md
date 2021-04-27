## Technologies utilisées

### Frontend
#### Vue
Pour notre framework frontend, on hésitait entre Vue et React, et on a fini par choisir Vue pour les raisons suivantes:
**Syntaxe**
 - La syntaxe en Vue est plus propre, par exemple, si on veut faire une liste d'éléments (qu'on fera très souvent pour ce projet) on a ceci:
```
React
<ul>
  {
    dataArray.map(data,i)=> <li key={i}>{data}</li>)
  }
</ul>

Vue
<ul>
	<li v-for="(data,i) in data" :key="i">
		{{data}}
	</li>
</ul>
```
- Dans Vue on fait une claire distinction entre les parties script, html et css alors que dans react tout est un peu mélangé dans une seule classe par composant.
- Vue lie l'affichage à des variables javascript, il est donc très simple d’interagir avec sans avoir à modifier le view model.
- Les évènements sont très faciles à gérer avec Vue, par exemple pour le clic sur un élément, il suffit d'ajouter la propriété `@click="method"`
- Dans ce projet, notamment pour la partie "Panier", le frontend devra faire constamment des calculs pour connaître par exemple le total ou autres valeurs, dans react il y a moyen de faire ça avec Memo, mais les valeurs computed de Vue sont plus simple à utiliser et font le même job.
- Les composants, même si aussi présents dans React, sont très simples et propres à utiliser dans Vue, dans ce projet il seront très utiles car on aura souvent à les répéter dans des listes dynamiques, ou les mettre ensemble les uns à côté des autres (interface d'administration).
- L'affichage conditionnel est difficile et pas clair à lire dans un composant React, il faut soit utiliser une sous-fonction de render, soit des opérateurs ternaires ou autres, alors que dans Vue on a juste à utiliser `v-if`. Dans ce projet, l'administrateur du site pourra voir plus de choses que les utilisateurs normaux, donc cette fonctionnalité sera indispensable.

#### Framework style
Pour notre framework style, nous allons utilisée Bootstrap-vue, car il est compatible avec Vue, il fournit un style bootstrap et permet de rendre le site responsive.

### Backend
#### Postgresql
Vu que l'information que l'on compte utiliser aura un format bien précis, il nous est plus intéressant d'utiliser une base de données relationnelle pour pouvoir être plus stricts avec les données à stocker et pouvoir mettre des validations côté DB. D'autres fonctionnalités des DB SQL que l'on utilisera sont les foreign keys, JOIN et transactions pour mettre en lien les différents types de données et rendre atomique une série d'actions, avec la possibilité de rollback.

On a donc dû choisir entre MySQL et Postgres, étant les deux db relationnelles les plus utilisées, on a fini par choisir Postgres pour les raisons suivantes : 
- Data types avancés : Postgres prend en charge les types de MySQL et ajoute des types plus avancés tels que du JSON, des Array d'autres types. Alors que pour avoir une rélation 1-N il faudrait normalement faire une table supplémentaire.

- Réplication : Postgres permet d'avoir 2 ou plus DB répliquées, pour avoir du load-balancing et de la redondance.

- Performance en concurrence : Postgres est optimisé pour effectuer des requêtes en parallèle, notamment en lecture grâce aux index. Vu que sur une app web, on aura des connexions simultanées pour chaque utilisateur, cette optimisation est très nécessaire.

- Intégration dans python (async) : Python a une libraire codée en Cython qui implémente les interactions avec l'API postgres de façon asynchrone [asyncpg](https://github.com/MagicStack/asyncpg). FastAPI, notre backend, est optimisé pour travailler en asynchrone, pour pouvoir gérer les requêtes simultanément. MySQL n'a pas cette intégration et donc à chaque intéraction avec la DB, FastAPI devra "attendre" que l'opération soit executée avant de passer à autre chose.

- Légèreté & performances: une base de donnée légère est plus adaptée à notre client et à l'hébergement partagé. Postgres est moins gourmand que ses concurrents, à la fois pour la RAM et également pour le CPU. Malgré une basse consommation de RAM, il reste très puissant comparé à MySQL. [source](https://itnext.io/benchmark-databases-in-docker-mysql-postgresql-sql-server-7b129368eed7)

#### FastAPI
Serveur web qui se chargera de l'API, étant centré API, on obtient des avantages par rapport à un serveur web lambda : [vitesse](https://www.techempower.com/benchmarks/#section=data-r0&hw=ph&test=query&l=v2qiv3-db&a=2), documentation automatique, possibilité d'avoir plusieurs versions de l'API disponibles en même temps. Il a aussi l'avantage d'utiliser des fonctionnalités avancées python tel que les décorateurs, les coroutines et les annotations de type et fournir des facilités pour la mise en place de la sécurité avec des standards tels que OAuth2, OpenID Connect et OpenID. 
### Autre
- Docker + docker-compose : Pour faciliter la tâche de développement en équipe avec des OS et environnements différents, on a choisi d'utiliser docker pour tous avoir le même environnement de travail, ceci facilitera aussi énormément le testing et déploiements automatiques. Vu qu'on aura besoin de plusieurs services en même temps (flask, fastapi, db, reverse proxy) on utilise aussi docker-compose pour les lancer tous et les mettre en relation les uns aux autres.
- Caddy : On utilise un reverse proxy pour avoir sur le même port pour accès à frontend et à l'API, pour cela Caddy a été notre choix pour sa facilité de configuration et mise en place de l'HTTPS avec LetsEncrypt
- Alembic : Pour gérer les migrations de base de données.
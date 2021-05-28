# FastAPI
Serveur web qui se chargera de l'API, étant centré API, on obtient des avantages par rapport à un serveur web lambda : 
- [vitesse](https://www.techempower.com/benchmarks/#section=data-r0&hw=ph&test=query&l=v2qiv3-db&a=2),
- documentation automatique (disponible sur https://boucherie.tk/api/docs),
- possibilité d'avoir plusieurs versions de l'API disponibles en même temps.

Il a aussi l'avantage d'utiliser des fonctionnalités avancées python tel que les décorateurs, les coroutines et les annotations de type et fournir des facilités pour la mise en place de la sécurité avec des standards tels que OAuth2, OpenID Connect et OpenID. 

# Caddy
Reverse proxy qui se charge de rediriger le trafic vers la bonne ressource: l'api, le frontend ou les fichiers statique. Il a plusieurs avantages:
- la configuration est très simple et très complète.
- il crée et renouvelle automatiquement les certificats https.

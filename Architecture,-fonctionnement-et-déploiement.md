# [Arborescence](/D34DPlayer/Projet-Dev-Web/wiki/Arborescence)
# Architecture
Nous avons décidé d'utiliser Docker pour mettre en place notre projet, car on aura des services distincts et Docker nous permet de les isoler et mettre en lien avec l'aide de Docker-compose.
## Services
![Schéma](https://i.goopics.net/GlnvK.png)
### DB
Service qui contiendra les informations à stocker par l'application et ne sera accessible que par l'API.
### API
Service qui interagira avec la DB et fournira une interface pour tous les actions que les utilisateurs peuvent faire.
### Frontend
Service que les utilisateurs verront, il représente le site et fournira accès aux méthodes de l'API avec une interface soignée.
### Reverse Proxy
Service qui sert de porte d'entrée à notre application, il nous permet d'avoir accès à l'API et le frontend sur le même port et de fournir l'HTTPS automatiquement avec l'aide de Let's Encrypt.
# [Déploiement](/D34DPlayer/Projet-Dev-Web/wiki/Docker)
# Choix serveur
Nous avons 3 possibilité pour héberger le site web:
- VPS
- hébergement local
- système d'orchestration couple a une base de donnée PostgreSQL

## vps
### avantage:
- ressource et performance garantis et consistante
- les maintenance ce font par les entreprises de vps
### inconvenient:
- souvent cher

## herbergement local
### avantage:
- moins cher que le vps
### inconvenient:
- maintenance doit être fais nous même
- besoin de bcp de connaissance pour tout gérer pas a la portée de tous.

## système d'orchestration couple a une base de donnée PostgreSQL
### advantage:
- facturer par les ressource utiliser
### inconvenient:
- facturer pour la base de donnée 

Nous allons choisir le vps pour sa simplicité de maintenance, mais aussi pour la garantis des ressource et des performances.

***
source:
* https://pctechmag.com/2021/05/vps-advantages-and-disadvantages/
# Organisation API
Dans cette section, on regroupera les différentes fonctionnalités nécessaires sur l'API, avec l'US concernée, une description des input/output et avec déjà peut-être une route. Pour les input/output cf. [Diagramme UML](/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-UML)

|http method | path | Issue | Description | Input | Output |
|:----:|:----:|:-----:|:-----------:|:-----:|:------:|
| GET | /products | [#7](/D34DPlayer/Projet-Dev-Web/issues/7) | Retourne un liste de produits, avec les filtres reçus en input | Filter[Product] | List[Product] |
| POST | /products | [#1](/D34DPlayer/Projet-Dev-Web/issues/1) | Permet d'ajouter un produit à la liste | Product + Token admin (session?) | Product créé ou erreur |
| GET | /products/\<id\> | [#16](/D34DPlayer/Projet-Dev-Web/issues/16) | Retourne toutes les informations pour le produit avec l'id fourni | X | Product ou erreur |
| DELETE | /products/\<id\> | [#3](/D34DPlayer/Projet-Dev-Web/issues/3) | Efface de le produit avec l'id fourni | Token admin (session?) | Product effacé ou erreur |
| UPDATE | /products/\<id\> | [#2](/D34DPlayer/Projet-Dev-Web/issues/2) | Modifie les informations d'un produit existant | Product + Token admin (session?) | Product modifié ou erreur |
| UPDATE | /products/\<id\>/visibility | [#4](/D34DPlayer/Projet-Dev-Web/issues/4) | Rends (in)visible le produit avec l'id fourni | Token admin (session?) + { visibility: boolean }| Product mis à jour ou erreur |

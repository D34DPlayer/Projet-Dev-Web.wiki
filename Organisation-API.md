# Organisation API
Dans cette section, on regroupera les différentes fonctionnalités nécessaires sur l'API, avec l'US concernée, une description des input/output et avec déjà peut-être une route. Pour les input/output cf. [Diagramme UML](/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-UML)

| path | Issue | Description | Input | Output |
|:----:|:-----:|:-----------:|:-----:|:------:|
| /products | [#7](/D34DPlayer/Projet-Dev-Web/issues/7) | Retourne un liste de produits, avec les filtres reçus en input | Filter[Product] | List[Product] |
| /products/add | [#1](/D34DPlayer/Projet-Dev-Web/issues/1) | Permet d'ajouter un produit à la liste | Product + Token admin (session?) | Product créé ou erreur |
| /products/\<id\> | [#16](/D34DPlayer/Projet-Dev-Web/issues/16) | Retourne toutes les informations pour le produit avec l'id fourni | X | Product ou erreur |
| /products/\<id\>/delete | [#3](/D34DPlayer/Projet-Dev-Web/issues/3) | Efface de le produit avec l'id fourni | Token admin (session?) | Product effacé ou erreur |
| /products/\<id\>/edit | [#2](/D34DPlayer/Projet-Dev-Web/issues/2) | Modifie les informations d'un produit existant | Product + Token admin (session?) | Product modifié ou erreur |
| /products/\<id\>/show | [#4](/D34DPlayer/Projet-Dev-Web/issues/4) | Rends visible le produit avec l'id fourni | Token admin (session?) | Product rendu visible ou erreur |
| /products/\<id\>/hide | [#4](/D34DPlayer/Projet-Dev-Web/issues/4) | Rends invisible le produit avec l'id fourni | Token admin (session?) | Product rendu invisible ou erreur |

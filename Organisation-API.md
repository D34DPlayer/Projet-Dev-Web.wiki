# Organisation API
Dans cette section, on regroupera les différentes fonctionnalités nécessaires sur l'API, avec l'US concernée, une description des input/output et avec déjà peut-être une route. Pour les input/output cf. Schemas.

| path | Issue | Description | Input | Output |
|:----:|:-----:|:-----------:|:-----:|:------:|
| /products | #7 | Retourne un liste de produits, avec les filtres reçus en input | Filtre[Produit] | Liste[Produit] |
| /products/add | #1 | Permet d'ajouter un produit à la liste | Produit | HTTP code pour résultat et si succès, le Produit créé |
|  |  |  |  |  |
|  |  |  |  |  |
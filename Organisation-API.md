# Organisation API
Dans cette section, on regroupera les différentes fonctionnalités nécessaires sur l'API, avec l'US concernée, une description des input/output et avec déjà peut-être une route. Pour les input/output cf. [Diagramme UML](/D34DPlayer/Projet-Dev-Web/wiki/Diagramme-UML)

|http method | path | Issue | Description | Input | Output |
|:----:|:----:|:-----:|:-----------:|:-----:|:------:|
| GET | /products | [#7](/D34DPlayer/Projet-Dev-Web/issues/7) | Retourne un liste de produits, avec les filtres reçus en input | Filter[Product] | List[Product] |
| POST | /products | [#1](/D34DPlayer/Projet-Dev-Web/issues/1) | Permet d'ajouter un produit à la liste | Product + Token admin | Product créé ou erreur |
| GET | /products/{id} | [#16](/D34DPlayer/Projet-Dev-Web/issues/16) | Retourne toutes les informations pour le produit avec l'id fourni | id | Product ou erreur |
| DELETE | /products/{id} | [#3](/D34DPlayer/Projet-Dev-Web/issues/3) | Efface de le produit avec l'id fourni | id + Token admin | Product effacé ou erreur |
| PUT | /products/{id} | [#2](/D34DPlayer/Projet-Dev-Web/issues/2) | Modifie les informations d'un produit existant | id + Product + Token admin | Product modifié ou erreur |
| PUT | /products/{id}/visibility | [#4](/D34DPlayer/Projet-Dev-Web/issues/4) | Rends (in)visible le produit avec l'id fourni | id + Token admin + `{ visibility: boolean }` | Product mis à jour ou erreur |
| GET | /users | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Obtenir une liste des utilisateurs | token admin | Liste[User] |
| POST | /users | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Créer un nouvel utilisateur | User + token admin | User si créé, 400 si déjà existant |
| GET | /users/{username} | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Obtenir un utilisateur existant | token admin | User si existant, 404 si pas trouvé |
| GET | /users/me | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Obtenir l'utilisateur connecté | token admin | User si connecté |
| PUT | /users/{username} | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Mettre à jour un utilisateur | User + token admin | User modifié ou 404 si pas trouvé |
| DELETE | /users/{username} | [#56](/D34DPlayer/Projet-Dev-Web/issues/56) | Effacer un utilisateur | token admin | User effacé ou 404 si pas trouvé |
| GET | /horaire | [#72](/D34DPlayer/Projet-Dev-Web/issues/72) | Obtenir l'horaire | - | Horaire
| PUT | /horaire | [#72](/D34DPlayer/Projet-Dev-Web/issues/72) | Obtenir l'horaire | Horaire | Horaire modifié

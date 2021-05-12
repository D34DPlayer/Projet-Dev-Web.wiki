## Rapports de sécurité

https://www.immuniweb.com/websec/boucherie.tk/Tb1YmP8e/

<details>
  <summary>Rapport Wapiti</summary>

  ![wapiti](https://media.discordapp.net/attachments/807253327082684454/841780053670625331/Screen_Shot_2021-05-12_at_22.51.56.png)

</details>

## sécurité serveur
- https actif 
- let's encrypt (outils pour fournir le https)
- firewall



## sécurité logicielle
- sql alchimy satanise nos requêtes sql.
- pour éviter le XSS on a une CORS Policy mise en place. (dans FastAPI par défaut)
- rate limit sur l'API. Par défaut 60 requêtes par minutes


## sécurité DB
- non accessible depuis l'extérieur, et la db est seulement accessible depuis le container api.

## Bonus: Compromettre le système d'un autre groupe

### Etape 1: vérification des ports
Tout d'abord, j'ai vérifier si certains ports étaient ouvert sur leur VPS à l'aide de nmap.<br>
![nmap](https://media.discordapp.net/attachments/807253327082684454/841786138070089728/hack-nmap.png)<br>
On peut voir que le port `3306` est ouvert. Il s'agit du port par défaut de MySql.

### Etape 2: trouver les identifiants de connexion
Pour trouver l'utilisateur et le mot de passe, j'ai été explorer leur GitHub. Après quelques recherches, j'ai trouvé dans le fichier [`.env`](https://github.com/sebastienvolont/DEVIII-Gestionnaire_de_bibliotheque/blob/main/projet/.env) l'url de connexion à la db, qui contient le nom d'utilisateur `root`. Malheureusement, je n'ai pas trouvé de mot de passe.

### Etape 3: tentative de connexion
Je me suis dit qu'avec un nom d'utilisateur aussi "basique", le mot de passe le serait aussi. J'ai donc essayé le mot de passe `root`. <br>
![workbench](https://media.discordapp.net/attachments/807253327082684454/841786141798694982/hack-settings.png)
![password](https://cdn.discordapp.com/attachments/807253327082684454/841786139605467136/hack-password.png)<br>
Et à ma grande stupéfaction, ... ça a fonctionné !

### Etape 4: modification de la base de donnée
Aucun droit n'était encodé pour l'utilisateur. Il était donc possible de modifier/supprimer des données dans la db.<br>
![ack](https://media.discordapp.net/attachments/807253327082684454/841786136669192223/hack-insertion.png)
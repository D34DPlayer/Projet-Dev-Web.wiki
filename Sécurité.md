## Rapports de sécurité:

https://www.immuniweb.com/websec/boucherie.tk/Tb1YmP8e/

<details>
  <summary>Rapport Wapiti</summary>

![wapiti](https://media.discordapp.net/attachments/807253327082684454/841780053670625331/Screen_Shot_2021-05-12_at_22.51.56.png)

</details>

## Sécurité serveur:

### HTTPS
Nous utilisons caddy pour servir l'application en HTTPS, en redirigeant les requêtes HTTP vers l'HTTPS.
Caddy utilise lui Let's Encrypt pour demander un certificat pour le nom de domaine pour lequel il est configuré et commence à servir l'HTTPS une fois le certificat reçu.
Une fois le certificat expiré Caddy se charge aussi de le renouveler.

### Firewall
`iptables` est utilisé comme firewall sur le serveur hébergeant l'application.
Les configurations IPv4 et IPv6 se retrouvent [ici](/D34DPlayer/Projet-Dev-Web/tree/dev/firewall).

### Validation des ports
Pour vérifier que le firewall marche bien et que seulement les services que l'on veut sont exposés on peut : 
- Vérifier les ports qui écoutent dans le vps avec `sudo netstat -tnlup`.
- Scanner les ports disponibles dépuis un pc externe avec `sudo nmap -sU www.boucherie.tk` et `sudo nmap -sT www.boucherie.tk`

## Sécurité logicielle:

- sql alchemy "sanitize" nos requêtes sql.
- pour éviter le XSS on a une CORS Policy mise en place. (dans FastAPI par défaut)
- rate limit sur l'API. Par défaut 60 requêtes par minute.

## Sécurité DB:

- non accessible depuis l'extérieur, et la db est seulement accessible depuis le container api.
- le mots de passe et le nom de l'utilisateur par default on bien été modifier.


## Type de vulnérabilité:

#### SQL INJECTIONS:

L'injection SQL est un type de vulnérabilité de sécurité d'application Web dans laquelle un attaquant tente d'utiliser
le code d'application pour accéder ou corrompre le contenu de la base de données.

##### Contre mesure:

Nous utilisons un ORM (sql alchemy) qui s'occupe de empécher les injections SQL.

#### SCRIPTS CROSS SITE (XSS):

Les scripts intersites (XSS) ciblent les utilisateurs d'une application en injectant du code, généralement un script
côté client tel que JavaScript, dans la sortie d'une application Web. Le concept de XSS est de manipuler les scripts
côté client d'une application Web pour qu'ils s'exécutent de la manière souhaitée par l'attaquant. XSS permet aux
attaquants d'exécuter des scripts dans le navigateur de la victime qui peuvent détourner les sessions des utilisateurs,
dégrader les sites Web ou rediriger l'utilisateur vers des sites malveillants.

##### Contre mesure:

Nous utilisons VUE qui permet d'empêcher le script cross site car il "sanitize" l'entre de l'utilisateur.

#### BROKEN AUTHENTICATION & SESSION MANAGEMENT:

Broken authentication and session management englobent plusieurs problèmes de sécurité, tous liés au maintien de
l'identité d'un utilisateur. Si les informations d'authentification et les identifiants de session ne sont pas protégés
à tout moment, un attaquant peut détourner une session active et prendre l'identité d'un utilisateur.

##### Contre mesure:

Mettre en place des règles pour avoir des mots de passe fort (chiffre, majuscule, minuscule, caractères spéciaux,
minimum 10 caractères). Enregistrement des mots de passe hashés avec bcript. Les identifiants de sessions ne sont pas
exposés dans l'url. Les identifiants et mots de passe sont envoyés avec https.

#### INSECURE DIRECT OBJECT REFERENCES:

Insecure direct object reference se produit lorsqu'une application Web expose une référence à un objet d'implémentation
interne. Les objets d'implémentation internes comprennent des fichiers, des enregistrements de base de données, des
répertoires et des clés de base de données. Lorsqu'une application expose une référence à l'un de ces objets dans une
URL, les pirates peuvent la manipuler pour accéder aux données personnelles d'un utilisateur.

##### Contre mesure:
1) Caddy:
   Empêche le directory traversal
2) Docker:
   Même s'il y a un problème avec caddy, aucune information ne peut sortir des conteneurs docker. 

#### SECURITY MISCONFIGURATION:

Une mauvaise configuration de sécurité englobe plusieurs types de vulnérabilités toutes centrées sur un manque de
maintenance ou un manque d'attention à la configuration de l'application Web. Une configuration sécurisée doit être
définie et déployée pour l'application, les frameworks, le serveur d'applications, le serveur Web, le serveur de base de
données et la plate-forme. Une mauvaise configuration de la sécurité permet aux pirates d'accéder à des données ou à des
fonctionnalités privées et peut entraîner une compromission complète du système.

#### CROSS-SITE REQUEST FORGERY (CSRF):

La falsification de requête intersite (CSRF) est une attaque malveillante dans laquelle un utilisateur est amené à
effectuer une action qu'il n'avait pas l'intention de faire. Un site Web tiers enverra une demande à une application Web
contre laquelle un utilisateur est déjà authentifié (par exemple, sa banque). L'attaquant peut alors accéder aux
fonctionnalités via le navigateur déjà authentifié de la victime. Les cibles incluent les applications Web telles que
les médias sociaux, les clients de messagerie de navigateur, les services bancaires en ligne et les interfaces Web pour
les périphériques réseau.

### Les données à securiser
- mots de passe utilisateur de la base de donnée
- nom utilisateur de la base de donnée
- les tokens


## Bonus: Compromettre le système d'un autre groupe

### Etape 1: vérification des ports

Tout d'abord, j'ai vérifier si certains ports étaient ouvert sur leur VPS à l'aide de nmap.<br>
![nmap](https://media.discordapp.net/attachments/807253327082684454/841786138070089728/hack-nmap.png)<br>
On peut voir que le port `3306` est ouvert. Il s'agit du port par défaut de MySql.

### Etape 2: trouver les identifiants de connexion

Pour trouver l'utilisateur et le mot de passe, j'ai été explorer leur GitHub. Après quelques recherches, j'ai trouvé
dans le fichier [`.env`](https://github.com/sebastienvolont/DEVIII-Gestionnaire_de_bibliotheque/blob/main/projet/.env)
l'url de connexion à la db, qui contient le nom d'utilisateur `root`. Malheureusement, je n'ai pas trouvé de mot de
passe.

### Etape 3: tentative de connexion

Je me suis dit qu'avec un nom d'utilisateur aussi "basique", le mot de passe le serait aussi. J'ai donc essayé le mot de
passe `root`. <br>
![workbench](https://media.discordapp.net/attachments/807253327082684454/841786141798694982/hack-settings.png)
![password](https://cdn.discordapp.com/attachments/807253327082684454/841786139605467136/hack-password.png)<br>
Et à ma grande stupéfaction, ... ça a fonctionné !

### Etape 4: modification de la base de donnée

Aucun droit n'était encodé pour l'utilisateur. Il était donc possible de modifier/supprimer des données dans la db.<br>
![ack](https://media.discordapp.net/attachments/807253327082684454/841786136669192223/hack-insertion.png)
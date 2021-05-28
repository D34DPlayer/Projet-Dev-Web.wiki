# Bonnes pratiques
- Convention Vue.js https://fr.vuejs.org/v2/style-guide/index.html
- Convention FastAPI https://fastapi.tiangolo.com/features/
- Convention Python https://pep8.org/

- Les commentaires se feront en anglais.
- Les variables, fonctions et classes seront nommées en anglais.

## Linter/Formatter

Nous avons mis en place des linters et des formatters dans notre projet pour assurer l'uniformité de notre code. Il convient donc aux membres de l'équipe, avant chaque push, d’exécuter les commandes suivantes : 
- `make format` (Black & EsLint) : Ils vont s'occuper des petites inconsistances dans les fichiers modifiés, tel que les espaces ou lignes trop longues.
- `make lint` (Flake8 & EsLint) : Ils ne vont pas réparer les erreurs eux-mêmes, mais vont montrer où il se trouvent. Ceci est utile pour les erreurs plus "complexes" ou même certaines de logique, qui demandent des changements du programmeur pour être réparées.

Une fois que le lint ne donnera plus d'erreurs les commits peuvent être push à l'origine.

# Analyse du temps et travail effectué
## Tests Unitaires
* 4h21 - Carlos
* 8h57 - Cyril
* 17h42 - Mikael
* 9h02 - Mathieu
## Tests Intégration
* 2h19 - Carlos
* 8h21 - Mathieu
## Wiki
* 21h40 - Carlos
* 26h48 - Cyril
* 6h16 - Mikael
* 7h34 - Mathieu
## API
* 9h02 - Carlos
* 5h06 - Cyril
* 0h56 - Mikael
* 16:50 - Mathieu
## Vuex
* 10h39 - Carlos
* 16h30 - Cyril
* 12h33 - Mikael
* 8h38 - Mathieu
## Components Vue
* 31h28 - Carlos
* 15h24 - Cyril
* 17h17 - Mikael
* 10h24 - Mathieu
## Tâches Techniques
### SEO
* 3h17 - Carlos
### Docker
* 4h33 - Carlos
* 1h34 - Mathieu
### Formatter/Linter
* 0h26 - Carlos
* 1h21 - Mathieu

# Réflexion sur le travail
## Ce qui a marché
- On a deux réunions hebdomadaires pendant lesquelles on décide les choix importants de l'application et on travaille ensemble, mais chacun sur les tâches qu'il s'est assigné.

- On a fait des "polls" pour les choix des technologies, en argumentant en suite dans les réunions pour faire notre choix.

## Ce qui n'a pas marché
- On s'était divisés les "technologies" à apprendre, pour gagner du temps. Cependant, une fois le projet bien lancé on s'est tous retrouvés à faire un peu de tout. Et donc fallait donc nous documenter à côté, soit avoir l'aide et explications de celui qui l'avait fait.

- Pour les coachings, on a décidé que ce serait à celui qui le présente de le préparer et de lister les choses à présenter. Cependant, de part un manque d'organisation et le fait que les coachings touchaient souvent le travail de plusieurs personnes ceci n'a pas été possible.

## Changements faits et envisagés
- On s'est tous documentés sur les grandes technologies du projet, pour être le plus polyvalents possibles. On en a profité pour essayer de rester à jour sur les changements effectués par les autres et leur donner une "opinion externe" sur leur façon de faire ou des bugs qui auraient pu passer inaperçus.

- Pour préparer les coachings, on faisait des réunions pour les préparer tous ensemble. Ceci été plus lourd niveau temps mais a permis d'avoir des meilleurs résultats. Le responsable devait quand-même faire la liste des choses à préparer pendant les réunion et de s'assurer que le coaching était prêt.
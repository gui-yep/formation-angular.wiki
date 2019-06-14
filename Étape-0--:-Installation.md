Avant toute chose il convient d'installer les différents outils dont nous aurons besoin pour travailler ainsi que de créer notre tout première application Angular.

# Récupération du code

Le code source du projet se trouve sur github.

Ouvrez un terminal et placer vous dans un dossier dans lequel vous voulez mettre les exercices. Puis clonez le dépôt git :

`git clone https://github.com/Gui-Momo/formation-angular.git`

Ensuite allez dans le répertoire : 

`cd formation-angular`

# Installation de Node et npm

La plupart des projets web s'aident aujourd'hui de [Node.js](https://nodejs.org) et d'un ensemble de [packages npm](https://www.npmjs.com/) facilitant certaines tâches et permettant d'éviter des erreurs de programmation classiques en Js.

Angular fournit un outil en ligne de commande basé sur node.

Si vous ne l'avez pas déjà fait, il est nécessaire d'avoir un environnement Node.js récent (minimum 6) installé sur votre machine.

Node est directement livré avec npm, le gestionnaire de paquet spécifique au langage.

# Installation d'Angular-cli

Afin de créer un projet Angular et d'effectuer différentes actions (lancement de tests, création de composants etc.), il est plus que souhaitable de passer par [angular-cli](https://github.com/angular/angular-cli).

Je vous conseille de l'installer de manière globale sur votre machine avec la commande

`npm install -g @angular-cli`

_Note : sous Widows tappez @angular/cli au lieu de @angular-cli_

Note : si vous avez déjà installé `angular-cli` avant, vérifiez qu'il est bien à jour (version 8.0.1 à ce jour). Si ce n'est pas le cas, lancez un

`npm update -g @angular-cli`

Note 2 : Si vous aviez une trop ancienne version installée, merci de suivre [ce guide](https://github.com/angular/angular-cli#updating-angular-cli) pour mettre à jour.

# Création du projet

Une fois tous nos outils installés, vous pouvez créer votre premier projet Angular au sein du dossier de la formation.

`# Veillez à bien vous mettre en dehors du dossier`

`cd ..`

`ng new formation-angular`

Ça devrait prendre un peu de temps, pas de panique, c'est normal, il y a beaucoup de paquets à télécharger.

_Attention : Si un message d'erreur vous informe d'un problème avec le fichier README.md, il vous est possible de renommer ce fichier en README.md.old par exemple, puis de lancer la création du projet. Une fois les paquets téléchargés, il vous suffit alors de supprimer le README.md récemment créé par Angular puis de renommer à nouveau le fichier README.md.old en README.md_

Une fois que c'est fini, vous devriez pouvoir lancer votre première appli Angular :

`cd formation-angular`

`ng serve --open`

Votre navigateur devrait s'ouvrir à l'adresse `localhost:4200/` et vous afficher une page avec le logo d'Angular.

Si c'est le cas, vous pouvez passer à l'étape suivante.
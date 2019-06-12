# Les formulaires

Toute application utilise des formulaires.

Angular propose plusieurs types de formulaires mais nous n'allons en utiliser
qu'un pour cette étape à savoir les
[template driven forms](https://angular.io/guide/forms).

Nous voulons pouvoir créer des enfants dans l'application, préciser leur nom
ainsi que leur niveau.

Nous allons aussi créer un champs de formulaire personnalisé pour le sélecteur
de niveau.

## Mise en place du serveur

Afin d'être dans un contexte plus réaliste, Dedesite a créé une petite API REST
écrite en node.js qui gère la création, l'édition et la suppression d'enfants, ainsi
que la gestion des configurations que vous verrez si vous avez du temps.

C'est un serveur de test qui stocke tout en mémoire, à chaque fois que vous le
relancez toutes les données sont perdues.

Vous pouvez télécharger sa dernière version
[ici](https://raw.githubusercontent.com/dedesite/formation-angular/step-6/server.js),
vous n'avez qu'à mettre ce fichier à la racine du projet.

Ce serveur doit être lancé dans un autre processus à part via la commande : 

`node server.js`


Comme il est ouvert sur un port différent, il faut créer un fichier
`proxy.conf.json` que vous mettrez aussi à la racine du projet qui contient la
config suivante :

```json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false
  }
}
```

Ensuite, pour dire à Angular que vous souhaitez utiliser cette configuration,
vous devez passer un argument à votre commande `ng serve` : 

`ng serve --proxy-config proxy.conf.json`

Vous devriez maintenant pouvoir appeler votre api depuis le navigateur, faites
un test en allant sur :

`localhost:4200/api/children/`

## Premier formulaire

Notre application n'a pas d’authentification et est faite pour être utilisée dans
un contexte scolaire de maternelle avec un professeur et des élèves.

L'administration est directement accessible depuis le dashboard.

Pour accéder au formulaire de création du compte enfant, nous allons d'abord
rajouter un bouton dans `dashboard.component.html` :

```html
<div class="col-1 text-center">
  <icon-button name="plus" routerLink="/child"></icon-button>
</div>
```

Remarquez le `routerLink` qui pointe vers une route encore inexistante.

Avant de rajouter la route, il nous faut créer le composant qui la constituera,
créez donc un composant `child`.

Maintenant ajoutez une route `child` dans `app-route.module.ts` qui est lié à
`ChildComponent`.

Testez votre bouton, votre composant doit apparaître.

### Template

#### FormsModule

Pour pouvoir utiliser les directives de formulaire comme `ngForm`, `ngSubmit` ou
`ngModel`, il faut inclure dans le module de notre application le module
`FormsModule`.

Modifiez donc `app.module.ts` et rajoutez :

```ts
//...
import { FormsModule } from "@angular/forms";
//...
imports: [, /*modules déjà importés...*/ FormsModule];
```

#### Template statique

Maintenant créons un premier formulaire statique dans `child.component.html` :

```ts
<form>
  <p>
    <label for="name">Nom :</label>
    <input type="text" placeholder="Louane"
        id="name"
        name="name"
        required>
  </p>
  <button type="submit">Créer</button>
</form>
```

Notez qu'il est important de renseigner l'attribut `name`, c'est grâce à
celui-ci qu'angular s'y retrouve.

#### Two way data binding

Pour l'instant, notre formulaire ne fait rien.

Il faudrait déjà lier le composant `child` a une instance qui stockerait les
données de l'enfant.

Créez donc un fichier `src/app/child/child.model.ts` dans lequel on va créer la
classe `Child` et directement définir le `type` `ChildLevel` que l'on utilisera
après :


```ts
export enum ChildLevel {
  petit,
  moyen,
  grand
}

export class Child {
  // Server determines the id
  id: number = -1;
  name: string = "";
  level: ChildLevel = ChildLevel.petit;
  evolutionAuto: boolean = true;
  attemptCount: number = 0;
  successCount: number = 0;
  consecutiveSuccessCount: number = 0;
  configId: number = ChildLevel.petit;
}
```

Dans la déclaration de `ChildComponent`, créez une propriété privée `child` de
type `Child` avec le décorateur `@Input()` et instanciez la (avec `new`) dès sa déclaration.

Maintenant modifiez `child.component.html` pour rajouter du [http://www.learn-angular.fr/le-data-binding-angular/](two-way data binding) sur le champs `name` :


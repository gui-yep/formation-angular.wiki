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

Maintenant modifiez `child.component.html` pour rajouter du [two-way data binding](http://www.learn-angular.fr/le-data-binding-angular) sur le champs `name` :

```html
<!--On affiche le nom pour se rendre compte qu'il se modifie en temps réel-->
<h1>{{child.name}}</h1>
<!--A rajouter dans le champs input-->
<input [(ngModel)]="child.name" ...>
```

Essayez de modifier le champs Nom de votre formulaire, sympa non ?

#### Validation

La directive [`ngForm`](https://angular.io/api/forms/NgForm) nous permet de créer une _variable de template_ qui représente le formulaire courant et qui permet, entre autre, de déterminer s'il
est valide ou non.

Modifiez `child.component.html` comme suit :

```html
<form #childForm="ngForm">
<!--Contenu du formulaire-->
<button [disabled]="!childForm.form.valid" type="submit">Créer</button>
```

La propriété `disabled` du bouton est maintenant liée à la validité du
formulaire !

#### onSubmit

Maintenant, il faut que notre formulaire _créé_ effectivement le compte de
l'enfant via l'appel à l'api `children`.

Rajoutez une callback sur le `submit` du formulaire :

```html
<form (ngSubmit)="onSubmit()" ...">
```

Créez la fonction correspondante dans `child.component.ts`.

Voici le code du service permettant de manipuler les comptes enfants. Mettez le
dans un nouveau fichier `src/app/child/child.service.ts` :

```ts
import { Injectable } from "@angular/core";
import { HttpClient, HttpHeaders } from "@angular/common/http";

import { map } from 'rxjs/operators';
import { Observable } from "rxjs";

import { Child } from "./child.model";

const httpOptions = {
  headers: new HttpHeaders({ "Content-Type": "application/json" })
};

@Injectable()
export class ChildService {
  private childrenUrl = "api/children";

  constructor(private http: HttpClient) {}

  getChildren(): Observable<Child[]> {
    return this.http
      .get<Child[]>(this.childrenUrl)
      .pipe(map(children => children as Child[]));
  }

  getChild(id: number): Observable<Child> {
    return this.http.get<Child>(`${this.childrenUrl}/${id}`);
  }

  addChild(child: Child): Observable<Child> {
    return this.http.post<Child>(this.childrenUrl, child, httpOptions);
  }

  saveChild(child: Child): Observable<Child> {
    return this.http.put<Child>(
      `${this.childrenUrl}/${child.id}`,
      child,
      httpOptions
    );
  }
  deleteChild(child: Child | number): Observable<Child> {
    const id = typeof child === "number" ? child : child.id;
    const url = `${this.childrenUrl}/${id}`;

    return this.http.delete<Child>(url, httpOptions);
  }
}
```

N'oubliez pas de le rajouter dans les `providers` de `app.module.ts`.

Maintenant rajoutez une propriété privée `childService` dans le constructeur de
`ChildComponent` pour pouvoir utiliser ce service.

Vous n'avez plus qu'à appeler la fonction `addChild` dans le `onSubmit`.

```ts
    this.childService.addChild(this.child).subscribe(child => {
      // Chose à faire après avoir créé le compte
    });
```

Une fois le compte créé, il faudrait pouvoir revenir en arrière pour le voir
apparaître sur le `dashboard`. Nous avons déjà vu comment faire cela. Je vous
laisse le faire.

### Mise à jour du dashboard

Quand on rajoute un compte, le `dashboard` n'est pas mis à jour et pour cause, il est complètement statique.

Modifiez le composant `dashboard` (le fichier `.html` et le `.ts`) pour qu'il affiche la liste des comptes renvoyée par l'API `children`.

Vous récupérerez les enfants grâces à la méthode `getChildren` de `ChildService` qui devra s'appeler dans le `ngOnInit`.

## Des champs de formulaire personnalisés

Notre application doit s'adapter au niveau de l'enfant (correspondant à petite,
moyenne et grande section) et proposer des mots qui sont à sa portée.

Pour cela, il faut pouvoir sélectionner son niveau.

Des bouton radio ou une dropdown n'étant pas très _sexys_, je me suis dis qu'un
[_groupe de boutons_](https://getbootstrap.com/docs/4.0/components/button-group/)
présent dans [Twitter bootstrap](https://getbootstrap.com) ferait mieux l'affaire.

Essayez de créer de toute pièce un composant `level-selector` que l'on
utiliserait ainsi dans `child.component.html` :

```html
 <app-level-selector 
  [level]="child.level" 
  (levelChange)="onLevelUpdate($event)"
  id="level" name="level">
</app-level-selector>
```

Je vous laisse chercher. N'hésitez pas à demander si vous êtes bloqué :).

## Modification d'un compte

Un enfant évolue, s'améliore et son niveau peut ainsi changer. Il serait super
de pouvoir utiliser le composant `child` non pas uniquement pour la création,
mais aussi pour l'édition d'un compte déjà existant.

Modifiez le composant `child` ainsi que `dashboard` pour permettre l'édition
d'un compte existant.

Vous aurez besoin de la méthode `saveChild` de `ChildService` ainsi que de
pouvoir passer l'`id` du compte enfant dans les routes.

Il faut pour cela ajouter une route dans `app-routing.module.ts` :

```ts
{ path: "child/:id", component: ChildComponent },
```

Pour créer le lien c'est très simple, exemple dans un `div` :

```html
<div link="/dictation/{{child.id}}"></div>
```

Et voici le code de récupération du compte à mettre dans `child.component.ts` :

```ts
  ngOnInit() {
    const id = this.route.snapshot.paramMap.get("id");
    if (id !== null) {
      this.childService.getChild(+id).subscribe(child => {
        this.child = child;
        this.submitMsg = "Modifier";
      });
    }
  }
```

Notez que `route` est une variable de type `ActivatedRoute` présent dans
`@angular/router` à injecter dans le constructeur.

Voilà, bonne chance !
# Les routes

La navigation dans une application angular ne se fait pas comme dans un site web "classique" via des liens hypertexte pointant sur d'autres pages.

Lorsque l'on clique sur un lien ou un bouton qui est défini comme étant une `route`, l'événement `click` est intercepté par angular qui change lui même l'url du navigateur et charge la vue correspondante mais sans recharger le navigateur, c'est le principe d'une "Single Page Application".

Dans cet exercice, nous allons très succinctement mettre en place des routes dans notre application.
Nous rajouterons des routes plus complexes dans l'étape d'après sur les formulaires.

## `DashboardComponent`

On aimerait rajouter dans notre application une page d'accueil qui permette à l'enfant de sélectionner son profil parmi les profils de sa classe et ainsi pouvoir compter son score et aussi gérer plus finement le niveau de difficulté.

Créez pour cela un composant nommé `dashboard`.

Dans ce composant, on va temporairement afficher en "dur" une image d'enfant, modifier donc le fichier `dashboard.component.html` :

```html
<div class="text-center">
  <rounded-img name="child"></rounded-img>
  <div class="cursive">Lucie</div>
</div>
```

Et le fichier `dashboard.component.css` de la sorte : 

```css
.cursive {
  font-family: "Cursive standard";
  font-size: 1rem;
}
```

Enfin, modifier le fichier `app.component.html` pour qu'il affiche `dashboard` à la place de `dictation`.

Youpi, on a une belle image d'enfant !

## AppRoutingModule

En plus d'être un peu vide, notre dashboard ne permet pas d'utiliser la dictée Montessori.
Il faudrait pouvoir charger le composant `dictation` quand on clique sur l'image de l'enfant.

Pour cela, il faut d'abord créer un [module Angular](https://angular.io/guide/ngmodule-vs-jsmodule) qui contiendra les routes de notre application. S'il na pas été créé automatiquement dans le dossier `src/app/` lors de la création de l'application à l'étape 1, il faut le créer manuellement.

Utilisons encore une fois `ng-cli` pour le faire : 

`ng g module app-routing --flat --module=app`

Puis changer le contenu par défaut par celui-ci : 

```ts
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

const routes: Routes = [];

@NgModule({
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

C'est grâce à ce module importé dans le module principal de notre application que nous allons pouvoir gérer nos routes.

### Ajout des routes

Il faut dire à Angular quel composant créer en fonction de la route sur laquelle on se trouve.
Pour l'instant, on veut simplement 2 routes : 
* Celle qui correspond au chemin `/` et qui charge le composant `dashboard`
* Celle qui correspond au chemin `/dictation` et qui charge le composant `dictation`

Il faut donc importer ces 2 composants dans `app-routing.module.ts` : 

```ts
import { DashboardComponent } from "./dashboard/dashboard.component";
import { DictationComponent } from "./dictation/dictation.component";
```

Et créer les routes dans une variable comme ceci en dessous des imports : 
```ts
const routes: Routes = [
  { path: "", component: DashboardComponent },
  { path: "dictation", component: DictationComponent }
];
```
Il faut ensuite modifier la déclaration du module comme ceci : 

```ts
@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
```

### `<router-outlet>`

Afin de charger dynamiquement le contenu principal de l'application, il faut remplacer l'appel au composant `dashboard` dans `app.component.html` par l'utilisation d'une directive `router-outlet` qui va automatiquement choisir quel composant charger en fonction de la route.

Mettez donc ça dans `app.component.html` : 

```html
<router-outlet></router-outlet>
```

### Test

Pour vérifier que cela marche, allez manuellement à l'adresse `localhost:4200/dictation`, vous devriez voir apparaitre le tableau de dictée !

### Des liens !

Comme dit en introduction, il serait chouette de pouvoir cliquer sur la photo de l'enfant pour afficher la dictée.

Il est possible de transformer un élément DOM en "lien de route" via la directive `routerLink`.

Modifier le fichier `dashboard.component.html` comme suit : 
```html
<rounded-img name="child" routerLink="/dictation"></rounded-img>
```

Et voilà, ça fonctionne ! Magique non ?

### Retour arrière

Une fois dans la dictée, il pourrait être bien de revenir en arrière.

Il faut pour cela modifier le fichier `dictation.component.ts` et importer le module Location : 
```ts
import { Location } from "@angular/common";
```

Puis l'injecter en propriété privée dans le constructeur : 
```ts
private location: Location
```

Pour revenir en arrière on peut utiliser la fonction `back()` : 
```ts
this.location.back()
```

Rajoutez un bouton dans le composant `dictation` qui permet de revenir en arrière quand on clique dessus.

Pour l'instant c'est fini pour les routes !

Vous pouvez passer à l'étape suivante.
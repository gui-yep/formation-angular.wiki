# Consigne

Une fois votre application Angular créée et fonctionnelle, nous pouvons commencer à coder notre dictée Montessori.

Mettez vous sur le bon commit grâce à un :

`git checkout ebe2815`

puis faites `ng serve`

Vous voici avec une première maquette d'interface purement Html/Css.

Pour l'instant tout se trouve dans le fichier `src/app/app.component.html` et il y a beaucoup de répétition dans le code Html.

Le but de cet exercice est de découper notre interface en plusieurs composants (appelés `Components` dans l'univers Angular) réutilisables.

Vous pouvez vous baser sur ce schéma pour déterminer le nom des composants et comment les découper :

**typo : ce n'est pas bord-grapheme mais board-grapheme**

![découpe des components](https://github.com/Gui-Momo/formation-angular/blob/master/docs/img/decoupe_component.png)

# Mes premiers composants

Pour créer un nouveau composant, rien de plus simple, vous pouvez utiliser `angular-cli` ou créer les fichiers manuellement. Pour l'exercice nous allons utiliser `angular-cli` qui fait une partie du travail à notre place.

Afin de vous aider à démarrer, voici le détail de la création des deux premiers composants, à vous de faire le reste en autonomie. Bien sûr, l'entraide entre stagiaires est la bienvenue et je suis là pour répondre aux questions.

## Composant principal : `Dictation`

Pour l'instant, l'application n'a qu'un seul composant et il s'agit de `AppComponent`. Par convention, c'est le nom donné au composant qui contient les autres composants de l'application.

Notre application ne va pas avoir qu'un seul écran, il convient donc de déplacer l'interface de dictée (_dictation _en anglais) dans un composant à part.

Créons ce composant à l'aide d'`angular-cli` :

`ng g component --skipTests=true dictation`

_Note: `skipTests=true` permet de préciser que l'on ne souhaite pas de fichier de tests unitaires._

Un dossier dictation a été créé dans src/app avec :

* Un fichier `dictation.component.ts` qui contiendra la classe TypeScript de notre composant
* Un fichier `dictation.component.html` qui contient le template html du composant (la vue)
* Un fichier `dictation.component.css` qui contiendra les éventuelles classes CSS propres aux composants.

Le fichier `src/app/app.module.ts` a aussi été modifié pour permettre l'utilisation du composant <app-dictation> dans les templates de notre application.

Pour l'instant, le composant `DictationComponent `va contenir tout ce que le composant `AppComponent `contenait.

Il suffit donc de prendre le code de `app.component.html`, `app.component.css` et de le déplacer dans les fichiers de `dictation`.

Il ne vous reste plus qu'à modifier `app.component.html` et le tour est joué !

```html
<!-- Code à mettre an app.component.html --> 
<app-dictation></app-dictation>
```

_Note : tous nos composants seront écrit en suivant les [guides de style définis pour Angular](https://angular.io/guide/styleguide)._

## Un autre composant simple : `icon-button `

On aimerait mettre dans un composant à part, le code suivant qui est utilisé plusieurs fois dans `src/app/dictation.component.html` avec des classes d’icône différentes et parfois du texte :

```html
<!-- du code avant -->
    <button class="btn btn-primary btn-sm"><span class="oi oi-random"></span></button>
<!-- du code après -->
```

Nous allons appeler ce composant `icon-button`.

On va d'abord le créer avec `angular-cli` :

`ng g component --skipTests=true icon-button`

On déplace ensuite le code du `button `dans le fichier `icon-button/icon-button.component.html` en le modifiant légèrement :

```html
<button class="btn btn-primary btn-sm"><span class="oi oi-{{name}}"></span>{{text}}</button>
```

`name `et `text `constituent des propriétés bindées dont on parle plus bas. Elles nous permettront de pouvoir réutiliser le composant.

Comme nous utilisons déjà les classes css de [bootstrap](https://getbootstrap.com/docs/4.0/components/buttons/)et de [open iconic](https://useiconic.com/open/), nous ne créerons pas de styles CSS spécifiques à ce composant. On peut donc supprimer le fichier `icon-button/icon-button.component.css` qu'`angular-cli` a créé pour nous, et supprimer la référence à cette feuille de style dans `icon-button/icon-button.component.ts`.

Ensuite, il convient de modifier légèrement le fichier `icon-button/icon-button.component.ts` pour rajouter des propriétés bindées au composant via la directive `@Input()` :

```typescript
// Notez l'import du symbole Input
import { Component, Input } from "@angular/core";

// Notez également la suppression de la ligne "styleUrls: ['./icon-button.component.css']" qui appelait la feuille de style
@Component({
  selector: "icon-button",
  templateUrl: "./icon-button.component.html"
})
export class IconButtonComponent {
  // Tout comme la @Component, il s'agit de directives qui sont des fonctions
  // appelées au moment de la déclaration. Il faut bien appeler `@Input()`
  // sans oublier les parenthèses.
  @Input() name: string;
  @Input() text: string;
}
```

Finalement, on pourra utiliser notre composant dans `dictation/dictation.component.html`

```html
<div class="col-1">
  <app-icon-button name="grid-two-up"></app-icon-button>
</div>
```

Si on veut spécifier son texte, on utilisera la propriété `text `:

```html
<app-icon-button name="arrow-thick-right" text=" Ou, Oi, Eau"></app-icon-button>
```

Et voilà, on a maintenant un composant réutilisable !

Bien sûr, ce n'est pas toujours aussi évident et vous allez vous poser des questions à certains moments, les sections suivantes sont là pour vous donner des pistes. La section "Rappel sur le templating" tout à la fin peut aussi vous être utile.

## Un mot sur le "property binding"

Comme on cherche à créer des composants réutilisables (c'est le cas de `icon-button`), il nous faut un moyen pour les paramétrer.

Cela se fait avec l'aide de ce que l'on appelle le ["property binding"](https://angular.io/guide/template-syntax#property-binding--property-), c'est une extension des [propriétés DOM](https://angular.io/guide/template-syntax#html-attribute-vs-dom-property) qui permet de passer des propriétés d'un composant parent à un composant enfant.

## Le style global

Les classes css `box `et `in-box` définies dans `dictation/dictation.component.css` vont être utilisées un peu partout dans l'application.

Il convient donc de les déplacer dans le fichier css global pour toute l'application qui se trouve dans `src/styles.css`.

# Autres composants

## `reveal-button`

`reveal-button` est simplement une sous-classe de `icon-button` avec l’icône `eye `utilisé par défaut et une `width `à 100%.

Pour donner une valeur par défaut à `name`, il suffit simplement de faire ça dans la définition de classe :

```typescript
// ... code avant
export class RevealButtonComponent extends IconButtonComponent {
  name = "eye";
}
```

Après, il aura un comportement spécifique et permettra d'afficher la solution en cliquant sur le bouton.

**Attention :** assurez-vous de bien avoir importé `IconButtonComponent `de cette manière :

```typescript
import { IconButtonComponent } from "../icon-button/icon-button.component";
```

### Utilisation du template et des classes css d'un autre composant

Il est possible d'emprunter le template et les classes CSS d'un autre composant en les référençant lors de la déclaration du composant via la directive `@Component`.

On peut donc par exemple faire ça :

```typescript
@Component({
  selector: "reveal-button",
  templateUrl: "../icon-button/icon-button.component.html",
  styleUrls: ["../icon-button/icon-button.component.css", "./reveal-button.component.css"]
})
```

_**Note :** Cela ne marchera pas ici, car nous avons préalablement supprimé le fichier `icon-button.component.css`, mais cette technique nous sera utile pour plus tard._

**Attention :** Il vous faudra également effacer la méthode `constructor()` du fichier `reveal-button.component.ts`, sous peine de subir un message d'erreur, `reveal-button.component` étant lié à `icon-button.component`, il se sert de sa méthode `constructor()` et n'a pas besoin d'appeler la sienne.

## `rounded-img`

`rounded-img` est un composant aussi simple que `icon-button`. Il prend un paramètre `name `qui est le nom de l'image à afficher.

Vous ne devriez pas avoir de mal à le créer.

## `word-img`

Pour l'instant, `word-img` dérive de `rounded-img` , utilise ses templates et ses classes CSS et ne fait rien de plus. (N'oubliez pas d'effacer sa méthode `constructor()`)

Après, ce sera un composant plus complexe qui permet d'écouter le mot en question quand on clique dessus.

## `grapheme`, `word-grapheme` et `board-grapheme`

Dans cette application, les enfants manipulent des [graphèmes](https://fr.wikipedia.org/wiki/Graph%C3%A8me). Ils serait bien d'avoir une classe générique qui décrit comment on rend un graphème puis des composants qui spécifient `grapheme `et qui ont une couleur différentes et par la suite des fonctionnalités en plus.

Les composants étant des [classes typescript](https://www.typescriptlang.org/docs/handbook/classes.html), il est possible de faire de l'héritage.

Par exemple, les composants `word-grapheme` et `board-grapheme` héritent du composant mère `grapheme`.

Pour faire cela, rien de plus simple, vous n'avez qu'à utiliser le mot clé `extends `et vous pouvez aussi partager des fichiers templates et des css comme cela :

```typescript
import { Component } from "@angular/core";

import { GraphemeComponent } from "../grapheme/grapheme.component";

@Component({
  selector: "word-grapheme",
  template: "{{representation}}",
  styleUrls: [
    "./word-grapheme.component.css",
    "../grapheme/grapheme.component.css"
  ]
})
export class WordGraphemeComponent extends GraphemeComponent {}
```

Il sera par la suite possible de jouer des sons en cliquant sur les `grapheme `et de glisser (draggable) les `board-grapheme` et de les deposer (droppable) sur les `word-grapheme`. Mais nous verrons ça plus tard.

### Le sélecteur `:host`

Certains éléments de l'interface (comme le composant `grapheme`) ne contiennent qu'un `div `qui peut s'avérer inutile quand il se transforme en composant, dans ce cas, on peut supprimer le div et rajouter des styles sur le composant lui-même.

Pour ce faire, vous pouvez utiliser le sélecteur css [`:host`](https://angular.io/guide/component-styles#host) spécifique à Angular.

Exemple pour le composant `grapheme `:

```css
:host {
  border-radius: 50%;
  text-align: center;
  font-family: "Cursive standard";
  width: 95%;
  height: 95%;
}
```

Vous pouvez donc supprimer le fichier `grapheme.component/grapheme.component.html` et opérer les modifications suivantes au fichier `grapheme.component/grapheme.component.ts `:

Remplacez la ligne :

```typescript
templateUrl: './grapheme.component.html',
```

par :

```typescript
template: '{{representation}}',
```

## `word`

Le composant `word `doit contenir plusieurs `word-grapheme`. On doit pouvoir lui passer un mot (pour l'instant une simple chaîne de caractère) via des propriétés DOM `@Input()` et pour chaque graphème du mot, il créera un composant `word-grapheme`.

Pour cela, on utilise la directive de template [`ngFor`](https://angular.io/guide/template-syntax#ngforof)qui créera autant de composant qu'il y a d'éléments concernés par un _Iterable_.

Exemple du composant `word `dans `src/app/word/word.component.html` :

```html
<!-- code avant le ngFor -->
  <div
    *ngFor="let rep of word.split('')"
    class="col-1 box">
    <app-word-grapheme class="in-box" [representation]="rep"></app-word-grapheme>
  </div>
  <!-- code après !-->
```

`word `est une propriété bindée déclarée dans `word/word.component.ts` qui contient le mot à afficher. On fait un `.split('')` pour transformer la `string `en `Array `et ainsi itérer dessus.

On pourra ainsi créer le composant `word `dans `src/app/dictation/dictation.component.html` de la sorte :

```html
<app-word [word]="currentWord"></app-word>
```

Où `currentWord `est pour l'instant défini dans `src/app/dictation/dictation.component.ts `:

```typescript
// ...
export class DictationComponent {
  currentWord = "pamplemousse";
// ...
```

# Résultat final

Après la création de tous ces composants, votre fichier `src/app/dictation/dictation.component.html` devrait ressembler à ça :

```html
<div class="container">
  <div class="row no-gutters word-row">
    <div class="col-1">
      <div class="text-center">
        <app-rounded-img [name]="currentChild"></app-rounded-img>
      </div>
    </div>
    <div class="col-4"></div>
    <div class="col-2">
      <div class="text-center">
        <app-word-img [name]="currentWord"></app-word-img>
      </div>
    </div>
    <div class="col-1"></div>
    <div class="col-1">
      <app-icon-button name="grid-two-up"></app-icon-button>
    </div>
    <div class="col-1">
      <app-icon-button name="random"></app-icon-button>
    </div>
    <div class="col-2">
      <app-reveal-button></app-reveal-button>
    </div>
  </div>
  <app-word [word]="currentWord"></app-word>
  <div *ngFor="let row of [0, 1, 2]" class="row no-gutters grapheme-row justify-content-center">
    <div *ngFor="let rep of graphemeRow(row)" class="col-1 box">
      <app-board-grapheme class="in-box" [representation]="rep"></app-board-grapheme>
    </div>
  </div>
  <div class="text-center word-row">
    <app-icon-button name="arrow-thick-right" text=" Ou, Oi, Eau"></app-icon-button>
  </div>
</div>
```

N'oubliez pas de définir `currentChild `dans `src/app/dictation/dictation.component.ts `, ainsi que les fonctions nécessaires à l'affichage des `board-grapheme `:

```typescript
// ...
export class DictationComponent implements OnInit {

  currentWord = "pamplemousse";
  currentChild = "child";

  boardGraphemes = Array.from("aeéèêiïîoôuybcçdfghjklmnpqrstvwxz");

  graphemeRow(num: number) {
    const rowLength = 11;
    const start = num * rowLength;
    return this.boardGraphemes.slice(start, start + rowLength);
  }
// ...
```

Après avoir fait ce découpage intensif, vous pouvez passer à l'étape suivante.

# Rappel sur le templating

## Utilisation côté html

Quand on passe une propriété statique (uniquement pour les chaînes de caractères) :

```html
<icon-button name="random"></icon-button>
```

Quand on passe une propriété dynamique (lié souvent à une propriété d'un composant ou une variable de template) :

```html
<board-grapheme [representation]="rep"></board-grapheme>
```

Ici `rep `est une variable locale de template.

## Définition d'une propriété Dom dans le composant

Pour permettre à une propriété d'un composant d'être définie dans sa déclaration Html, il faut utilisé le décorateur `@Input()` comme ceci :

```typescript
// Ajout de l'import
import { Component, Input } from "@angular/core";
// ...
export class GraphemeComponent {
  // Déclaration d'une propriété Dom "representation"
  @Input() representation: string;
}
```

# L'interpolation

Une fois que notre composant contient des propriétés (bindées ou non), on peut les afficher dans son template.

Exemple de la déclaration du composant `grapheme.component.ts` (pas besoin d'utiliser un fichier html externe vu que le template est minimaliste) :

```typescript
@Component({
  selector: "grapheme",
  // Les {{ }} permettent d’interpréter du code, seul les propriétés internes au composant sont accessibles
  template: "{{representation}}",
  styleUrls: ["./grapheme.component.css"]
})
```
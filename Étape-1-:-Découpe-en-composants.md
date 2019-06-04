# Consigne

Une fois votre application Angular créée et fonctionnelle, nous pouvons commencer à coder notre dictée Montessori.

## // TODO : remplacer git checkout + branche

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

`<!-- Code à mettre an app.component.html -->`  
`<app-dictation></app-dictation>`

_Note : tous nos composants seront écrit en suivant les [guides de style définis pour Angular](https://angular.io/guide/styleguide)._

## Un autre composant simple : `icon-button `

On aimerait mettre dans un composant à part, le code suivant qui est utilisé plusieurs fois dans `src/app/dictation.component.html` avec des classes d’icône différentes et parfois du texte :

```
<!-- du code avant -->
    `<button class="btn btn-primary btn-sm"><span class="oi oi-random"></span></button>
<!-- du code après -->
```

Nous allons appeler ce composant `icon-button`.

On va d'abord le créer avec `angular-cli` :

`ng g component --skipTests=true icon-button`

On déplace ensuite le code du `button `dans le fichier `icon-button/icon-button.component.html` en le modifiant légèrement :

`<button class="btn btn-primary btn-sm"><span class="oi oi-{{name}}"></span>{{text}}</button>`

`name `et `text `constituent des propriétés bindées dont on parle plus bas. Elles nous permettront de pouvoir réutiliser le composant.

Comme nous utilisons déjà les classes css de [bootstrap](https://getbootstrap.com/docs/4.0/components/buttons/)et de [open iconic](https://useiconic.com/open/), nous ne créerons pas de styles CSS spécifiques à ce composant. On peut donc supprimer le fichier `icon-button/icon-button.component.css` qu'`angular-cli` a créé pour nous, et supprimer la référence à cette feuille de style dans `icon-button/icon-button.component.ts`.

Ensuite, il convient de modifier légèrement le fichier `icon-button/icon-button.component.ts` pour rajouter des propriétés bindées au composant via la directive `@Input()` :

```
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

```
<div class="col-1">
  <app-icon-button name="grid-two-up"></app-icon-button>
</div>
```

Si on veut spécifier son texte, on utilisera la propriété `text `:

`<app-icon-button name="arrow-thick-right" text=" Ou, Oi, Eau"></app-icon-button>`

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

```
// ... code avant
export class RevealButtonComponent extends IconButtonComponent {
  name = "eye";
}
```
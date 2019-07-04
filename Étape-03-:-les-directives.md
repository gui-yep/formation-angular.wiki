# Les directives

C'est bien de pouvoir écouter le son des phonèmes en cliquant dessus mais c'est tout de même mieux si on peut les déplacer pour trouver des mots !

Dans cette étape, nous allons créer des _directives_ angular pour rendre un élément DOM `draggable` ou `droppable`.

## DraggableDirective

Nous allons commencé par créer la directive `appDraggable` qui nous permettra de rendre un élément `draggable`.

Pour cela, utilisons encore une fois `ng-cli` : 

`ng g directive --flat=true --spec=false draggable`

Afin de mieux s'organiser, nous déplacerons le fichier `draggable.directive.ts` dans un dossier `dnd` que nous allons créer dans `src/app`.

Modifiez le fichier `app.module.ts` en conséquence.


### Imports

Nous devons pouvoir passer des données à notre élément draggable, il nous faudra donc importer le module `Input`.

Afin d'ajouter la propriété `draggable` sur l'élément DOM, nous allons avoir besoin du module `ElementRef`.

Et finalement, pour écouter sur les différents événements de l'élément, nous utiliseront le module `HostListener`.

Ces trois modules se trouvent dans `@angular/core`, ajoutez-les aux imports du fichier `draggable.directive.ts`.

### Champs input

Afin de pouvoir passer les données de la vue à la directive, nous devons déclarer un champs `@Input`.

Créez donc un champs `@Input` appelé `data` de type `any` dans `draggable.directive.ts`

### Injection des dépendances

Injecter dans le `constructor`, via la création d'une variable privée nommée `el` de type `ElementRef`, l'instance qui pointe vers l'élément DOM lié à la directive.

Ensuite, dans le `constructor`, mettez la propriété `draggable` de l'élément natif à `true` de la sorte : 

```ts
this.el.nativeElement.draggable = "true";
```

### Gestion des événements

#### `dragstart`

Via le décorateur `@HostListener` déclarez une fonction qui écoute sur l'événement `dragstart`. 

Attention, cette fonction à besoin de l'événement DOM natif, il faut donc le préciser dans la directive comme cela : 

```ts
@HostListener("nomdelevenement", ["$event"]) onNomDeLevenement(e) { 
  // Contenu
}
```


### `dragend`

Rajoutez maintenant un listener sur l'événement `dragend`, lui aussi a besoin de l'événement natif.

Voici son contenu : 

```ts
e.preventDefault();
this.el.nativeElement.classList.remove("drag-src");
```

### Utilisation

Votre directive doit maintenant être fonctionnelle.

Pour tester, créez le fichier `board-grapheme.component.html` qui reprend le template de `grapheme.component.html`.
Pour le transformer en `draggable` rajouter l'appel à la directive dans les propriétés du `div` : 

```ts
appDraggable [data]="grapheme"
```

Testez votre application, les graphèmes de l'alphabet devrait être déplaçables !

## DroppableDirective

A quoi ça sert de pouvoir déplacer des éléments si on ne peut pas les déposer ?

Pour palier à ce problème nous allons créer la directive `droppable` : 

`ng g directive --flat=true --skipTests=true droppable`

Et déplacez là à côté de sa consœur dans le dossier `src/app/dnd`.

### Imports

`DroppableDirective` a besoin de `ElementRef` et `HostListener` comme `draggableDirective`, mais par contre, elle ne prendra pas de données en `Input` mais émettra un événement quand un élément est droppé dessus. Il faut donc rajouter `Output` et `EventEmitter` dans les imports.

### Déclaration de l'événement `dropped`

Via le décorateur `@Output`, déclarez un événement `dropped` comme cela : 

```ts
@Output() dropped: EventEmitter<any> = new EventEmitter();
```

### Injection des dépendances

`DroppableDirective` a aussi besoin d'une référence sur l'élément DOM. Faites comme pour `DraggableDirective` et déclarez une propriété privée `el` dans le constructeur.

### Gestion des événements

Ci dessous, le code de tous les listeners à déclarer via `@HostListener`.

#### drop

A besoin de l'événement natif : 
```ts
    e.preventDefault();
    this.el.nativeElement.classList.remove("over");
    let data = JSON.parse(e.dataTransfer.getData("text"));
    this.dropped.emit(data);
    return false;
```

#### dragenter

```ts
this.el.nativeElement.classList.add("over");
```

#### dragleave

```ts
this.el.nativeElement.classList.remove("over");
```

#### dragover

A besoin de l'événement natif.

```ts
    e.preventDefault();
    e.dataTransfer.dropEffect = "move";
    return false;
```

### Utilisation

Le composant `word-grapheme` doit être `droppable`, rajoutons cette propriété au `div` dans `word-grapheme.component.html` : 

```html
appDroppable (dropped)="onDrop($event, grapheme)"
```

_Note : Pour que cela fonctionne, il faut que la `<div>` contenant le composant ait une hauteur minimale, Vous pouvez lui rajouter ces classes CSS à cette intention, comme ceci :_

```html
class="stretch"
```

Et dans `word-grapheme.component.css` : 

```css
.stretch {
  width: 100%;
  height: 100%;
}
```

Il faut maintenant créer la fonction `onDrop` dans `word-grapheme.component.ts` pour gérer le drop.

```ts
onDrop(droppedGrapheme: any, wordGrapheme: WordGrapheme) {
    if (droppedGrapheme._representation === wordGrapheme.representation) {
      wordGrapheme.isFound = true;
      this.soundService.playSound("juste").then(() => {
        this.founded.emit(wordGrapheme);
      });
    } else {
      this.soundService.playSound("faux");
    }
}
```


Notez que `droppedGrapheme` est de type `any`, ceci est dut au fait qu'il a été transformé en `JSON` et qu'il n'y a pas de moyen évident de caster un objet `JSON` en instance de classe TypeScript. En tout cas, je n'en ai pas trouvé.

On accède donc aux propriétés privées de manière peu orthodoxe mais ça fonctionne :).

Pour que ce code fonctionne, il faut rajouter un setter sur `isFound` dans `word.grapheme.model.ts` : 

```ts
  set isFound(found) {
    this._isFound = found;
  }
```

Et rajouter un événement dans `word-grapheme.component.ts` : 

```ts
@Output() founded: EventEmitter<WordGrapheme> = new EventEmitter();
```

Voilà, on a deux belles directives qui fonctionnent.

Vous pouvez passer à l'étape suivante ou tenter d'aller plus loin :).

## Pour aller plus loin

Nos directives fonctionnent, en revanche, quand une lettre est trouvée, il faudrait qu'elle apparaisse dans le mot.

Puis aussi, il faudrait que lorsque toutes les lettres sont trouvées, le son du mot soit joué et après qu'un nouveau mot soit choisi aléatoirement.

Vous pouvez vous amuser à modifier le code de l'application, notamment `word-grapheme.component.html` , `word.model.ts`, `word.component.ts`, `word.component.html` et d'autres pour réaliser ces quelques tâches.
# Les services

Avant de commencer, mettez-vous sur le bon commit grâce à : 

`git checkout da55a4e`

puis faites `ng serve`

Dans Angular, quasiment tout ce qui n'est pas un `Component`, une `Directive `(voir étape suivante) ou un `Module `est un `Service`.

Un `Service `est une classe `@Injectable()` qui rend un service comme son nom l'indique.

Ça peut être :

* De la récupération de données
* Des fonctions utilitaires (log etc.)
* La configuration de votre application
* De la logique métier etc.

Afin de réaliser notre application, nous aurons besoin au minimum de 3 services :

* Un service pour récupérer l'ensemble de graphèmes gérés par l'application => données
* Un service pour récupérer (et par la suite gérer) l'ensemble des mots proposés par l'application => données
* Un service pour jouer les sons (phonèmes, mots et bruitages)

Nous en rajouterons d'autres plus tard mais ceux-là sont incontournable.

Commençons par coder le service des sons car c'est le plus facile.

## SoundService

### `angular-cli`

Comme pour les components, il est possible de générer un service avec l'aide d'`angular-cli` (voir la [documentation](https://github.com/angular/angular-cli/wiki/generate-service) pour plus d'info).

`ng g service --skipTests=true --flat=false sound`

L'outil nous génère simplement un fichier nommé `sound/sound.service.ts` contenant une classe avec le décorateur `@Injectable` qui marque la classe comme pouvant être utilisée pour l'injection de dépendance. Tout service doit être déclaré comme tel. `--flat=false` permet à Angular de créer ce fichier dans un sous-dossier `sound`, plutôt qu'à la racine du projet.

### `playSound`

La seule fonction que notre service va contenir est la fonction `playSound `qui prend un nom de fichier (sans l'extension qui sera tout le temps `.mp3` pour une compatibilité avec tous les navigateurs), qui va créer une objet javascript [`Audio`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement)avec le nom de fichier et le jouer.

Cette fonction renverra une promesse qui sera `resolve `au moment ou l’événement `ended `sera déclenché et `reject `si l'événement `error `est déclenché (Voir [la liste des événements audio](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Media_events)).

On a de la chance car la fonction [`play`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play)de l'API [`HTMLMediaElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement)renvoit déjà une Promise. Elle est pas belle la vie !

Notre classe `SoundService `est donc toute simple :

```typescript
import { Injectable } from "@angular/core";

@Injectable({
  providedIn: 'root'
})
export class SoundService {
  rootDir = "assets/sounds";

  playSound(filename) {
    const a = new Audio(`${this.rootDir}/${filename}.mp3`);
    return a.play();
  }
}
```

### Les `providers`

Pour qu'il soit possible d'utiliser un service dans un composant ou au sein d'un module Angular, il faut le déclarer dans la liste des [`providers`](https://angular.io/guide/providers)d'une classe ou d'un module.

Comme nous voulons pouvoir l'utiliser dans toute notre application, nous allons déclarer `SoundService `dans le module principal de notre application, à savoir `app.module.ts`.

Il suffit juste de l'importer :

```typescript
//...
import { SoundService } from "./sound/sound.service";
//...
```

Et de le rajouter à la liste des `providers `:

```typescript
  providers: [
    SoundService
  ]
```

Ainsi, toutes les classes du module pourront utiliser le service via l'injection de dépendance.

### Premier essai

Afin de tester notre service, nous allons l'utiliser dans le composant `word-img`. Je vous avais dis qu'on doit pouvoir cliquer sur le mot et entendre son son.

Pour le test, nous utiliserons un mot écrit statiquement dans le template, après ça sera dynamique.

Prenez le fichier mp3 que vous voulez parmi [cette liste](https://github.com/dedesite/formation-angular/tree/step-3-directive/src/assets/sounds/words) et placez-le dans un dossier `src/assets/sounds/words` que vous créerez pour l'occasion.

Maintenant, importez `SoundService `dans `word-img/word-img.component.ts` et modifiez le `constructor `de `WordImgComponent `de la sorte :

```typescript
constructor(private soundService: SoundService) {
    super();
  }
```

Cette écriture particulière vous permet de [déclarer une variable privée directement depuis le constructeur](http://www.typescriptlang.org/docs/handbook/classes.html#parameter-properties) d'une classe c'est pratique pour éviter à avoir à déclarer des paramètres qui ne servent qu'à initialiser des propriétés.

Angular créé automatiquement les instances de `WordImgComponent `pour nous et fournit une instance de `SoundService `au constructeur. Très pratique !

Ensuite, ajoutez une fonction qui sera appelée sur l'événement `click `du bouton qui joue le son de votre mot :

```typescript
playWordSound() {
    this.soundService.playSound("words/lemotquevousavezchoisi");
  }
```

Puis modifiez ou créez le template (en copiant celui de `rounded-img`) de la sorte :

```html
<img (click)="playWordSound()" src="assets/img/{{name}}.jpg" class="img-fluid rounded-circle img-thumbnail rounded-img">
```

Testez, vous devrez entendre le son du mot !

# Services de données

Avant de jouer des sons partout, nous devons récupérer la base de données de graphèmes et de mots.

Pour cela on va encore créer des services et aussi créer des classes que l'on suffixera `model.ts` mais qui ne sont pas des composants spécifique à Angular (ce sont de simple classes TypeScript). Ces modèles décrivent la structure de donnée des éléments manipulés et fournissent parfois quelques fonctions utiles pour manipuler ces données (getters/setters, parsing).

Nos services de données renverrons des instances de ces modèles.

## Données locales

### GraphemeService

Les graphèmes d'une langue sont fixes, inutile donc de permettre leur édition par l'utilisateur (en tout cas pour le moment).

Créez un fichier `src/app/grapheme/grapheme-fr.ts` qui contient tous les graphèmes représentant les voyelles, les consonnes et les phonèmes complexes (ou, on, etc.) ainsi que les graphèmes qui peuvent avoir plusieurs sons (le "e" par exemple peut se prononcer de plusieurs manières) :

```typescript
export const GRAPHEMES = {
  vowels: ["a", "â", "e", "é", "è", "ê", "i", "ï", "î", "o", "u", "y"],
  consonants: [
    "b",
    "c",
    "ç",
    "d",
    "f",
    "g",
    "h",
    "j",
    "k",
    "l",
    "m",
    "n",
    "p",
    "q",
    "r",
    "s",
    "t",
    "v",
    "w",
    "x",
    "z"
  ],
  complexes: [
    "ou",
    "ai",
    "ei",
    "er",
    "ed",
    "et",
    "ette",
    "en",
    "an",
    "on",
    "tion",
    "oi",
    "oin",
    "ch",
    "ph",
    "gu",
    "qu",
    "eau",
    "au",
    "ain",
    "in",
    "un",
    "ein",
    "ien",
    "œu",
    "eu",
    "ill",
    "euil",
    "ail",
    "eil",
    "eille"
  ],
  multipleSoundsGraphemes: {
    e: ["e", "è", "é"],
    c: ["c", "s"],
    g: ["g", "j"],
    s: ["s", "z"],
    x: ["x", "ks", "s"],
    o: ["o", "ô"],
    w: ["w", "v"]
  }
};
```

Ces données sont contenues directement dans les sources de l'application et ne nécessiteront donc pas d'appel asynchrone à un service distant.

Ce fichier représente des "données brutes" faciles à éditer que le service `GraphemeService `transformera en modèle de type `Grapheme `utilisable dans notre application.

Voici le code de la classe `Grapheme `à mettre dans le fichier `grapheme/grapheme.model.ts`

```typescript
export enum GraphemeType {
  vowel,
  consonant,
  complex
}

export class Grapheme {
  protected color: string;

  constructor(
    private graphemeType: GraphemeType,
    //A grapheme can represent sevral phonems
    //ie : the letter "e" in french
    private phonems: string[],
    private _representation: string
  ) {
    switch (this.graphemeType) {
      case GraphemeType.vowel:
        this.color = "blue";
        break;
      case GraphemeType.consonant:
        this.color = "red";
        break;
      case GraphemeType.complex:
        this.color = "green";
        break;
      default:
        this.color = "blue";
        break;
    }
  }

  get representation() {
    return this._representation;
  }
}
```

Et voici le code de `GraphemeService `à placer dans `grapheme/grapheme.service.ts` : 

```typescript
import { Injectable } from "@angular/core";

import { Grapheme, GraphemeType } from "./grapheme.model";

import { GRAPHEMES } from "./graphemes-fr.data";

export type LanguageGraphemes = {
  vowels: Grapheme[];
  consonants: Grapheme[];
  complexes: Grapheme[];
};

@Injectable()
export class GraphemeService {
  private createGrapheme(type, representation) {
    let phonems;
    if (GRAPHEMES.multipleSoundsGraphemes[representation] != null) {
      phonems = GRAPHEMES.multipleSoundsGraphemes[representation];
    } else {
      phonems = [representation];
    }
    return new Grapheme(type, phonems, representation);
  }

  getGraphemes() {
    const graphemes: LanguageGraphemes = {
      vowels: [],
      consonants: [],
      complexes: []
    };

    GRAPHEMES.vowels.forEach(representation => {
      graphemes.vowels.push(this.createGrapheme(GraphemeType.vowel, representation));
    });

    GRAPHEMES.consonants.forEach(representation => {
      graphemes.consonants.push(
        this.createGrapheme(GraphemeType.consonant, representation)
      );
    });

    GRAPHEMES.complexes.forEach(representation => {
      graphemes.complexes.push(this.createGrapheme(GraphemeType.complex, representation));
    });

    return graphemes;
  }
}
```

La fonction `getGraphemes `récupère les graphèmes décrits dans le fichier `graphemes-fr.ts` et les transforme en instances de type `Grapheme`, elle renvoie un objet de type `LanguageGraphemes`.

Veillez à modifier le fichier `app.module.ts` afin qu'il inclue `GraphemeService `dans les `providers`.

**Exercice**

En utilisant `GraphemeService `dans le composant `dictation`, vous récupérerez les graphèmes à l'initialisation du composant dans la fonction `ngOnInit `qui doit être déjà déclaré si vous avez utilisé `angular-cli `pour généré le fichier.

Vous transformerez ainsi la variable `boardGraphemes `qui était jusqu'ici de type `string[]` par une variable de type `Grapheme[]` et dont le contenu est l'ensemble des voyelles et des consonnes.

```typescript
// Code à mettre dans le ngOnInit après l'appel à getGraphemes()
this.boardGraphemes = [
  ...this.graphemes.vowels,
  ...this.graphemes.consonants
];
```

Maintenant, il faut modifier cette partie du fichier `dictation.component.html` pour utiliser la propriété `representation `des graphèmes :

```html
<div
  *ngFor="let rep of graphemeRow(row)"
  class="col-1 box">
  <board-grapheme class="in-box" [representation]="rep"></board-grapheme>
</div>
```

Vous devriez voir à nouveau les lettres s'afficher.
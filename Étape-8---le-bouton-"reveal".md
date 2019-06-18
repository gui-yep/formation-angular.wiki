Vous avez dû remarquer que pour l'instant, notre component `reveal-button` ne fonctionne pas, nous allons y remédier.

# Le bouton "Reveal"

Avant toute chose, il va falloir que le `dictation.component` transmette au `reveal-button` le mot courant. Rajoutez le décorateur `@Input` à la propriété `currentWord` dans `dictation.component.ts` puis modifiez le template html comme ceci, dans `dictation.component.html` :

```html
<app-reveal-button [word]="currentWord"></app-reveal-button>
```

Il ne vous reste plus qu'à modifier le fichier `reveal-button.component.html` comme ceci : 

```html
<button class="btn btn-primary btn-sm" (click)="toggleWord()">
  <span class="oi oi-{{name}}">
    {{currentWord}}
  </span>
</button>
```

Rajoutez ensuite, dans `reveal-button.ts`, la fonction `toggleWord()` ainsi que les propriétés suivantes : 

```ts
  name = "eye";
  currentWord = '';
  @Input() word: Word;


  toggleWord() {
    if (this.name === "eye") {
      this.name = "";
      this.currentWord = this.word.fileName;
    } else {
      this.name = "eye";
      this.currentWord = "";
    }
  }
```

Et voilà, vous pouvez à présent révéler le mot courant en cliquant sur le bouton.
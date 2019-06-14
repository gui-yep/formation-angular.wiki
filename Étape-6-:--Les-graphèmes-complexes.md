Maintenant que notre application fonctionne à peu près, il nous reste encore quelques fonctionnalités à implémenter. Commençons par les graphèmes complexes

# Les graphèmes complexes

Pour l'instant, notre bouton "Ou, Oi, Eau" ne sert à rien. Faisons en sorte qu'il appelle un autre component `board` composé de graphèmes complexes.

Rajoutez ces lignes de code à `dictation.component.ts`, juste après les `import `et avant le décorateur `@Component` :

```ts
enum GraphemeType {
  simple,
  complex
}
```

Rajoutez ensuite ces 3 propriétés dans le `DictationComponent `: 

```ts
boardGraphemesType: GraphemeType = GraphemeType.simple;
boardButtonText = "Ou, Oi, Eau";
boardArrowOrientation = "right";
```

Puis ajoutez la fonction qui permettra de changer de board lorsque l'on cliquera sur le bouton :

```ts
toggleBoardGraphemes() {
    if (this.boardGraphemesType === GraphemeType.simple) {
      this.boardGraphemes = this.graphemes.complexes;
      this.boardButtonText = "a, â, e";
      this.boardArrowOrientation = "left";
      this.boardGraphemesType = GraphemeType.complex;
    } else {
      this.boardGraphemes = [
        ...this.graphemes.vowels,
        ...this.graphemes.consonants
      ];
      this.boardButtonText = "Ou, Oi, Eau";
      this.boardArrowOrientation = "right";
      this.boardGraphemesType = GraphemeType.simple;
    }
  }
````

Vous pouvez à présent modifier le template `Html `de `dictation.component.html` comme ceci :

```html
<app-icon-button name="arrow-thick-{{boardArrowOrientation}}" text=" {{boardButtonText}}" (click)="toggleBoardGraphemes()"></app-icon-button>
```

Et voilà, vous pouvez à présent changer les graphèmes du `board`.
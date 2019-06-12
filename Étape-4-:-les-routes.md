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


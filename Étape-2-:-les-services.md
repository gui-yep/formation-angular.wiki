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

## `playSound`

La seule fonction que notre service va contenir est la fonction `playSound `qui prend un nom de fichier (sans l'extension qui sera tout le temps `.mp3` pour une compatibilité avec tous les navigateurs), qui va créer une objet javascript [`Audio`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement)avec le nom de fichier et le jouer.

Cette fonction renverra une promesse qui sera `resolve `au moment ou l’événement `ended `sera déclenché et `reject `si l'événement `error `est déclenché (Voir [la liste des événements audio](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Media_events)).

On a de la chance car la fonction [`play`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play)de l'API [`HTMLMediaElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement)renvoit déjà une Promise. Elle est pas belle la vie !

Notre classe `SoundService `est donc toute simple :

import { Injectable } from "@angular/core";

```typescript
@Injectable()
export class SoundService {
  rootDir = "assets/sounds";

  playSound(filename) {
    const a = new Audio(`${this.rootDir}/${filename}.mp3`);
    return a.play();
  }
}
```

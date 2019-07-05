Il faut avouer que ce n'est pas très pratique pour l'utilisateur de devoir lancer l'application avec des lignes de commandes. Nous allons donc faire en sorte que l'on puisse la lancer depuis un fichier `.exe`. Pour cela, nous allons avoir besoin d'[Electron](https://electronjs.org/).

# Ajouter Electron au projet

À la racine du projet, exécutez la commande : 

`npm i -D electron`

puis :

`npm i -D @types/electron`

# Configurer Electron

Nous allons maintenant configurer Electron afin qu'il puisse contenir notre application. Commencez par créer un nouveau dossier `electron` à la racine du projet. Ce dossier contiendra tout ce qui est relatif à Electron.

À l'intérieur de ce dossier, créez deux nouveaux fichiers, `main.ts` et `tsconfig.json`.

Le contenu du fichier `tsconfig.json` est similaire à celui du fichier du même nom qui se trouve à la racine de l'application. Vous pouvez copier/coller le code. Attention cependant, il faut modifier la propriété "module". Elle doit être `commonjs` au lieu de `es2015` ou `esnext`. Le code final du fichier ressemble à ceci : 

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist",
    "sourceMap": true,
    "declaration": false,
    "module": "commonjs",
    "moduleResolution": "node",
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "importHelpers": true,
    "target": "es2015",
    "typeRoots": [
      "node_modules/@types"
    ],
    "lib": [
      "es2018",
      "dom"
    ]
  }
}
```

_Note : Notez également le changement à la propriété `outDir`, qui passe à juste `./dist`._

Occupons-nous maintenant du fichier `main.ts`. Il faut tout d'abord importer les dépendances requises :

```ts
import { app, BrowserWindow } from 'electron'
import * as path from 'path'
import * as url from 'url'

require('../../server.js');
```

ensuite, nous créons une variable qui contient une référence à la fenêtre du navigateur que l'on va créer : 

```ts
let win: BrowserWindow
```

Il nous faut ensuite créer des `listeners `pour l'application que l'on a importée : 

```ts
app.on('ready', createWindow)

app.on('activate', () => {
  if (win === null) {
    createWindow()
  }
})
```

_Note : Le `listener` `activate` n'est nécessaire que pour compiler l'application pour MacOS, qui se comporte différemment des autres systèmes d'exploitation._

Nous allons ensuite créer la fonction `createWindow()`, qui va se charger de créer une fenêtre [Chromium](https://www.chromium.org/) qui contiendra notre application. Voici son code : 

```ts
function createWindow() {
  win = new BrowserWindow({ width: 800, height: 600 })

  win.loadURL(
    url.format({
      pathname: path.join(__dirname, `/../../dist/formation-angular/index.html`),
      protocol: 'file:',
      slashes: true,
    })
  )

  setTimeout(function () {
    win.reload();
  }, 2000);

  win.webContents.openDevTools()

  win.on('closed', () => {
    win = null
  })
}
```

_Notes : la ligne `win.webContents.openDevTools()` ne nous sert qu'à ouvrir les outils de développement à l'ouverture de la fenêtre. N'hésitez pas à supprimer cette ligne ultérieurement, quand l'application sera finalisée._

_Le timer, quant à lui, constitue une solution à un problème d'`electron` qui fait que le contenu n'est pas chargé tout de suite à la création de la fenêtre_

# Compilation de `main.ts` et démarrage d'Electron

Afin de pouvoir compiler notre `main.ts` en Javascript, il nous faut créer un nouveau script et spécifier à Electron le chemin d'entrée de l'application. À la racine du projet, ouvrez le fichier `package.json`, rajoutez une propriété `main` ainsi qu'un nouveau script nommé `electron `comme ceci : 

```ts
{
  "name": "formation-angular",
  "version": "0.0.0",
  "main": "electron/dist/main.js",
  "scripts": {
    "ng": "ng",
    "start": "ng serve --proxy-config proxy.conf.json",
    "build": "ng build",
    "test": "ng test",
    "lint": "ng lint",
    "e2e": "ng e2e",
    "electron": "ng build --base-href ./ && tsc --p electron &&  start cmd.exe /c indexchanger.bat && electron ."
  }
[...]
```

Vous pouvez remarquer l'utilisation d'un fichier `.bat` que nous allons créer à la racine du projet. 

`indexchanger.bat` nous sert à modifier le fichier index.html qui va être généré lors de la compilation. En effet, bizarrement, le fichier généré ne contient pas la bonne `base`. Voici le code de `indexchanger.bat` : 

```bat
cd dist/formation-angular

@echo off
setlocal enabledelayedexpansion

rem file name
Set infile=index.html

rem what to find
Set find=./

rem value to replace
Set replace=http://localhost:3000/

@echo off
setlocal enabledelayedexpansion
set COUNT=0
for /F "tokens=* delims=," %%n in (!infile!) do (
set LINE=%%n
set TMPR=!LINE:%find%=%replace%!
Echo !TMPR!>>tmp.txt
)
move tmp.txt %infile%
pause
```

Il ne nous reste plus qu'à modifier légèrement le fichier server.js en lui rajoutant cette ligne, juste après la déclaration des variables : 

```js
app.use(express.static(__dirname + '/dist/formation-angular'));
```

Vous pouvez vérifier que votre application fonctionne bien en lançant la commande `npm run electron` depuis la racine du projet. Normalement, une fenêtre s'ouvre et ouvre l'application.

# Electron Packager

Nous avons réussi à nous passer de navigateur (bien qu'en réalité, la fenêtre ouverte par `electron` est une fenêtre `Chromium`), mais pour l'instant nous avons toujours besoin de lancer l'application via des lignes de commande, ce qui n'est pas très pratique. Grâce à [electron packager](https://github.com/electron-userland/electron-packager), nous allons pouvoir en faire un exécutable.

Il nous faut tout d'abord installer `electron-packager`, de manière globale et en tant que dépendance du projet, ainsi que la librairie `express` qui va servir les fichiers à l'application. Depuis la racine de l'application, lancez les trois lignes de commandes suivantes : 

```
npm install electron-packager -g
npm install electron-packager --save-dev
npm install express
```

Il ne vous reste plus qu'à lancer la compilation du code en fonction de votre système d'exploitation et de son architecture (n'oubliez pas, dans `main.ts`, d'enlever la ligne de code servant à ouvrir automatiquement les outils de développement), par exemple avec : 

`electron-packager ./ --platform=win32 --arch=x64`

Cela peut prendre un peu de temps.

Une fois la compilation effectuée, un nouveau dossier nommé `formation-angular-win32-x64` devrait avoir fait son apparition à la racine de votre projet. Ouvrez-le et exécutez le fichier `formation-angular.exe`. Vous pouvez à présent lancer votre application sans aucune ligne de code.

_Note : Il se peut que vous arriviez sur une fenêtre blanche, auquel cas il vous suffit de taper `Ctrl + R` pour recharger l'application._
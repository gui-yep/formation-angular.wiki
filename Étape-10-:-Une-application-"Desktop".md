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
    "outDir": "./dist/out-tsc",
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




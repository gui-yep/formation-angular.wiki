Il serait bien qu'en fonction du niveau de l'enfant (0, 1 ou 2), la dictée propose différents mots, plus ou moins compliqués.

# Les configurations.

Pour faire cela, nous allons avoir besoin de trois composants : `admin-config.component`, `admin.component` et `config.component`. Vous pouvez les créer grâce à `Angular-CLI`.

Voici le code de `admin-config.component.html` : 

```html
<ul>
  <li *ngFor="let config of configs">
    {{levelEnum[config.id]}}
    <app-icon-button title="Éditer" name="pencil" routerLink="/config/{{config.id}}"></app-icon-button>
  </li>
</ul>
```

Et celui de `admin-config.component.ts` : 

```ts
import { Component, OnInit } from "@angular/core";

import { Config } from "../config/config.model";
import { ConfigService } from "../config/config.service";
import { ChildLevel } from "../child/child.model";

@Component({
  selector: "app-admin-config",
  templateUrl: "./admin-config.component.html"
})
export class AdminConfigComponent implements OnInit {
  configs: Config[];
  levelEnum = ChildLevel;
  constructor(private configService: ConfigService) {}

  ngOnInit() {
    this.fetchConfigs();
  }

  fetchConfigs() {
    this.configService.getConfigs().subscribe(configs => {
      this.configs = configs;
    });
  }
}
```
 
Comme vous pouvez le constater dans les `import`, ce component a besoin des fichiers config.service.ts et config.model.ts, nous allons donc les créer.

Dans le dossier `app/config`, créez `config.service.ts` : 

```ts
import { Injectable } from "@angular/core";
import { HttpClient, HttpHeaders } from "@angular/common/http";

import { Observable } from "rxjs";
import { map } from "rxjs/operators";

import { Config } from "./config.model";

const httpOptions = {
  headers: new HttpHeaders({ "Content-Type": "application/json" })
};

@Injectable()
export class ConfigService {
  private configsUrl = "api/configs";

  constructor(private http: HttpClient) {}

  getConfigs(): Observable<Config[]> {
    return this.http
      .get<Config[]>(this.configsUrl)
      .pipe(map(config => config as Config[]));
  }

  getConfig(id: number): Observable<Config> {
    return this.http.get<Config>(`${this.configsUrl}/${id}`);
  }

  addConfig(config: Config): Observable<Config> {
    return this.http.post<Config>(this.configsUrl, config, httpOptions);
  }

  saveConfig(config: Config): Observable<Config> {
    return this.http.put<Config>(
      `${this.configsUrl}/${config.id}`,
      config,
      httpOptions
    );
  }
}
```

Ainsi que le fichier config.model.ts : 

```ts
export type Config = {
  id: number;
  isAlphabeticOrder: boolean;
  isCursiveFont: boolean;
  isUpperCase: boolean;
  areMutedGraphemesDisplayed: boolean;
  areComplexGraphemesDisplayed: boolean;
  areComplexGraphemesGrouped: boolean;
  useAccents: boolean;
  filterWordsWithMutedGraphemes: boolean;
  filterWordsWithComplexGraphemes: boolean;
  filterWordsWithAccents: boolean;
};
```

N'oubliez pas d'ajouter `ConfigService` au tableau des `providers` dans `app.module.ts`.

Voici ensuite le code du fichier `admin.component.html` : 

```html
<app-icon-button name="arrow-thick-left" routerLink="/"></app-icon-button>
<app-icon-button name="people" text="Enfants" routerLink="/admin/children"></app-icon-button>
<app-icon-button name="bar-chart" text="Niveaux" routerLink="/admin/config"></app-icon-button>
```

Et celui du fichier `admin.component.ts` : 

```ts
import { Component } from "@angular/core";

@Component({
  selector: "app-admin",
  templateUrl: "./admin.component.html"
})
export class AdminComponent {
  constructor() {}
}
```

Voici enfin le code du fichier `config.component.html` : 

```html
<app-icon-button name="arrow-thick-left" (click)="goBack()"></app-icon-button>
<div *ngIf="config">
  <h1>Configuration du niveau</h1>
  <form (ngSubmit)="onSubmit()">
    <div class="row">
      <div class="col">
        <div>
          <label for="alphabetic-order">Ordre alphabétique
            <input [(ngModel)]="config.isAlphabeticOrder" type="checkbox" id="alphabetic-order" name="alphabetic-order">
          </label>
        </div>
        <div>
          <label for="cursive-font">
            Écriture cursive
            <!-- cursive font can't be in upper case -->
            <input [(ngModel)]="config.isCursiveFont" (change)="config.isUpperCase=false" type="checkbox"
              id="cursive-font" name="cursive-font">
          </label>
        </div>
        <div *ngIf="!config.isCursiveFont">
          <label for="upper-case">
            En majuscule
            <input [(ngModel)]="config.isUpperCase" type="checkbox" id="upper-case" name="upper-case">
          </label>
        </div>
        <div>
          <label for="muted-graphemes-displayed">
            Afficher les lettres muettes
            <input [(ngModel)]="config.areMutedGraphemesDisplayed" type="checkbox" id="muted-graphemes-displayed"
              name="muted-graphemes-displayed">
          </label>
        </div>
        <div>
          <label for="complex-graphemes-displayed">
            Afficher les graphèmes complexes
            <input [(ngModel)]="config.areComplexGraphemesDisplayed" type="checkbox" id="complex-graphemes-displayed"
              name="complex-graphemes-displayed">
          </label>
        </div>
        <div>
          <label for="complex-graphemes-grouped">
            Grouper les graphèmes complexes
            <input [(ngModel)]="config.areComplexGraphemesGrouped" type="checkbox" id="complex-graphemes-grouped"
              name="complex-graphemes-grouped">
          </label>
        </div>
        <div>
          <label for="use-accent">
            Différencier lettres et lettres accentuées
            <input [(ngModel)]="config.useAccents" type="checkbox" id="use-accent" name="use-accent">
          </label>
        </div>
      </div>
      <div class="col">
        <fieldset>
          <legend>Enlever les mots</legend>
          <div>
            <label for="filter-with-muted-graphemes">
              Avec lettres muettes
              <input [(ngModel)]="config.filterWordsWithMutedGraphemes" type="checkbox" id="filter-with-muted-graphemes"
                name="filter-with-muted-graphemes">
            </label>
          </div>
          <div>
            <label for="filter-with-complex-graphemes">
              Avec graphemes complexes
              <input [(ngModel)]="config.filterWordsWithComplexGraphemes" type="checkbox"
                id="filter-with-complex-graphemes" name="filter-with-complex-graphemes">
            </label>
          </div>
          <div>
            <label for="filter-with-accents">
              Avec accents
              <input [(ngModel)]="config.filterWordsWithAccents" type="checkbox" id="filter-with-accents"
                name="filter-with-accents">
            </label>
          </div>
        </fieldset>
      </div>
    </div>
    <button type="submit">Enregistrer</button>
  </form>
</div>
```

Et enfin, le code de `config.component.ts` : 

```ts
import { Component, OnInit } from "@angular/core";
import { ActivatedRoute } from "@angular/router";
import { Location } from "@angular/common";

import { ConfigService } from "./config.service";
import { Config } from "./config.model";

@Component({
  selector: "app-config",
  templateUrl: "./config.component.html",
  styleUrls: ["./config.component.css"]
})
export class ConfigComponent implements OnInit {
  config: Config;

  constructor(
    private route: ActivatedRoute,
    private configService: ConfigService,
    private location: Location
  ) { }

  ngOnInit() {
    const id = this.route.snapshot.paramMap.get("id");
    if (id !== null) {
      this.configService.getConfig(+id).subscribe(config => {
        this.config = config;
      });
    }
  }

  goBack() {
    this.location.back();
  }

  onSubmit() {
    this.configService.saveConfig(this.config).subscribe(config => {
      this.goBack();
    });
  }
}
```

Ensuite, rajoutez les routes suivantes au fichier `app-routing.module.ts` en vous assurant de bien les faire figurer dans les `imports` : 

```ts
  { path: "admin", component: AdminComponent },
  { path: "admin/children", component: AdminChildComponent },
  { path: "admin/config", component: AdminConfigComponent },
  { path: "config/:id", component: ConfigComponent }
```

Il ne nous reste plus qu'à modifier le component `dictation`, afin qu'il référence bien les nouveaux components.

```ts
<div *ngIf="currentConfig && currentConfig.areComplexGraphemesGrouped" class="text-center row-margin-top" class="text-center word-row">
    <app-icon-button name="arrow-thick-{{boardArrowOrientation}}" text=" {{boardButtonText}}"
      (click)="toggleBoardGraphemes()">
    </app-icon-button>
</div>
```

Modifiez également le fichier `dictation.component.ts` : 

```ts
export class DictationComponent implements OnInit {

  @Input() currentWord: Word;
  currentChild: Child;
  currentConfig: Config;
  words: Word[];
  graphemes: LanguageGraphemes;
  boardGraphemes: Grapheme[];
  boardGraphemesType: GraphemeType = GraphemeType.simple;
  boardButtonText = " Ou, Oi, Eau";
  boardArrowOrientation = "right";

  graphemeRow(num: number) {
    const rowLength = 11;
    const start = num * rowLength;
    return this.boardGraphemes.slice(start, start + rowLength);
  }

  constructor(
    private graphemeService: GraphemeService,
    private wordService: WordService,
    private soundService: SoundService,
    private location: Location,
    private childService: ChildService,
    private route: ActivatedRoute,
    private configService: ConfigService
  ) { }

  ngOnInit() {
    const id = this.route.snapshot.paramMap.get("id");

    if (id !== null) {
      this.childService.getChild(+id).subscribe(child => {
        this.currentChild = child;
        // TODO : get child's config inside childService
        this.configService
          .getConfig(child.configId)
          .subscribe(config => (this.currentConfig = config));
      });
    }
```

Vous pouvez, pour des raisons de lisibilité, rajouter le fichier `icon-button.css` dans le dossier `app/icon-button` : 

```css
button {
  margin: 5px;
}
```
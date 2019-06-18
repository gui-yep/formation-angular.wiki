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
  selector: "admin-config",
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
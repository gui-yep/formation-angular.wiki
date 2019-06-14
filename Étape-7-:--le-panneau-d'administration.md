Dans notre application, nous pouvons ajouter ou modifier des comptes pour les enfants, mais ce serait bien si on pouvait les supprimer également. Pour cela, nous allons créer un panneau d'administrateur.

# Le panneau d'administration

À partir d'`Angular-CLI`, créez un nouveau component nommé `admin-child` :

`ng g component --skipTests=true admin-child`

Voici le code de `admin-child.component.html` : 

```html
<app-icon-button name="arrow-thick-left" (click)="goBack()"></app-icon-button>
<ul>
  <li *ngFor="let child of children">
    {{child.name}}
    <app-icon-button title="Éditer" name="pencil" routerLink="/child/{{child.id}}"></app-icon-button>
    <app-icon-button title="Supprimer" name="circle-x" (click)="deleteChild(child)"></app-icon-button>
  </li>
</ul>
```

Et celui de `admin-child.component.ts` : 

```ts
import { Component, OnInit } from "@angular/core";
import { Location } from "@angular/common";

import { Child } from "../child/child.model";
import { ChildService } from "../child/child.service";

@Component({
  selector: "app-admin-child",
  templateUrl: "./admin-child.component.html",
  styleUrls: ["./admin-child.component.css"]
})
export class AdminChildComponent implements OnInit {
  children: Child[];

  constructor(private childService: ChildService, private location: Location) {}

  ngOnInit() {
    this.fetchChildren();
  }

  goBack(): void {
    this.location.back();
  }

  fetchChildren() {
    this.childService.getChildren().subscribe(children => {
      this.children = children;
    });
  }

  deleteChild(child) {
    this.childService.deleteChild(child).subscribe(() => {
      this.children = this.children.filter(c => c !== child);
    });
  }
}
```

Il nous reste à créer une route pour ce component. Rajoutez cette ligne à `app-routing.module.ts`, sans oublier de le rajouter dans les `import` : 

```ts
{ path: "admin", component: AdminChildComponent }
```

Il ne nous reste plus qu'à ajouter cette route au bouton en forme de clé à molette, dans `dashboard.component.html` : 

```html
<app-icon-button name="wrench" routerLink="/admin"></app-icon-button>
```

Et voilà, votre panneau d'administration devrait être fonctionnel. N'hésitez pas à rajouter quelques styles CSS personnalisés dans `admin-child.component.css` pour embellir le tout, comme ceci par exemple :

```css
li {
  margin: 5px;
}

app-icon-button {
  margin-right: 5px;
}
```
## Description

The Navigation Bar is a tree-like menu for navigating the website.

## Creating the `routing.ts` files

In the routing files, named with the postfix `routing.ts`, the routes of the website are defined. They have to be created manually for new components. See [File Structure](https://github.com/Xyna-Factory/xyna-zeta/wiki/File-structure) for an overview of the files and directories in a Zeta project.

It's recommended to use [Visual Studio Code](https://github.com/Xyna-Factory/xyna-zeta/wiki/VS-Code). When doing so, the routing file can be created by right-clicking the component and selecting "Generate Route".

This will create a file `<projectName>.routing.ts`, where `<projectName>` is the name of the project.
```js
import { Routes, RouterModule } from '@angular/router';
 	
const routes: Routes = [
  {  },
];
	
export const meinNeuesProjektRoutes = RouterModule.forChild(routes);
```

## File structure

The Angular CLI creates the root component, called `AppComponent`. It's located in the directory `app`, which contains the content of the project.

The following example shows a component `meinNeuesProjektComponent` with two sub pages in separate components `KundenComponent` and `StandorteComponent`.

![Navi](https://github.com/user-attachments/assets/4a95d81d-2d44-4872-ad8f-d7c8526b8956)

This corresponds to the following file structure:

![Navi_Ordnerstruktur](https://github.com/user-attachments/assets/86be1a51-fc6f-4ecb-a45a-e240a8f085d8)

## Creating navigation elements and routes to `routing.ts` files

### 1) Adding the navigation element as a constant

```js
import { Routes, RouterModule } from '@angular/router';
 	
export const ROUTES = {
   KUNDEN: 'Kunden',
   STANDORTE : 'Standorte'
};
	
   
const routes: Routes = [
    {  },
];
	
export const meinNeuesProjektRoutes = RouterModule.forChild(routes);
```

![NaviZiel](https://github.com/user-attachments/assets/5339cf39-65cc-4568-9231-ad74440f98c2)

### 2) Adding/exporting the array with the configured routes as constants

#### 2a) Making the project component the root

```js
const root = 'meinNeuesProjekt';
```

#### 2b) Setting the start page as the default route

The first entry sets the default route via `redirectTo` to `root`. It is applied when no sub path is given in a called URL.

```js
import { Routes, RouterModule } from '@angular/router';
 	
const root = 'meinNeuesProjekt';
 	
export const ROUTES = {
    KUNDEN: 'Kunden',
    STANDORTE : 'Standorte'
};
	 
	  
const ProjektRoutes: Routes = [
    { 
       path: '' ,
       redirectTo: root,
       pathMatch: 'full'
    },
 
    {
       path: root,
       component:......
];
	
export const meinNeuesProjektRoutes = RouterModule.forChild(routes)
```

#### 2c) Configuration of sub routes

To add sub components in the navigation, their paths (in this case `KUNDEN` and `STANDORTE`) need to be added.

![Navi_Kinder](https://github.com/user-attachments/assets/2866233e-d0e3-4d44-9aee-ebefea2558ac)

```js
import { Routes, RouterModule } from '@angular/router';
 	
const root = 'meinNeuesProjekt';
 	
export const ROUTES = {
    KUNDEN: 'Kunden',
    STANDORTE : 'Standorte'
};
	 
	  
const ProjektRoutes: Routes = [
    { 
       path: '' ,
       redirectTo: root,
       pathMatch: 'full'
    },
	
    {
       path: root,
       component: meinNeuesProjektComponent,
        	
        children: [{
           path: ROUTES.KUNDEN,                                                         // customers)
           redirectTo: ROUTES.KUNDEN + '/',
           pathMatch: 'full'
        },
           {
               path: ROUTES.KUNDEN + '/:id',                                            // specific customer)
               component: KundenComponent }
        ]},
     	
    [Analog für Standorte]
 ];
 
	
export const meinNeuesProjektRoutes = RouterModule.forChild(routes);
```

## Adding the router outlet in app components

The router outlet has to be added to the app component (`app.component.html`)

```html
<router-outlet></router-outlet>
```

## Hierarchically structured navigation bar

Even with a flat route hierarchy, there can be sub elements in the navigation bar.

```js
 navListItems: XcNavListItem[] = [
   {
     name: 'Kunde',
       collapsed: true,       // bestimmt, ob die Kinder bei Webseitenstart geöffnet angezeigt werden (optional; default: true)
       children: [
         {link: 'Kunden', name: 'Kundendaten'},
         {link: 'Standorte', name: 'Standorte'}
     ]
   }
 ];
```

![NaviHierarchie](https://github.com/user-attachments/assets/812d49fe-f88c-4f6f-970d-4ddc2cd3d072)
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

1. Adding the navigation element as a constant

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

While uppercase `KUNDEN` and `STANDORTE` TODO

# !!! TODO !!! 
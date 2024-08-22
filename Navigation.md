## Description

The Navigation Bar is a tree-like menu for navigating the website.

## routing.ts files

In the routing files, which end with `routing.ts`, the routes of the website are defined. They have to be created manually for new components. See [File Structure](https://github.com/Xyna-Factory/xyna-zeta/wiki/File-structure) for an overview of the files and directories in a Zeta project.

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

The Angular CLI creates the root component, called `AppComponent`. It is located in the directory `app`, which contains the content of the project.

# !!! TODO !!! 
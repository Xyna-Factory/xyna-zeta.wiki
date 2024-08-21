## Description

Starting a Zeta application opens a login dialog and optionally lets the user choose the GUI language. Authentication is possible via credentials or smart card.

![LoginSession0_3_2](https://github.com/user-attachments/assets/cdecd163-7b20-48d6-8692-2e34a484dc76)

## Hints

* The available login methods and languages are set up in the [environment files](https://github.com/Xyna-Factory/xyna-zeta/wiki/Environment)
* The authentication component `auth` contains the needed functionality and the api service wraps all http accesses - no manual http requests are necessary

## Usage

### Guard

Zeta provides the Guard `CanActivate`, see `auth.guard.ts`. Depening on success of the login, it decides whether to active the requested root.

### Example Implementation

The routing is set up in `app.routing.ts` as follows:
```js
import { AuthGuard } from '@zeta/auth';

export const AppRoutes: Routes = [
   { path: '' , children: ProjectRoutes, canActivate: [AuthGuard] },
   ...ZetaRoutes];
```

The routes of the [XcMenu](https://github.com/Xyna-Factory/xyna-zeta/wiki/XcMenu) must be added to the `children`. They are to be configured and exported in `newProject.routing.ts`:
```js
export const ProjectRoutes: Routes = [...]
```

For more details see the documentation of the [Navigation bar](https://github.com/Xyna-Factory/xyna-zeta/wiki/Navigation).

## Features of the `auth` component

* TODO

# !!! TODO !!!

Was kann die auth-Komponente?
Login-Möglichkeit mit User-Credentials oder SmartCard[ siehe dafür](https://gipwiki.gip.com/wiki/Zeta_Framework/Environment)
Login-Möglichkeit für mehrere Sprachen[ siehe dafür](https://gipwiki.gip.com/wiki/Zeta_Framework/Environment)
Verwendung einer eigenen Login-Komponenten (s.u.)
Kommunikation mit dem REST-Backend.
Automatische Umleitung bei Session Timeout.
Bei (erneuter) erfolgreicher Anmeldung, Rückkehr zum vorigen Status.
Management von Rechten.
Management der Session: http-Cookies/Login/Logout.

Weitere Details unter: [Auth-Service](https://gipwiki.gip.com/wiki/Auth-Service)

Eigene Auth-Komponente

Es ist davon abzuraten, Zeta-Dateien zu bearbeiten, aber manche Projekte verlangen, dass sie eine Login-Möglichkeit mit projektspezifischer Logik und/oder projektspezifischem Style besitzen. Wie dies nichtinvasiv funktioniert:
Anleitung
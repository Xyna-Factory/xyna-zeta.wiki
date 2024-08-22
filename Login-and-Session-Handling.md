## Description

Starting a Zeta application opens a login dialog and optionally lets the user choose the GUI language. Authentication is possible via credentials or smart card.

![LoginSession0_3_2](https://github.com/user-attachments/assets/cdecd163-7b20-48d6-8692-2e34a484dc76)

## Hints

* The available login methods and languages are set up in the [environment files](https://github.com/Xyna-Factory/xyna-zeta/wiki/Environment)
* The authentication component `Auth` contains the needed functionality and the api service wraps all http accesses - no manual http requests are necessary

## Features

* Login via credentials or smart card
* Support for multiple languages
* Right management
* Management of the session: cookies/login/logout
* Communication with the backend via REST
* Automatic forwarding when a sessions times out
* Restoring previous state after relogin
* Customization by inheriting from `Auth` and extending it

## Usage

### Guard

Zeta provides the Guard `CanActivate`, see `auth.guard.ts`. Depending on success of the login, it decides whether to active the requested root.

### Example Implementation

The routing is set up in `app.routing.ts` as follows:
```js
import { AuthGuard } from '@zeta/auth';

export const AppRoutes: Routes = [
   { path: '' , children: ProjectRoutes, canActivate: [AuthGuard] },
   ...ZetaRoutes];
```

The routes of the [Navigation bar](https://github.com/Xyna-Factory/xyna-zeta/wiki/Navigation) must be added to the `children`. They are to be configured and exported in `newProject.routing.ts`:
```js
export const ProjectRoutes: Routes = [...]
```

For more details see the documentation of the [Navigation bar](https://github.com/Xyna-Factory/xyna-zeta/wiki/Navigation).
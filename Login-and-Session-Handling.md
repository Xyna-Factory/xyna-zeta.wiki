## Description

Starting a Zeta application opens a login dialog and optionally lets the user choose the language. Authentication is possible via credentials or smart card.

![LoginSession0_3_2](https://github.com/user-attachments/assets/cdecd163-7b20-48d6-8692-2e34a484dc76)

# !!! TODO !!!

Allgemeines

Beim Starten der Applikation öffnet sich ein Login-Fenster. In diesem kann der Benutzer die Sprache der GUI wählen, falls die GUI mehrsprachig angeboten wird.
Das wohl wichtigste Feature der Login-Maske ist Zweifels ohne das Einloggen, was er entweder mit der Hilfe seiner Daten (credentialsLogin) oder mit einer SmartCard kann.
Mit welcher Sprache und mit welcher Methode ein Benutzer sich einloggen lann, legt jedes Projekt in der auth-Property der Environment (environment.ts und environment.prod.ts) selbst fest.

Siehe dafür (LINK)

Die Authentifizierungs-Kompontente (auth) gehört zum Zeta Framework und muss nur mit wenigen Codezeilen in die projekteigene Komponente eingebunden werden. Der Api-Service kapselt den http-Service und der Nutzer muss nie direkt auf den http-Service zugreifen.



Der Guard

Das Zeta Framework bietet den Guard CanActivate, der entscheidet (je nachdem ob der Login erfolgreich war oder nicht) ob die gewünschte Route aktiviert werden darf. Im Zeta Framework ist der Guard unter auth.guard.ts implementiert.

Code

Um die Authentifizierung nutzen zu können, muss in der projekteigenen Komponente folgendes implementiert werden:

1. Öffnen

 app.routing.ts

2. Einfügen

export const AppRoutes: Routes = [
   { path: '' , children: ProjectRoutes, canActivate: [AuthGuard] },
   ...ZetaRoutes]; 

3. Unter children sind die Routen des Navigationsmenüs einzutragen. Sie werden in

newProject.routing.ts

konfiguriert und dort als Konstante exportiert:

export const ProjectRoutes: Routes = [...]

Details zur Konfiguration der Navigationsleiste und Routen unter [Zeta Framework/Navigationsleisten](https://gipwiki.gip.com/wiki/Zeta_Framework/Navigationsleisten)

4. Import (falls nicht automatisch)

 import { AuthGuard } from '@zeta/auth';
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
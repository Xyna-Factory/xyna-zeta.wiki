# Instructions on how to perform a Zeta upgrade for your project
1. use the desired release tag of xyna-zeta in your project
1. if there is an Angular update, too, perform the steps from [here](https://update.angular.io/?l=2&v=14.0-16.0)
    1. choose the target Angular version corresponding to the one used by Zeta (see `zeta/package.json`)
1. update your `package.json` analogously to `zeta/package.json` and recreate your node-modules
1. look into the Zeta release notes and perform necessary adjustments due to breaking changes

# HowTo: Update to Angular v19

## Angular aktualisieren

### Angular Update Guide
- [[Angular Update Guide](https://angular.dev/update-guide?v=17.0-19.0&l=3)](https://angular.dev/update-guide?v=17.0-19.0&l=3)

### Node.js aktualisieren
- Installiere **^18.19.1 || ^20.11.1 || ^22.0.0**
- Empfehlung Node.js v22.14.01 with long-term support

### Angular von v17 auf v18 aktualisieren
```sh
ng update @angular/core@18 @angular/cli@18
```
- Wähle die Migrationen aus, die du durchführen möchtest:
  ```
  (*) [use-application-builder] Migrate application projects to the new build system.
      (https://angular.dev/tools/cli/build-system-migration)
  ```

### Angular Material aktualisieren
```sh
ng update @angular/material@18
```

### Angular von v18 auf v19 aktualisieren
```sh
ng update @angular/core@19 @angular/cli@19
```
- Wähle die Migrationen aus, die du durchführen möchtest:
  ```
  (*) [use-application-builder] Migrate application projects to the new build system.
      (https://angular.dev/tools/cli/build-system-migration)
  ```
  ```
  (*) [provide-initializer] Replaces `APP_INITIALIZER`, `ENVIRONMENT_INITIALIZER` & `PLATFORM_INITIALIZER`
      respectively with `provideAppInitializer`, `provideEnvironmentInitializer` & `providePlatformInitializer`.
  ```

### Angular Material auf v19 aktualisieren
```sh
ng update @angular/material@19
```

## Repositorys anpassen

## Linter aktualisieren

1. `.eslintrc.json` durch `zeta/lint/root.eslint.config.js` ersetzen.
2. Anleitung in `root.eslint.config.js` abarbeiten.
3. In `package.json` nach `.eslintrc.json` suchen und durch `eslint.config.js` ersetzen.

## Abhängigkeiten aktualisieren
```sh
npm outdated
```
- Siehe `package.json` unter `/Zeta`

## `tsconfig.json` aktualisieren
- Siehe `tsconfig.json` von `xfm`

## `angular.json` anpassen
- Siehe `angular.json` von `xfm`

## `browserlist` anpassen
- Siehe `browserlist` von `xfm`

## `index.html` aktualisieren
- Ersetze folgende Meta-Tag:
  ```html
  <meta name="apple-mobile-web-app-capable" content="yes">
  ```
  durch:
  ```html
  <meta name="mobile-web-app-capable" content="yes">
  ```

## SCSS aktualisieren

### Datei `Projects/xyna/src/styles.scss` aktualisieren
- Siehe `xfm`

### SCSS-Imports aktualisieren
```sh
node update-scss-imports.js
```

### `@import`-Statements durch `@use` ersetzen.

### `app/_const.scss` anpassen
- Siehe `xfm`

### `theme_variable.scss` erstellen
- Neben `telekom.scss` ablegen (falls nötig, bei Telekom Theme).

### `@use "theme-variables" as *;` zum Telekom-Theme hinzufügen.

### Verbotene Farbvariablen in Komponenten
- `$color-white`
- `$color-black`
- `$color-white-overlay`
- `$color-black-overlay`

## `node_modules` und `package.json` neu erstellen
```sh
rm -rf impl/node_modules
rm package-lock.json
npm i
```

## Optional: Migration zur Control Flow Syntax

## `Gruntfile` anpassen
- Siehe `gruntfile` von `xfm`
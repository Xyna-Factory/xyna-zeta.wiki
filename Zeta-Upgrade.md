# Instructions on how to perform a Zeta upgrade for your project
1. use the desired release tag of xyna-zeta in your project
1. if there is an Angular update, too, perform the steps from [here](https://update.angular.io/?l=2&v=14.0-16.0)
    1. choose the target Angular version corresponding to the one used by Zeta (see `zeta/package.json`)
1. update your `package.json` analogously to `zeta/package.json` and recreate your node-modules
1. look into the Zeta release notes and perform necessary adjustments due to breaking changes

# HowTo: Update from Angular v17 to Angular v19

## 1. Updating Angular
### 1.1 Review the Update Guide:
- [[Angular Update Guide](https://angular.dev/update-guide?v=17.0-19.0&l=3)](https://angular.dev/update-guide?v=17.0-19.0&l=3)

### 1.2 Important Steps:
- **Recommended Node.js version:** v22.14.0 (LTS)
- **Install:** `^18.19.1 || ^20.11.1 || ^22.0.0`

### 1.3 Updating Angular:
#### Update to Angular v18:
```sh
ng update @angular/core@18 @angular/cli@18
```
- Select migrations (use `<space>` to mark, `<a>` for all, `<i>` to invert, `<enter>` to confirm)
  - `[use-application-builder]` Migration to the new build system ([[Details](https://angular.dev/tools/cli/build-system-migration)](https://angular.dev/tools/cli/build-system-migration))

```sh
ng update @angular/material@18
```

#### Update to Angular v19:
```sh
ng update @angular/core@19 @angular/cli@19
```
- Select migrations:
  - `[use-application-builder]` Migration to the new build system
  - `[provide-initializer]` Replaces `APP_INITIALIZER`, `ENVIRONMENT_INITIALIZER`, `PLATFORM_INITIALIZER` with `provideAppInitializer`, `provideEnvironmentInitializer`, `providePlatformInitializer`

```sh
ng update @angular/material@19
```

## 2. Update Dependencies
- Run `npm outdated` to check for outdated dependencies
- Compare `package.json` with the `package.json` from **Zeta** and update dependencies accordingly

## 3. Adjust Submodules
- Update necessary submodules to the correct tags

## 4. Adjust Linter
- Replace `.eslintrc.json` with `zeta/lint/root.eslint.config.js`
- Follow instructions in `root.eslint.config.js`
- Search for `.eslintrc.json` in `package.json` and replace it with `eslint.config.js`

## 5. Update `tsconfig.json`
- Use `tsconfig.json` from **xfm** as a reference

## 6. Adjust `angular.json`
- Use `angular.json` from **xfm** as a reference

## 7. Update `browserslist`
- Use `browserslist` from **xfm** as a reference

## 8. Update `index.html`
- Replace:
  ```html
  <meta name="apple-mobile-web-app-capable" content="yes">
  ```
  with:
  ```html
  <meta name="mobile-web-app-capable" content="yes">
  ```

## 9. Update `app.module.ts`
- Use `app.module.ts` from **xfm** as a reference

## 10. Update SCSS
### 10.1 Important Changes:
- `@import` is **deprecated** → [[Details](https://sass-lang.com/documentation/breaking-changes/import/)](https://sass-lang.com/documentation/breaking-changes/import/)
- Update `projects/xyna/src/styles.scss` (see **xfm**)

### 10.2 Update SCSS Imports (Automatically with Script)
Run the following script:
```sh
node update-scss-imports.js
```
#### `update-scss-imports.js`
```js
const fs = require('fs');
const path = require('path');

const projectRoot = path.resolve(__dirname, 'projects/xyna/src/app');
const constFilePath = path.resolve(projectRoot, '_const.scss');

function getRelativePath(filePath) {
    const relativePath = path.relative(path.dirname(filePath), constFilePath);
    return relativePath.startsWith('.') ? relativePath : `./${relativePath}`;
}

function processDirectory(directory) {
    fs.readdirSync(directory, { withFileTypes: true }).forEach(dirent => {
        const fullPath = path.join(directory, dirent.name);
        if (dirent.isDirectory()) {
            processDirectory(fullPath);
        } else if (dirent.isFile() && fullPath.endsWith('.scss')) {
            updateScssFile(fullPath);
        }
    });
}

function updateScssFile(filePath) {
    let content = fs.readFileSync(filePath, 'utf8');
    const relativePath = getRelativePath(filePath).replace(/\\/g, '/');

    const updatedContent = content.replace(
        /@import ['"]const['"];/g,
        `@use '${relativePath.replace(/_const.scss$/, 'const')}' as *;`
    );

    if (content !== updatedContent) {
        fs.writeFileSync(filePath, updatedContent, 'utf8');
        console.log(`Updated: ${filePath}`);
    }
}

processDirectory(projectRoot);
console.log('SCSS import updates completed.');
```

### 10.3 Manual Adjustments
- Replace `@import` with `@use` or `@forward`
- Adjust `app/_const.scss` (see **xfm**)
- Do **not** use the following colors in components:
  - `$color-white`, `$color-black`, `$color-white-overlay`, `$color-black-overlay`

**Optional for Telekom Themes:**
- Create the file `theme-variables.scss` next to `telekom.scss` with the following content:
  ```scss
  $color-white: #fff;
  $color-black: #000;
  $color-white-overlay: rgba($color-white, .1);
  $color-black-overlay: rgba($color-black, .1);
  ```
- Add the following to **telekom.scss**:
  ```scss
  @use "theme-variables" as *;
  ```

## 11. Adjust `/script` Folder
- Run `npm outdated`
- Compare `package.json` in the `/script` folder with **xfm** and update accordingly
- Adjust `gruntfile.js` based on **xfm Gruntfile.js**

## 12. Migration to Control Flow Syntax
Switch to the new Angular Control Flow Syntax → [Guide](https://angular.dev/reference/migrations/control-flow)

## 13. Refresh Node Modules and Package-Lock
Run the following commands in the respective directories:

**In the `/impl` folder:**
```sh
rm -rf node_modules
rm package-lock.json
npm install
```

**In the `/script` folder:**
```sh
rm -rf node_modules
rm package-lock.json
npm install
```
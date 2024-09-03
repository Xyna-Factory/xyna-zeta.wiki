## Description

A Zeta project needs environment objects for configuration of aspects like the used Xyna instance, the login method and the languages supported by the GUI.

Zeta distinguishes between environment settings for production and development. To that end, there need to be two objects of type `ZetaEnvironment` that should be stored in two separate files `environment.ts` and `environment.prod.ts`.

## Example Implementation

```js
export const environment: ZetaEnvironment = {
   production: false,
   zeta: {
     url: 'http://10.0.10.48:8080/XynaBlackEditionWebServices/io/',
     xo: {
       runtimeContext: RuntimeContext.defaultWorkspace,
       consistencyCheck: false,
     },
     auth: {
       credentialsLogin: true,
       smartCardLogin: false,
       languages: [
         { label: 'English', baseUrl: '/project_en_US/' },
         { label: 'Deutsch', baseUrl: '/project_de_DE/' }
       ],
     }
   }
};
```

## Creating releases

The Angular project can be built using `npm` to create two versions of the GUI:

* `ng build` developer build, using `environment.ts`
* `ng build --prod` or `npm run release` production build using, `environment.prod.ts`

## Authentication

The environment files are also used to set the [Authentication method](https://github.com/Xyna-Factory/xyna-zeta/wiki/Authentication).
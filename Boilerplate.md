Zeta Boilerplate is a stub website for a Zeta project.

## Description
The TypeScript project Zeta Boilerplate is already set-up to connect with a [Xyna Factory](https://github.com/Xyna-Factory/xyna/wiki/Xyna-Factory) and use the [Zeta Framework Components]( https://github.com/Xyna-Factory/xyna-zeta/wiki/Framework-Components).

## Getting started
You can clone the project from the [Git repository](https://github.com/Xyna-Factory/zeta-boilerplate/). Keep in mind that you have to recursively fetch the submodules:
```bash
git clone –recurse-submodules https://github.com/Xyna-Factory/zeta-boilerplate.git
```

## Configuration
Among other aspects, the configuration of the connection to your Xyna Factory, the login process and the available languages can be done in _environment.ts_ (for local builds) and _environment.prod.ts_ (for delivery builds):

```js
export const environment: ZetaEnvironment = {
    production: false,
    zeta: {
        // url: 'https://<ip:port>/<api-path>/',
        url: 'https://factory.xyna.com/XynaBlackEditionWebServices/io/',
        xo: {
            runtimeContext: RuntimeContext.fromWorkspace('xcars'),
            consistencyCheck: false
        },
        auth: {
            smartCardLogin: false,
            credentialsLogin: true,
            languages: [
                { label: 'English', languageKey: 'en-US' },
                { label: 'Deutsch', languageKey: 'de-DE' }
            ]
        }
    }
};
```

A common difference between the setup in _environment.ts_ and _environment.prod.ts_ would be that you use a [Workspace](https://github.com/Xyna-Factory/xyna/wiki/Workspace) as the [Runtime Context](https://github.com/Xyna-Factory/xyna/wiki/Runtime-Context) for development and an [Application](https://github.com/Xyna-Factory/xyna/wiki/Application) for the delivery build.

## Local builds
To test your project on a local webserver, you can use

```bash
[…]\zeta-boilerplate\impl> npm run start
```

Remember that you have to call this in the directory _zeta-boilerplate\impl_.

## Delivery builds
To create a delivery build to be used for production, you have to switch to the directory _zeta-boilerplate\script_ and call
```bash
[…]\zeta-boilerplate\script> npm run release
```

For more details, see [Creating Delivery Builds](https://github.com/Xyna-Factory/xyna-zeta/wiki/Creating-Delivery-Builds).

## Tutorials
Creating a simple Zeta project using Boilerplate is covered in the YouTube tutorial [First Zeta project](https://www.youtube.com/watch?v=dksoQxXpZIo).

When creating a website with Zeta, it's recommended to start your project with [Zeta Boilerplate](https://github.com/Xyna-Factory/xyna-zeta/wiki/Boilerplate). Among other things, this will give you a set of scripts to create a delivery build to be used in productive environments.

## Using gruntfile.js to create delivery builds
To create a delivery build, you have to switch to the directory _[...]\script_ (**not** _[...]\impl_ as you would use for local builds) and call
```bash
[…]\script> npm run release
```

This will run the task _release_ in _gruntfile.js_, which does not only build the GUI, but also configure it  to be used for production and compress it into a WAR to be deployed on your webserver. To achieve this, the grunt task consists of the following sub-tasks:

* Deleting the previous build/release if existing
* Creating a new build by calling npm run release in the impl directory
* Setting the baseurl and title
* Adding the copyright header
* Compressing the release into a WAR file

## Command Line Parameters
The script has optional parameters to overwrite the defaults
* _--buildDir_ – temporary directory the built is created in (default: _build_)
* _--releaseDir_ – directory the final release is going to be stored in (default: _release_)
* _--releaseVersion_ – version name of the release

## Configuration in the Script

Some settings are configured within _gruntfile.ts_ or in referenced files
* _pkg_ – package.json with release version number
* _appTitle_ – title of the application
* _appName_ – file name and path for deployment
* _copyrightHeader_ – file containing the copyright header
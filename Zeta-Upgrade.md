# Instructions on how to perform a Zeta upgrade for your project
1. use the desired release tag of xyna-zeta in your project
1. if there is an Angular update, too, perform the steps from [here](https://update.angular.io/?l=2&v=14.0-16.0)
    1. choose the target Angular version corresponding to the one used by Zeta (see `zeta/package.json`)
1. update your `package.json` analogously to `zeta/package.json` and recreate your node-modules
1. look into the Zeta release notes and perform necessary adjustments due to breaking changes
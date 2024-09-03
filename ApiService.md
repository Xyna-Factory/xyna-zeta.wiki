## Name
ApiService

## Description
The service allows easy communication with one or multiple Xyna instances without the need of manually sending REST requests or parsing their responses.

## Usage
Via injection the service can be made available to a component. It provides methods like _startOrder_, which allows calling a Workflow in Xyna and interpreting the result. To that end, xo-classes should be used, see [Data Model](https://github.com/Xyna-Factory/xyna-zeta/wiki/Data-Model). The result is received asynchrinously and handled via the subscription mechanism of the Angular library RxJS.

## Tutorials
Also see the tutorial series on the [Xyna YouTube channel](https://www.youtube.com/@XynaTV), especially:

* [First Zeta project](https://www.youtube.com/watch?v=dksoQxXpZIo)
* [Data Model](https://www.youtube.com/watch?v=HuHk4v7lG9M)
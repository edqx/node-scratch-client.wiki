Welcome to the node-scratch-client wiki.

This package is a nodejs promise-based client to connect with the Scratch web and cloud servers. This package is heavily based off https://github.com/trumank/scratch-api which the developer has discontinued.

```
// Request the module with:
const scratch = require("node-scratch-client");
```
## Properties
* `Client` 
  * See [Client](https://github.com/mytopdog/node-scratch-client/wiki/Client)

* `getProject(ProjectResolvable)`
  * ProjectResolvable
    * Project ID or [Project](https://github.com/mytopdog/node-scratch-client/wiki/Project) object.
  * Returns Promise<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>

* `getProjectCount()`
  * Returns Promise<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)]>

* `getUser(UserResolvable)`
  * UserResolvable
    * User ID or [User](https://github.com/mytopdog/node-scratch-client/wiki/User)
  * Returns Promise<[Project](https://github.com/mytopdog/node-scratch-client/wiki/User)>
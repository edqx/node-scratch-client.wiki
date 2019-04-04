## Syntax
```
new scratch.Client(options[, debug]);
```
`options` (Object)
* `username` (String)
* `password` (String)

`debug` (Function)

***
## Example
```
let scratch = require("node-scratch-client");

let Client = new scratch.Client({
  username: "",
  password: ""
});

Client.login().then(session => {
  
});
```
***
## Properties
* `Session` (Session)
* `Auth` (Object)
  * `username` (String)
  * `password` (String)

## Methods
***
### Login()
> Log into a scratch account. Returns `Promise<Session>`
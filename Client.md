## Syntax
```js
new scratch.Client(options[, debug]);
```
`options` (Object)
* `username` (String)
* `password` (String)

`debug` (Function)

## Example
```js
let scratch = require("node-scratch-client");

let Client = new scratch.Client({
  username: "griffpatch",
  password: "SecurePassword1231231231323123123123123123123123123123123123"
});

Client.login().then(session => {
  
});
```
## Properties
* `Session` A session object containing the account information. ([Session](https://github.com/mytopdog/node-scratch-client/wiki/Session))
* `Auth` An object containing authentication information ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
  * `username` The username of the user. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
  * `password` The password used to login to the user. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

## Methods
### Login()
> Log into a scratch account. Returns Promise<[Session](https://github.com/mytopdog/node-scratch-client/wiki/Session)>
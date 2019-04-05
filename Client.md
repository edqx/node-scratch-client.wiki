## Usage
```js
new Client(auth, debug)
```
* Auth Object containing authentication information. ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
  * username Username of the user to login to. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
  * password Password of the user to login to. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* Debug Function to log debugging information to. ([Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))

## Properties
### _client
> The [Client](https://github.com/mytopdog/node-scratch-client/wiki/Client/) that initiated the object. ([Client](https://github.com/mytopdog/node-scratch-client/wiki/Client/))

### auth
> An [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) containing authentication information ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
* **username** The username that was used to login. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* **password** The password that was used to login ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
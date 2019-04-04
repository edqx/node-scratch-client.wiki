## Properties
* `id` The id of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `username` The username of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `joinedTimestamp` The timestamp when the user joined Scratch ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `loginTimestamp` The timestamp when the user last logged in ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `profile` A profile object containg other user information. ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
  * `id` ???
  * `avatar` The avatarUrl of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
  * `status` The "what I'm working on" section for the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
  * `bio` The "about me" section for the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

## Methods
* `getProjects(options)`
> Get all projects shared by the user. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* `options`
  * 
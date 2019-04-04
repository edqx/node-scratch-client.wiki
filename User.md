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
### getProjects(options)
> Get all projects shared by the user. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many projects to retrieve (Max 40)
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for projects to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all projects or not. This makes the limit and offset values redundant. Note that for users with a large amount of projects, this can take a very, very long time.

### getProject(ProjectResolvable)
> Get a project shared by the user. Returns Promise<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
* ProjectResolvable - Project ID or [Project](https://github.com/mytopdog/node-scratch-client/wiki/Project) object.

### getCurating(options)
> Get all studios that the user is curating. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Studio)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many studios to retrieve (Max 40)
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for studios to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all studios or not. This makes the limit and offset values redundant. Note that for users who are curating a large amount of studios, this can take a very, very long time.

### getFavorited(options)
> Get all projects that the user has favorited. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many projects to retrieve (Max 40)
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for projects to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all projects or not. This makes the limit and offset values redundant. Note that for users who have favorited alot of projects, this can take a very, very long time.

### getFollowers(options)
> Get all users that are following the user. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/User)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many users to retrieve (Max 40)
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for users to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all users or not. This makes the limit and offset values redundant. Note that for users who have alot of followers, this can take a very, very long time.

### getFollowing(options)
> Get all users that the user is following. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/User)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many users to retrieve (Max 40)
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for users to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all users or not. This makes the limit and offset values redundant. Note that for users who are following alot of users, this can take a very, very long time.

### getMessageCount()
> Get the amount of messages that the user has received. Returns Promise<[Object]> that contains a count property
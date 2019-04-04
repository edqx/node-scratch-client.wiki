### ...Extends [User](https://github.com/mytopdog/node-scratch-client/wiki/User)

## Properties
* `banned` Whether the User is banned or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `accessToken` The access token to access certain api endpoints ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `thumbnailUrl` The thumbnailUrl for the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `email` The email for the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

## Methods
### getFollowingRecentStudioProjects(), getFollowingStudioActivity()
> Get all recent projects from studios that the user is following. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>

### getFollowingUserLoves()
> Get all projects that users that the user is following have loved. Return Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>

### getFollowingUserProjects()
> Get all projects that users that the user is following have shared. Return Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
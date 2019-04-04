## Properties
* `id` The project ID ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `title` The project title ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `description` The project description ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `instructions` The project instructions ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `visible` Whether the project is visible or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `public` Whether the project is public or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `commentsAllowed` Whether comments are allowed on the project or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `isPublished` Whether the project is shared or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `author` The author of the project ([IncompleteUser](https://github.com/mytopdog/node-scratch-client/wiki/IncompleteUser)) NOTE: The scratch endpoint does not return a full user object, thus the IncompleteUser structure was born.
* `createdTimestamp` When the project was created ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `lastModifiedTimestamp` When the project was last modified ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `sharedTimestamp` When the project was last shared ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `viewCount` How many views the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* `loveCount` How many loves the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* `favoriteCount` How many favorites the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* `commentCount` How many comments the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* `remixCount` How many remixes the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* `parent` The parent project (???)
* `root` The root project (???)
* `isRemix` Whether or not the project is a remix or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))


## Methods
### getRemixes(options)
> Get all remixes of project. Returns Promise<Array<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many remixes to retrieve
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for remixes to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all remixes or not. This makes the limit and offset values redundant. Note that for projects with a large amount of remixes, this can take a very, very long time.

### getStudios(options)
> Get all studios that the project is in. Returns Promise<Array<[Studio](https://github.com/mytopdog/node-scratch-client/wiki/Studio)>>
* options
  * limit ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * How many studios to retrieve
  * offset ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
    * Offset for studios to retrieve
  * fetchAll ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
    * Whether to fetch all studios or not. This makes the limit and offset values redundant. Note that for projects that are in a large amount of studios, this can take a very, very long time.
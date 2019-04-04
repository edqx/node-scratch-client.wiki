## Properties
* `id` The project ID ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `title` The project title ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `description` The project description ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `instructions` The project instructions ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* `visible` Whether the project is visible or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `public` Whether the project is public or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `commentsAllowed` Whether comments are allowed on the project or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `isPublished` Whether the project is shared or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* `Author` The author of the project ([IncompleteUser](https://github.com/mytopdog/node-scratch-client/wiki/IncompleteUser))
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
### Login()
> Log into a scratch account. Returns Promise<[Session](https://github.com/mytopdog/node-scratch-client/wiki/Session)>
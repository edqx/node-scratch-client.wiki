## Properties
### id
> The ID of the project ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### title
> The title of the project ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### description
> The "Notes and Credits" section of the project ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### instructions
> The "Instructions" section of the project ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### visible
> Whether the project is visible or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
### public
> Whether the project is open to the public or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
### commentsAllowed
> Whether comments are able to be posted or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
### isPublished
> Whether the project is shared or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
### author
> Who the author of the project is ([IncompleteUser](https://github.com/mytopdog/node-scratch-client/wiki/IncompleteUser))
### thumbnail
> The thumbnail of the project ([Image](https://github.com/mytopdog/node-scratch-client/wiki/Image))
### thumbnails
> An array of different sizes of the thumbnail to use ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Image](https://github.com/mytopdog/node-scratch-client/wiki/Image)>)
### createdTimestamp
> When the project was created ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### lastModifiedTimestamp
> When the project was last modified ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### sharedTimestamp
> When the project was shared. `null` if never been shared ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### viewCount
> The amount of views the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### loveCount
> The amount of loves the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### favoriteCount
> The amount of favorites the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### commentCount
> The amount of comments the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### remixCount
> The amount of remixes the project has ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### parent
> The parent project if the project is a remix ([Project](https://github.com/mytopdog/node-scratch-client/wiki/Project))
### root
> The root project if the project is a remix ([Project](https://github.com/mytopdog/node-scratch-client/wiki/Project))
### isRemix
> Whether the project is a remix or not ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))

## Methods
### love()
> Add a love to the project on behalf of the authorised user. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
```js
Project.love().then(isLoved => {
  console.log("Project is " + (isLoved ? "loved" : "not loved"));
});

/*
Project is loved
*/
```
### unlove()
> Remove a love for the project on behalf of the authorised user. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
```js
Project.unlove().then(isLoved => {
  console.log("Project is " + (isLoved ? "loved" : "not loved"));
});

/*
Project is not loved
*/
```
### favorite()
> Add a favorite to the project on behalf of the authorised user. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
```js
Project.favorite().then(isFavorited => {
  console.log("Project is " + (isFavorited ? "favorited" : "not favorited"));
});

/*
Project is favorited
*/
```
### unfavorite()
> Remove a favorite for the project on behalf of the authorised user. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
```js
Project.unfavorite().then(isFavorited => {
  console.log("Project is " + (isFavorited ? "favorited" : "not favorited"));
});

/*
Project is not favorited
*/
```
### getScripts()
> Get the inner JSON scripts in the project. If unshared, this method requires authorisation.  NOTE: Only works for projects made in Scratch 3.0. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)<ScratchScripts>>
```js
Project.getScripts().then(scripts => {
  console.log(scripts);
});

/*
...
*/
```
### getRemixes([options])
> Get all remixes for the projcet. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* **options**
  * fetchAll
  > Whether to fetch all remixes or not NOTE: Can take a while if the project has alot of remixes ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of remixes to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of remixes to return. Default 0.  ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
Project.getRemixes({
  fetchAll: true
}).then(projects => {
  console.log(projects);
});

/*
[Project, Project, Project, Project, Project, ...]
*/
```
### getStudios([options])
> Get all studios that the project is in. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Studio](https://github.com/mytopdog/node-scratch-client/wiki/Studio)>>
* **options**
  * fetchAll
  > Whether to fetch all studios or not NOTE: Can take a while if the project is in alot of studios ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of studios to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of studios to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
Project.getStudios({
  fetchAll: true
}).then(studios => {
  console.log(studios);
});

/*
[Studio, Studio, Studio, Studio, Studio, ...]
*/
```
### getComments([options])
> Get all studios that the project is in. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[ProjectComment](https://github.com/mytopdog/node-scratch-client/wiki/ProjectComment)>>
* **options**
  * fetchAll
  > Whether to fetch all comments or not NOTE: Can take a while if the project has alot of comments ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of comments to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of comments to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
Project.getComments({
  fetchAll: true
}).then(comments => {
  console.log(comments);
});

/*
[ProjectComment, ProjectComment, ProjectComment, ProjectComment, ProjectComment, ...]
*/
```
### postComment(content[, parent])
> Post a comment to the project on behalf of the authorised user. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
* **content**
> The entire text to comment ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* **parent**
> The parent id of the comment ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
```js
Project.postComment("Great project!").then(() => {
  console.log("Posted comment!");
});

/*
Posted comment!
*/
```
### turnOffCommenting()
> Turn off commenting for the project. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
```js
Project.turnOffCommenting().then(newProject => {
  console.log("Are comments allowed????????? - " + (newProject.commentsAllowed ? "yes" : "nop"));
});

/*
Are comments allowed????????? - nop
*/
```
### turnOnCommenting()
> Turn on commenting for the project. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
```js
Project.turnOnCommenting().then(newProject => {
  console.log("Are comments allowed????????? - " + (newProject.commentsAllowed ? "yes" : "nop"));
});

/*
Are comments allowed????????? - yes
*/
```
### toggleCommenting()
> Toggle commenting for the project. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
```js
Project.toggleCommenting().then(newProject => {
  console.log("Are comments allowed????????? - " + (newProject.commentsAllowed ? "yes" : "nop"));
});

/*
Are comments allowed????????? - yes/nop???
*/
```
### report(category, reason, image)
> Report the project. NOTE: Authorisation required, i will also not be held responsible for any negative effects this has on your account. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
* category
> Category to report the project for. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
Project.report(8, "Offensive images inside the project.", "...").then(() => {
  console.log("Making scratch a better place!"));
});

/*
Making scratch a better place!
*/
```
### getAllAssets()
> Get all assets for the project. NOTE: Authorisation required, Not reccomended, further testing needed, only works for Scratch 3.0 projects. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[ScratchImageAsset](https://github.com/mytopdog/node-scratch-client/wiki/ScratchImageAsset), [ScratchSoundAsset](https://github.com/mytopdog/node-scratch-client/wiki/ScratchSoundAsset)>>
```js
Project.getAllAssets().then(assets => {
  console.log(assets);
});

/*
[ScratchImageAsset, ScratchImageAsset, ScratchImageAsset, ScratchSoundAsset, ScratchSoundAsset, ..]
*/
```
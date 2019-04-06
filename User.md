## Properties
### id
> The ID of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### username
> The username of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### joinedTimestamp
> When the user joined ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### loginTimestamp
> When the user last logged in ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### profile
> Profile information like status, country etc. ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
* avatar
> The main 90x90 avatar for the user ([Image](https://github.com/mytopdog/node-scratch-client/wiki/Image))
* avatars
> A list of different sizes of avatars for the user ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Image](https://github.com/mytopdog/node-scratch-client/wiki/Image)>)
* id
> The ID of the profile
* status
> The "What i'm working on" section of the profile ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* bio
> The "About me" section of the profile ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* country
> What country the user set when they first joined ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
## Methods
### getProjects([options])
> Get all projects by the user. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* **options**
  * fetchAll
  > Whether to fetch all projects or not NOTE: Can take a while if the user has alot of projects ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of projects to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of projects to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
User.getProjects({
  fetchAll: true
}).then(projects => {
  console.log(projects);
});

/*
[Project, Project, Project, Project, Project, ...]
*/
```
### getProject(project)
> Get project by the user. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
* project 
> The project to get ([Project](https://github.com/mytopdog/node-scratch-client/wiki/Project), [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
```js
User.getProject(10128407).then(project => {
  console.log("Project title is " + project.title);
});

/*
Project title is Paper Minecraft v11.3 (Minecraft 2D)
*/
```
### getCurating([options])
> Get all studios the user is curating. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Studio](https://github.com/mytopdog/node-scratch-client/wiki/Studio)>>
* **options**
  * fetchAll
  > Whether to fetch all studios or not NOTE: Can take a while if the user is curating alot of studios ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of studios to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of studios to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
User.getCurating({
  fetchAll: true
}).then(studios => {
  console.log(studios);
});

/*
[Studio, Studio, Studio, Studio, Studio, ...]
*/
```
### getFavorited([options])
> Get all projects the user has favorited. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>>
* **options**
  * fetchAll
  > Whether to fetch all projects or not NOTE: Can take a while if the user has favorited alot of projects ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of projects to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of projects to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
User.getFavorited({
  fetchAll: true
}).then(projects => {
  console.log(projects);
});

/*
[Project, Project, Project, Project, Project, ...]
*/
```
### getFollowers([options])
> Get all users that are following the user. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[User](https://github.com/mytopdog/node-scratch-client/wiki/User)>>
* **options**
  * fetchAll
  > Whether to fetch all users or not NOTE: Can take a while if the user has alot of followers _cough_ griffpatch _cough_ ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of users to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of users to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
User.getFollowers({
  fetchAll: true
}).then(followers => {
  console.log(followers);
});

/*
[User, User, User, User, User, ...]
*/
```
### getFollowing([options])
> Get all users that the user is following. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[User](https://github.com/mytopdog/node-scratch-client/wiki/User)>>
* **options**
  * fetchAll
  > Whether to fetch all users or not NOTE: Can take a while if the user is following alot of people([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
  * limit
  > Amount of users to return. Default 20. NOTE: Max is 40, use offset to get more ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
  * offset
  > Offset of users to return. Default 0. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
```js
User.getFollowing({
  fetchAll: true
}).then(followers => {
  console.log(followers);
});

/*
[User, User, User, User, User, ...]
*/
```
### getMessageCount()
> Get project by the user. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>
```js
User.getMessageCount().then(count => {
  console.log("User " + User.username + " has " + count + " messages");
});

/*
User griffpatch has 53781 messages
*/
```
### postComment(content[, parent])
> Post a comment on the users profile NOTE: Authorisation required, uses old site-api endpoint, not recommended and is subject to change soon. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
* content
> The content of the comment ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* parent
> Parent id of comment to reply to ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
```js
User.postComment("Hi griffpatch!").then(() => {
  console.log("griffpatch is happy");
});

/*
griffpatch is happy
*/
```
### report(field)
> Report the account NOTE: Authorisation required, uses old site-api endpoint, not recommended and is subject to change soon, I'm not responsible for any negative impact this has on your account. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
* field
> The field that is considered offensive ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
> Accepts "description", "working_on", "username", "aboutme", "workingon", "avatar", "name"
```js
User.report("username").then(() => {
  console.log("User " + User.username + " has been reported");
});

/*
User griffpatch has been reported
*/
```
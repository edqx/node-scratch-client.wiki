## Properties
### id
> The ID of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### username
> The username of the user ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### joinedTimestamp
> When the user joined ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

### joinedTimestamp
> When the user joined ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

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
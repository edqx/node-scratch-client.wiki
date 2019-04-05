## Usage
```js
new Client(auth, debug)
```
* Auth Object containing authentication information. ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
  * username Username of the user to login to. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
  * password Password of the user to login to. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* Debug Function to log debugging information to. ([Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))

## Properties
### auth
> An object containing authentication information ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
* **username** The username that was used to login. ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
* **password** The password that was used to login ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

### debug
> Function to log debug information. ([Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))

### session
> The login session of the user in the client. ([Session](https://github.com/mytopdog/node-scratch-client/wiki/Session/))

## Methods
### login
> Create session and access token to make authorized requests. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
```js
Client.login().then(() => {

});
```

### getProject(project)
> Get project from a project id. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Project](https://github.com/mytopdog/node-scratch-client/wiki/Project)>
* **project** Project ID ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) or Project object ([Project](https://github.com/mytopdog/node-scratch-client/wiki/Project))
```js
Client.getProject(10128407).then(project => {
  console.log("The project " + project.title + " was made by " + project.author.username);
});

/*
The project Paper Minecraft v11.3 (Minecraft 2D) was made by griffpatch
*/
```

### getProjectCount()
> Get the amount of projects on scratch. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>
```js
Client.getProjectCount().then(count => {
  console.log("There are currently " + count + " projects on scratch");
});

/*
There are currently 40128703 projects on scratch
*/
```

### getUser(user)
> Get user information from a username. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](https://github.com/mytopdog/node-scratch-client/wiki/User)>
* **user** User username ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) or User object ([Project](https://github.com/mytopdog/node-scratch-client/wiki/User))
```js
Client.getUser("WO997").then(user => {
  console.log("The user " + user.username + " is working on \n" + user.profile.status);
});

/*
The user WO997 is working on
Babylon.js, Android Studio
and Hill Climb Racing 3 - last scratch project

with @r2dav2 &@snow-cannon

If you're interested in starting working with 3D
https://scratch.mit.edu/projects/41231380/
*/
```

### getNews()
> Get current scratch news. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[News](https://github.com/mytopdog/node-scratch-client/wiki/News)>>
```js
Client.getNews().then(news => {
  console.log("The latest scratch news: " + news[0].title + "\n" + news[0].description);
});

/*
The latest scratch news: New Scratch Design Studio!
Create a project about a day in the life of something! This can be an animal, an object, a sup
erhero- anything you can imagine…
*/
```

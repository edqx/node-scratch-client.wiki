Welcome to the node-scratch-client wiki.

This package is a nodejs promise-based client to connect with the Scratch web and cloud servers. This package is based off https://github.com/trumank/scratch-api which the developer has discontinued.

```js
// Import the module with:
const scratch = require("node-scratch-client");

const Client = new scratch.Client({
  username: "griffpatch",
  password: "SecurePassword1"
});

Client.login().then(() => {
  Client.getProject(10128407).then(project => {
    project.postComment("Turning off comments..");

    project.turnOffCommenting();
  });
});
```
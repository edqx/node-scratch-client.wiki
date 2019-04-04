### Syntax
```
new scratch.Client(options, debug);
```

### Example
```
let scratch = require("node-scratch-client");

let Client = new scratch.Client({
  // options

  username: "",
  password: ""
});

Client.login().then(session => {
  
});
```
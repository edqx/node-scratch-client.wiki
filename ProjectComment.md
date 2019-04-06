## Properties
### id
> The id of the comment ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### parentid
> The parentid of the comment if the comment is a reply ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### commenteeid
> ??? (???)
### content
> The content of the comment ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### replyCount
> The total amount of replies the comment has. ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
### project
> The project that the comment belongs to. ([Project](https://github.com/mytopdog/node-scratch-client/wiki/Project))
### createdTimestamp
> When the comment was created ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### lastModifiedTimestamp
> When the comment was last edited ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
### visible
> Whether the comment is visible or not. ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
### author
> The author of the comment  ([CommentAuthor](https://github.com/mytopdog/node-scratch-client/wiki/CommentAuthor))

## Methods
### delete()
> Delete the message. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
```js
ProjectComment.delete().then(() => {
  console.log("Making scratch a better place! Or not?");
});
```
### report()
> Report the message. NOTE: Authorisation required, I am not responsible for any negative impacts this has on your account. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
```js
ProjectComment.report().then(() => {
  console.log("Making scratch a better place!");
});
```
### reply(content)
> Reply to the message. NOTE: Authorisation required. Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<>
* **Content**
> The content of the reply ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
```js
ProjectComment.reply("Thank you!").then(() => {
  console.log("Thanked " + Comment.author.username + "!");
});
```
## encrypt?type&message
**Encrypt Messages [decrypt()](https://github.com/nonumbershere/Unread.JS/wiki/Documentation#decrypttype--string-code--string-function)**
```js
fetch('https://yncode.glitch.me/encrypt?type=binary&message=hi').then((json)=>{
return json.text();
}).then((txt)=>{
console.log(txt)
}); // Prints "01101000 01101001"
```
```shell
https://yncode.glitch.me/encrypt?type=binary&message=hi
```
## decrypt?type&message
**Decrypt Messages - [decrypt()](https://github.com/nonumbershere/Unread.JS/wiki/Documentation#encrypttype--string-code--string-function)**
```js
fetch('https://yncode.glitch.me/decrypt?type=binary&message=0110100001101001').then((json)=>{
return json.text();
}).then((txt)=>{
console.log(txt)
}); // Prints "hi"
```
```shell
https://yncode.glitch.me/decrypt?type=binary&message=0110100001101001
```
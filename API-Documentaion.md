## encrypt?type&message
**Encrypt Messages**
```
fetch('https://yncode.glitch.me/encrypt?type=binary&message=hi').then((json)=>{
return json.text();
}).then((txt)=>{
console.log(txt)
}); // Prints "01101000 01101001"
```
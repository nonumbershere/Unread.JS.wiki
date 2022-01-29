# mylib _Object_
> convertToHex - Function

> convertHexToText - Function

> convertToBinary - Function

> convertBinaryToText - Function
```js
mylib.convertToHex('Hello World!'); // returns '48656c6c6f20576f726c6421'
mylib.convertHexToText('48656c6c6f20576f726c6421'); // returns 'Hello World!'
mylib.convertToBinary('Hello World!'); // returns '01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100'
mylib.convertBinaryToText('01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100'); // returns 'Hello World!'
```
# btoa_ _Function_
_Depending on the current interface (Node or Web) it will change._
```js
btoa_('Hello World'); // returns 'SGVsbG8gV29ybGQ='
```
# atob_ _Function_
_Depending on the current interface (Node or Web) it will change._
```js
atob('SGVsbG8gV29ybGQ='); // returns 'Hello World'
```
# encrypt_hex _Function_
_Exactly the same as mylib.convertToHex but the name has been simplified._
```js
encrypt_hex('Hello World!'); // returns '48656c6c6f20576f726c6421'
```
# encrypt_binary _Function_
_Exactly the same as mylib.convertToBinary but the name has been simplified._
```js
encrypt_binary('Hello World!'); // returns '01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'
```
# decrypt_binary _Function_
_Exactly the same as mylib. convertBinaryToText but the name has been simplified._
```js
decrypt_binary('01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'); // return 'Hello World!'
```
# encrypt_unread _Function_
_Custom made encryption language. By Lapide_
encrypt_unread('Hello World!'); // returns 'Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy'
# decrypt_unread _Function_
_A simple decryptor for unread_
```js
decrypt_unread('Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy'); // returns 'Hello World!'
```
# encrypt_bb3 _Function_
_Custom made encryption language. By Lapide_
```js
encrypt_bb3('Hello World!'); // returns '21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 32664'
```
# decrypt_bb3 _Function_
_Custom made decryptor for BB3. By Lapide_
```js
decrypt_bb3('21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 32664'); // returns 'Hello World!'
```
# execute_bb3 _Function_
_Executor for BB3_
```js
execute_bb3('54113 73525 37614 42283 73525 21137 59766 45482 21137 73525 36661 2876 21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 6578'); // Will print "Hello World" as a "console.log"
```

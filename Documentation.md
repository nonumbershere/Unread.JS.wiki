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
# encrpt_polo _Function_
_Encrypt messages/code in Polo_
```js
encrypt_polo('Hello world!'); // returns '30796196496725336725336759738430630053016759738473970925336777628981673'
```
# decrypt_polo _Function_
_Decrypt Polo messages_
```js
decrypt_polo('30796196496725336725336759738430630053016759738473970925336777628981673'); // returns 'Hello world!'
```
# execute_polo
_Execute Polo code_
```js
execute_polo(''19030659738414363884621559738425336796496798649525336759738444877394035889050830796196496725336725336759738430630053016759738473970925336777628981673890508568347'); // prints 'Hello world!'
```
# encrypt_binary(w, spaces) _Function_
_Exactly the same as mylib.convertToBinary but the name has been simplified._
```js
encrypt_binary('Hello World!', true); // returns '01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'
encrypt_binary('Hello World!', false); // returns '0100100001100101011011000110110001101111010000001010111011011110111001001101100011001000100001'
```
# decrypt_binary(w, auto) _Function_
_Exactly the same as mylib. convertBinaryToText but the name has been simplified._
```js
decrypt_binary('01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'); // return 'Hello World!'
decrypt_binary('0100100001100101011011000110110001101111010000001010111011011110111001001101100011001000100001', true); // return 'Hello World!'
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
# encrypt(type = String, code = String) _Function_
_Encrypt code by type_
```js
encrypt('binary', 'Hello World!'); // returns '01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'
encrypt('hex', 'Hello World!'); // returns '48656c6c6f20576f726c6421'
encrypt('abn', 'Hello World!'); // returns '3 15 14 19 15 12 5 82 12 15 7 71 80 34 5 12 12 15 0 49 15 18 12 4 63 80 72'
encrypt('bb3', 'Hello World!'); // returns '21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 32664'
encrypt('unread', 'Hello World!'); // returns 'Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy'
```
# decrypt(type = String, code = String) _Function_
_Decrypt code by type_
```js
decrypt('binary',  '01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001'); // returns 'Hello World!'
decrypt('abn',  '3 15 14 19 15 12 5 82 12 15 7 71 80 34 5 12 12 15 0 49 15 18 12 4 63 80 72'); // returns 'Hello World!'
decrypt('hex', '48656c6c6f20576f726c6421'); // returns 'Hello World!'
decrypt('bb3', '21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 32664'); // returns 'Hello World!'
decrypt('unread', 'Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy'); // returns 'Hello World!'
```
# execute(type = String, code = String) _Function_
_Execute code by type_
```js
execute('unread', 'MzQ= NDY= NDU= NTA= NDY= NDM= MzY= LTE5 NDM= NDY= Mzg= LTI1 LTMx Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy LTMx LTI0'); // prints 'Hello World!'

execute('abn', '3 15 14 19 15 12 5 82 12 15 7 71 80 34 5 12 12 15 0 49 15 18 12 4 63 80 72'); // prints 'Hello World!'

execute('binary', '01100011 01101111 01101110 01110011 01101111 01101100 01100101 0101110 01101100 01101111 01100111 0101000 0100010 01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001 0100010 0101001'); // prints 'Hello World!'

execute('hex', '636f6e736f6c652e6c6f67282248656c6c6f20576f726c64212229'); // prints 'Hello World!'

execute('bb3', '54113 73525 37614 42283 73525 21137 59766 45482 21137 73525 36661 2876 68521 21845 59766 21137 21137 73525 -141 19619 73525 60735 21137 32175 32664 68521 6578'); // prints 'Hello World!'
```
# execute_unread _Function_
_Executor of unread_
```js
execute_unread('MzQ= NDY= NDU= NTA= NDY= NDM= MzY= LTE5 NDM= NDY= Mzg= LTI1 LTMx Nw== MzY= NDM= NDM= NDY= LTMz MjI= NDY= NDk= NDM= MzU= LTMy LTMx LTI0'); // prints 'Hello World!'
```
# execute_hex _Function_
_Executor for hex_
```js
execute_hex('636f6e736f6c652e6c6f67282248656c6c6f20576f726c64212229'); // prints 'Hello World!'
```
# execute_binary _Function_
_Executor for binary_
```js
execute_binary('01100011 01101111 01101110 01110011 01101111 01101100 01100101 0101110 01101100 01101111 01100111 0101000 0100010 01001000 01100101 01101100 01101100 01101111 0100000 01010111 01101111 01110010 01101100 01100100 0100001 0100010 0101001'); // prints 'Hello World!'
```
# types_en _Object_
> bb3
> unread
> binary
> hex
_Encryption Types_
```js
types_en.bb3 // Same as encrypt_bb3
types_en.unread // Same as encrypt_unread
types_en.binary // Same as encrypt_binary
types_en.hex // Same as encrypt_hex
```
# types_de _Object_
> bb3
> unread
> binary
> hex
_Decryption Types_
```js
types_de.bb3 // Same as decrypt_bb3
types_de.unread // Same as decrypt_unread
types_de.binary // Same as decrypt_binary
types_de.hex // Same as decrypt_hex
```
# types_ex _Object_
> bb3
> unread
> binary
> hex
_Execute Types_
```js
types_ex.bb3 // Same as execute_bb3
types_ex.unread // Same as execute_unread
types_ex.binary // Same as execute_binary
types_ex.hex // Same as execute_hex
```
# execute_abn _Function_
_Executes ABN, A (1) B (2) C(3)
```js
 execute_abn(
    "3 15 14 19 15 12 5 82 12 15 7 71 80 34 5 12 12 15 0 49 15 18 12 4 63 80 72"
  ); // prints "Hello World!"
```
# encrypt_abn _Function_
_Encrypts ABN_
```js
encrypt_abn("Hello World!"); // returns '34 5 12 12 15 0 49 15 18 12 4 63'
```
# decrypt_abn _Function_
_Decrypts ABN_
```js
decrypt_abn("34 5 12 12 15 0 49 15 18 12 4 63"); // returns 'Hello World!'
```
# _module.exports_
_Node.JS Module_
```js
{
    encrypt_binary: encrypt_binary,
    encrypt_hex: encrypt_hex,
    encrypt_unread: encrypt_unread,
    encrypt_bb3: encrypt_bb3,
    encrypt_abn: encrypt_abn,
    encrypt: encrypt_polo,
    encrypt: encrypt,

    atob: atob_,
    btoa: btoa_,

    current: current,

    execute_binary: execute_binary,
    execute_hex: execute_hex,
    execute_unread: execute_unread,
    execute_bb3: execute_bb3,
    execute_abn: execute_abn,
    execute_polo: execute_polo,
    execute: execute,

    decrypt_binary: decrypt_binary,
    decrypt_hex: decrypt_hex,
    decrypt_abn: decrypt_abn,
    decrypt_unread: decrypt_unread,
    decrypt_bb3: decrypt_bb3,
    decrypt_polo: decrypt_polo,
    decrypt: decrypt,

    gen: {
      generate_polo: generate
    },
    letters: {
      default: Letters,
      array: LetterArrays,
    },
    types: {
      decrypt: types_de,
      execute: types_ex,
      encrypt: types_en,
    },
    mylib: mylib,
}
```
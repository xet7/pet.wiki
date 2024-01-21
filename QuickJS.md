## Download

Cosmopolitan binary at https://bellard.org/quickjs/

## Embed Javascript to binary

Q: Wanted to ask if it was possible to embed a javascript file inside the `quickjs.com` binary so it could be shipped as a self-contained application.

A: Yes. Let me get you the commands.
```
git clone https://github.com/jart/cosmopolitan

cd cosmopolitan

make -j8 o//third_party/quickjs/qjs.com

printf 'console.log("hello world")\n' >hello.js

printf '/zip/hello.js\n' >.args

zip o//third_party/quickjs/qjs.com hello.js .args

o//third_party/quickjs/qjs.com
```
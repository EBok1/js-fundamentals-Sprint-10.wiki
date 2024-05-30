This piece of code defines a function called sum
```
function sum(x, y) {
    return x + y;
}
```

In JavaScript, you have to return from inside functions. If you forget to write return, your function will return undefined
```
function sum(x, y) {
    return x + y;
    console.log("Hello World"); // this will NEVER run
}
```
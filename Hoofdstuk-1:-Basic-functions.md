Deze code legt uit wat sum doet binnen een functie.  
```
function sum(x, y) {
    return x + y;
}
```

In javascript moet je een return functie gebruiken, als je dit niet gebruikt zal de functie terugkomen als undefined. 
```
function sum(x, y) {
    return x + y;
    console.log("Hello World"); // this will NEVER run
}
```
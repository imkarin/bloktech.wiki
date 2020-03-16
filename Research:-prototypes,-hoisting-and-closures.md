## Prototypes in JavaScript


Sources:
* [The Coding Train: 9.19 Prototyping and JavaScript](https://www.youtube.com/watch?v=hS_WqkyUah8)
* [The Coding Train: 9.20 Look away! Inheritance with Prototype in JavaScript](https://www.youtube.com/watch?v=CpmE5twq1h0)

## Hoisting
JavaScript's default behaviour is that it moves declarations to the top of the .js document. This principle is called hoisting. As soon as you declare a variable, JavaScript moves it up. This means that you can assign values to variables even before you declare them, as long as you declare them somewhere in the file:

```
x = "hello"; 
paragraph = document.getElementById("demo");
paragraph.textContent = x;
let x;
```

Source: [W3Schools: JavaScript Hoisting](https://www.w3schools.com/js/js_hoisting.asp)

## Closures
A closure gives you access to an outer function's scope (lexical environment), when you're inside an inner function. They're useful because they let you associate data (the lexical environment) with inner functions that operate on that data.

Every closure has three scopes:
* Local scope (its own scope)
* Outer function's scope
* Global scope

Example from Mozilla web docs:
```
// global scope
let e = 10;
function sum(a){
  return function(b){
    return function(c){
      // outer functions scope
      return function(d){
        // local scope
        return a + b + c + d + e;
      }
    }
  }
}
```

Source: [Mozilla web docs: closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures) (16/3/2020)
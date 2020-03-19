## Prototypes in JavaScript
Everything in JavaScript, arrays, functions etc. is an object. All objects have a prototype, `Object.prototype`. This prototype contains all kind of functions (methods) that you can run on your object, for example `hasOwnProperty`. Prototypes are like the blueprints for objects.

If you call a method or property on an object but it's not on the object itself, it will look for this method or property through the prototypical chain (__proto__ in console).

An example of where this could be useful, is if you want to create multiple objects with similar properties, but want to add a specific property or method to only 1 of them.

Never modify the prototypes of standard JavaScript objects, only your own prototypes.

**How will I use this?**

I could use prototypes by working with classes in the 'liked people' list. For example, I could make a class 'newMatchDot' and add a little red dot to every new match in the user's liked list, that he hasn't opened yet.

## Hoisting
JavaScript's default behaviour is that it moves declarations to the top of the .js document. This principle is called hoisting. As soon as you declare a variable, JavaScript moves it up. This means that you can assign values to variables even before you declare them, as long as you declare them somewhere in the file:

```
x = "hello"; 
paragraph = document.getElementById("demo");
paragraph.textContent = x;
let x;
```

**Execution context**

Global Execution context: by default, without writing any js, we have the GEC available; aka. window (global object).
We can refer to this global object by calling:
`window` (equals to global object)
`this` (equals window)
`global` (equals global object in nodeJS)

When the js interpreter reads our code we enter in the creation phase, the creation phase defines the window (global object) and it defines the 'this' object (window). All variables are 'undefined'. Memory spaces are being made for all variables and functions in the js file.

Function Execution context: what happens inside the function. Is created whenever a function is called (invoked). This way you can switch between the global and the function execution context. Instead of a global object, an arguments object gets created (array-like).

The scope is the current context of execution.

**How will I use this?**

Hoisting will be useful for my app, since I have several variables that I will be using in multiple functions. Therefore, I will declare them in the global scope, without assigning them. This way I can update their values in multiple functions. For example: an array 'chats' filled with a chat for every person in the user's liked list. I might want to access these chats in a 'delete' function, where the user chooses to remove a person/chat. However, I might also want to have a function 'chatOptions', that opens a menu when the user clicks on a chat.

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

**How will I use this?**

I could apply closures when making the 'chat options' menu (delete, mark as read, etc.). I can imagine adding an eventlistener to the profile pictures in the chat list, that run the chatOptions() function on click. This function will determine the profile picture clicked through the 'this' keyword, and this way I can determine which person the user clicked on. I'll declare the variable "clickedPerson" and assign this person's name to it. This function will also contain eventlisteners for every chat option: if the user presses delete, the chat will be deleted. I can use the person's name from the outer scope to create a pop-up asking "Are you sure you want to delete <name>?"

## Sources
Closures. (2020, March 6). Retrieved from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

JavaScript Hoisting. (n.d.). Retrieved March 19, 2020, from https://www.w3schools.com/js/js_hoisting.asp

The Coding Train. (2017, February 22). 9.19: Prototypes in Javascript - p5.js Tutorial [Video file]. Retrieved from https://www.youtube.com/watch?v=hS_WqkyUah8

The Coding Train. (2019, February 28). 9.20: Look away! Inheritance with Prototype in JavaScript - p5.js Tutorial [Video file]. Retrieved from https://www.youtube.com/watch?v=CpmE5twq1h0
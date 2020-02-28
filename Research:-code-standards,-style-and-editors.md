## Code standards
Conventions to maintain code quality.
* Keep the code clean, self-explanatory, logical and consistent.
* The code needs to work.
* Make sure your code well organised and appropriately documented.
* Pure functions: function that does only 1 thing. This makes it easier to find errors and fix them.

Good coding style allows developers to understand each other's code easily, find and fix errors faster and save time.

## Coding style 
**Variable names**

In Javascript, variable names start with a lowercase letter. Variables that consist of multiple words are written in camelcase, and the words are connected (no spaces). 

```
let age = 21
let firstName = 'Max'
```


**Spaces around operators**

Always put spaces after operators (+ - * / =) and after commas.

```
var a = b + c;
let names = ['Max', 'Nick', 'Joe']
```


**Identation**

For identation of code blocks and nesting, there are two common practices:
* Use two spaces
* Use tab (however, tab might be interpreted differently depending on your code editor)

```
function square(value) {
  return value * value;
}
```


**Statement rules**

It is not uncommon (but heavily discussed) to end simple statements with a semicolon.

`const firstName = 'Max';`

For complexer statements:
* Put the opening bracket at the end of the first line.
* Use one space before the opening bracket.
* Put the closing bracket on a new line, without leading spaces.
* Don't end a complex statement with a semicolon.

```
if (kilos < 20) {
  category = 'lightweight';
}
```


**Objects**

* Use a space before the opening bracket.
* Use a comma after each property-value pair, except the last one.
* It's stylistic to start each property-value pair on a new line.
* Put the closing bracket on a new line, with no leading spaces, followed by a semicolon.

```
const person = {
  name: 'Max',
  age: 21
};
```

Short objects can also be written on one line.


**Line length**

For readability, avoid lines with more than 80 characters.

Sources: 
* https://www.w3schools.com/js/js_conventions.asp
* https://github.com/airbnb/javascript/blob/master/README.md#arrow-functions


## Code editors
**Sublime**
* Price:
* Pros:
* Cons:
* Tools that integrate with this editor: 


Sources:
* https://stackshare.io/stackups/atom-vs-sublime-text-vs-visual-studio-code
* https://www.codementor.io/@mattgoldspink/best-text-editor-atom-sublime-vim-visual-studio-code-du10872i7
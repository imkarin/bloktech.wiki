## Looping
Loops are a way to do something repeatedly. By iterating through a loop, you can run a piece of code as many times as you want. There are different types of iteration, as described below.

### **for statement**
```
for ([initialExpression]; [condition]; [incrementExpression])
  statement
```

A for loop repeats until a specified condition becomes false. 


### **do... while statement**
```
do
  statement
while (condition);
```

A do... while loop repeats until a specified condition becomes false. The statement is being executed and afterwards, the condition is being checked. If it's true, the statement is executed again.

### **while statement**
```
while (condition)
  statement
```

A while statement executes its statements as long as a specified condition is true. It checks the condition and if it's true, it executes the statement - then it checks again.


### **label statement**
```
label :
   statement
```

You can write a label to identify a loop, and call it later to execute it. You can later use `break` or `continue` to tell the program to stop or continue the labeled loop.


### **break statement**
```
break;
break [label];
```

A break statement can be used to terminate a loop. In the example, the first one will terminate the loop that it's inside of. The second one will terminate the label specified after it.


### **continue statement**
```
continue;
continue [label];
```

The continue statement is used to restart a loop. It can be placed inside a loop, or a label can be specified after it.


### **for... in/of statements**
```
for (variable in object)
  statement
```

A for... in/of statement creates a loop iterating over iterable objects. This includes arrays, strings and array-like objects like Nodelist. for... if returns a list of keys on the object being iterated, while for... of returns the values of the numeric properties of the object being iterated.


Source: [Loops and iteration (Mozilla)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)

## Higher Order functions
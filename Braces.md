
***

**Use attached braces: The opening brace goes on the same line as the start of the statement. If the closing brace is followed by another keyword, it goes into the same line as well:**

`// Wrong`  
`if (codec)`  
`{`  
`}`  
`else`  
`{`  
`}`  
           
`// Correct`  
`if (codec) {`  
`} else {`  
`}`  

Exception: Function implementations and class declarations always have the left brace on the start of a line:

`static void foo(int g)`  
`{`  
    `qDebug("foo: %i", g);`  
`}`  
           
`class Moo`  
`{`  
`};`  

***

**Use curly braces only when the body of a conditional statement contains more than one line:**

`// Wrong`  
`if (address.isEmpty()) {`  
    `return false;`  
`}`  
           
`for (int i = 0; i < 10; ++i) {`  
    `qDebug("%i", i);`  
`}`  
           
`// Correct`  
`if (address.isEmpty())`  
   `return false;`  
           
`for (int i = 0; i < 10; ++i)`  
   `qDebug("%i", i);`  

Exception 1: Use braces also if the parent statement covers several lines / wraps:

`// Correct`  
`if (address.isEmpty() || !isValid()`  
`|| !codec) {`  
`  return false;`  
`}`  

Exception 2: Brace symmetry: Use braces also in if-then-else blocks where either the if-code or the else-code covers several lines:

`// Wrong`  
`if (address.isEmpty())`  
   `return false;`  
`else {`  
   `qDebug("%s", qPrintable(address));`  
   `++it;`  
`}`  
           
`// Correct`  
`if (address.isEmpty()) {`  
    `return false;`  
`} else {`  
   `qDebug("%s", qPrintable(address));`  
   `++it;`  
`}`  
           
`// Wrong`  
`if (a)`  
    `if (b)`  
       `...`  
`else`  
    `...`  
           
`// Correct`  
`if (a) {`  
    `if (b)`  
        `...`  
`else`  
    `...`  
`}`  

***

**Use curly braces when the body of a conditional statement is empty:**

`// Wrong`  
`while (a);`  
           
`// Correct`  
`while (a) {}`  
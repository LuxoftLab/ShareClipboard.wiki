* Use blank lines to group statements together where suited.
* Always use only one blank line.

***

* Always use a single space after a keyword and before a curly brace:
 
`// Wrong`  
`if(foo){`  
`}`
           
`// Correct`  
`if (foo) {`  
`}`  

***

* For pointers or references, always use a single space between the type and ‘*’ or ‘&’, but no space between the ‘*’ or ‘&’ and the variable name:

`char *x;`  
`const QString &myString;`  
`const char * const y = "hello";`  

***

* Surround binary operators with spaces.
* No space after a cast.

***

* Avoid C-style casts when possible:

`// Wrong`  
`char* blockOfMemory = (char* ) malloc(data.size());`  
           
`// Correct`  
`char *blockOfMemory = reinterpret_cast<char *>(malloc(data.size()));`  

* Do not put multiple statements on one line.

***

* By extension, use a new line for the body of a control flow statement:

`// Wrong`  
`if (foo) bar();`  
           
`// Correct`  
`if (foo)`  
`bar();`  

***
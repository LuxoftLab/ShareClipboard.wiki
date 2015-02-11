                                                 Declaring variables:


* Declare each variable on a separate line.
* Avoid short or meaningless names (e.g. “a”, “rbarr”, “nughdeget”).
* Single character variable names are only okay for counters and temporaries, where the purpose of the
  variable is obvious.
* Wait when declaring a variable until it is needed.


***
Simple:  
`// Wrong`  
`int a, b;`  
`char *c, *d;`  
           
`// Correct`  
`int height;`  
`int width;`  
`char *nameOfThis;`  
`char *nameOfThat;`  

***

* Variables and functions start with a lower-case letter. Each consecutive word in a variable’s name starts with an upper-case letter.
* Avoid abbreviations.

***
Simple:  
`// Wrong`  
`short Cntr;`  
`char ITEM_DELIM = '\t';`  
           
`// Correct`  
`short counter;`  
`char itemDelimiter = '\t';`  

***
* Classes always start with an upper-case letter. Public classes start with a ‘Q’ (QRgb) followed by an upper case letter. Public functions most often start with a ‘q’ (qRgb).
* Acronyms are camel-cased (e.g. QXmlStreamReader, not QXMLStreamReader)
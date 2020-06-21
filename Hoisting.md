# Hoisting  

In the following example JavaScript does know there is a var d being declared, this declaration gets hoisted to the top but the assigning of the value to the variable comes later and does not get hoisted.
So the following code will give back an value of undefined, because the declaration goes to the top and the assignment stays at the bottom.

`console.log(d);` _// undefined_  
`var d = 3;`

You could do it like this for example:

`d = 3;`  

`console.log(d);` _//3_  

`var d;`  

But how does this work with functions?

Named functions always get hoisted to the browser:

`console.log(hoistMe);`_// 10_  

`function hoistMe() {`  
`var a = 10;`  
`return a;`  
`}`  

Like the example above the full function gets hoisted to the top because it is as well the declaration as the assigning.

When you link an unnamed function to a variable the function does not get hoisted to the top, only the deceleration of the var gets hoisted. In most situations you would use the following example because the function does not get hoisted and by that takes up less space.

**So this will work 👍 **

`var a = function() {`  
`var a = 20;`  
`return a;`  
`}`  
`console.log(a());`  


**And this will not work 👎  **  

`console.log(a());` 

`var a = function() {`  
`var a = 20;`  
`return a;`  
`}` 




**Sources**
* Steve Griffith. (2016, 7 februari). JavaScript Hoisting [Video]. YouTube. https://www.youtube.com/watch?v=ngX9CYMaFDk

* mmtuts. (2018, 4 juni). Hoisting in JavaScript Explained [Video]. YouTube. https://www.youtube.com/watch?v=ppMlvGMT2qE&t=182s
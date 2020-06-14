# Closures

We did already use closures without even noticing. When you create a function inside a function, you have created a closure. The inner function is the closure. 

Closure always takes the last updated value of the variable.

Simple example of closure

`fucntion simon(){`  
`hallo();` 👍   
`function hallo(){`  
`}`  
`}`  
`hallo();` 👎   
hallo() is not available to call outside of `simon()` because `hallo()` becomes a local variable/function.

#### Sources
https://css-tricks.com/javascript-scope-closures/
https://www.youtube.com/watch?v=3a0I8ICR1Vg
https://www.youtube.com/watch?v=-jysK0nlz7A
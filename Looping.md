### For statement
`function howMany(selectObject) {` \
  `let numberSelected = 0;` \
  `for (let i = 0; i < selectObject.options.length; i++) {` \
    `if (selectObject.options[i].selected) {` \
      `numberSelected++;` \
    `}` \
  `}` \
  `return numberSelected;` \
`}` 
### Do while statement
`let i = 0;` \
`do {` \
  `i += 1;` \
  `console.log(i);` \
`} while (i < 5);`

### While statement
`let n = 0;` \
`let x = 0;` \
`while (n < 3) {` \
  `n++;` \
  `x += n;` \
`}` 

#### Sources
* MDN contributors. (2020, 30 januari). Loops and iteration. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration
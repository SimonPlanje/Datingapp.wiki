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

#### Sources
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration \
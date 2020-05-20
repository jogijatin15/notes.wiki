// Named exports
`export const b = () => {`
  `console.log("hello world.....");`
`}`

`import { b } from './example' // function b is a named export`
                              `// all named non default export, to be imported with curly {} braces`
`b();`
/* =========================================================================================================== */

// Default exports
const b = () => {
  console.log("hello world again.....");
}
export default b;

import b from './example' // any file can have only one default export, but can have other named exports at the same time
                          // default exports can be imported by any name like here 'b'
b();

OR
import { default as sky } from './example' or import sky from './example'
sky();

OR
import { default as b } from './example' or import b from './example'
b();

OR
import champ from './example'
champ();

/* =========================================================================================================== */


// Not allowed. This is trying to export a default and declare a variable at the same time, which is invalid syntax
export default const a = () => {
  console.log("here comes the first one");
}

// allowed
export default function a() {
  console.log("here comes the first one");
}

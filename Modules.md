# Modules

Use of native JavaScript modules is dependent on the [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import) and [export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export) statements.

Module files can have `.js` or `.mjs` ending. [Some](https://v8.dev/features/modules#mjs) recommend to use `.mjs` endings.

To get modules to work correctly in a browser, you need to make sure that your server is serving them with a Content-Type header that contains a JavaScript MIME type such as `text/javascript`.

Features are imported as live bindings, meaning that they can change in value even if you cannot modify the binding.

You can only use import and export statements inside modules, not regular scripts. When using in HTML, type must therefore be set to `module`:

```html
<script type="module" src="main.js"></script>
```

Modules use [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode) automatically.

Modules are [deferred](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#attr-defer) automatically.

You will only be able to access imported features in the script they are imported into, and you won't be able to access them from the JavaScript console

## Named export and import

```javascript
export const name = 'square';

export function draw(ctx, length, x, y, color) {
  ctx.fillStyle = color;
  ctx.fillRect(x, y, length, length);

  return { length, x, y, color };
}
```

or

```javascript
const name = 'square';

function draw(ctx, length, x, y, color) {
  ctx.fillStyle = color;
  ctx.fillRect(x, y, length, length);

  return { length, x, y, color };
}

export { name, draw };
```

then to import:

```javascript
import { name, draw } from './modules/square.mjs';
```

## Default export and import

```javascript
export default randomSquare;
```

or

```javascript
export default function (ctx) {
  // ...
}
```

then to import:

```javascript
import randomSquare from './modules/square.js';  // randomSquare could have any name
```

which is short for

```javascript
import {default as randomSquare} from './modules/square.js';
```

## Nameing conflicts

```javascript
export {
  function1 as newFunctionName,
  function2 as anotherNewFunctionName
};

---

import { newFunctionName, anotherNewFunctionName } from './modules/module.js';
```

```javascript
export { function1, function2 };

---

import {
  function1 as newFunctionName,
  function2 as anotherNewFunctionName,
} from './modules/module.js';
```

## Module objects

```javascript
import * as Module from './modules/module.js';

Module.function1();
Module.function2();
```

## Links

- [mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
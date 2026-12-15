# Getting Started

## Install

```sh
npm install utilidades
```

The package ships:

- an ES module build: `dist/utilidades.js`
- a UMD / CommonJS build: `dist/utilidades.umd.cjs`
- TypeScript declarations: `types/main.d.ts`

Its `package.json` `exports` field picks the right file for you, so always import from `"utilidades"`, never from a file inside the package.

## Import

### ES modules: named imports

```js
import { randomInt, sleep, Maths, Arrays } from "utilidades";

console.log(randomInt(1, 6)); // e.g. 4
console.log(Maths.clamp(15, 0, 10)); // 10
console.log(Arrays.chunk([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

### ES modules: namespace import

```js
import * as utilidades from "utilidades";

utilidades.Strings.capitalize("hello"); // "Hello"
```

Prefer named imports: bundlers can then drop what you do not use (see [Custom Build](Custom-Build)).

### CommonJS

```js
const { randomInt, Maths } = require("utilidades");
```

`require` resolves to `dist/utilidades.umd.cjs` through the `exports` field.

### TypeScript

No extra package is needed. The declarations in `types/` are generated from the library's JSDoc and are found through the `types` condition of `exports`:

```ts
import { Physics } from "utilidades";

const v = new Physics.Vector2(3, 4);
const length: number = v.magnitude();
```

### CDN (jsDelivr)

jsDelivr can serve the package as an ES module. Pin the version you want:

```html
<script type="module">
  import { randomInt } from "https://cdn.jsdelivr.net/npm/utilidades@2/+esm";

  console.log(randomInt(1, 6));
</script>
```

## How the library is organised

Most functions are exported at the top level or grouped in a namespace:

| Namespace | Contents |
| --------- | -------- |
| `Arrays` | Array helpers: `chunk`, `shuffle`, `choice`, sorting, ... |
| `DataStructures` | `LinkedList`, `DoublyLinkedList`, `Queue`, `Stack`, `BinarySearchTree` |
| `Maths` | `clamp`, `lerp`, `map`, `median`, `range`, ... |
| `Physics` | `Vector2` and geometry helpers (angles, distances, rectangles, circles) |
| `Strings` | `capitalize` |
| top level | random values, logical operators, `EventSystem`, Fibonacci helpers, `sleep`, ... |

The full list is on the [Modules](Modules) page.

## Examples

The examples below are for version 2. Upgrading from 1.x? Read [Migrating to v2](Migrating-to-v2) first — for example, `Vector2.magnitude()` now returns the real length.

### Arrays

```js
import { Arrays } from "utilidades";

Arrays.chunk([1, 2, 3, 4, 5], 2); // [[1, 2], [3, 4], [5]]
Arrays.sortAscending([10, 2, 33]); // [2, 10, 33] (a sorted copy; the original is unchanged)
Arrays.isSorted([1, 2, 3]); // true
Arrays.choice(["a", "b", "c"]); // a random item, e.g. "b"
```

### Maths

```js
import { Maths } from "utilidades";

Maths.sum(1, 2, 3); // 6
Maths.average(2, 4, 6); // 4
Maths.clamp(15, 0, 10); // 10
Maths.lerp(0.5, 0, 100); // 50
Maths.map(5, 0, 10, 0, 100); // 50
Maths.percentage(25, 200); // 12.5
Maths.isEven(4); // true
```

### Physics

```js
import { Physics } from "utilidades";

Physics.calcCircleArea(5); // 78.53981633974483
Physics.calcDistanceBetweenTwoPoints(0, 0, 3, 4); // 5
Physics.calcRectangleCenter(10, 10, 20, 20); // { x: 20, y: 20 }
Physics.calcAngleBetweenTwoPointsVector2Degrees({ x: 0, y: 0 }, { x: 1, y: 1 }); // 45
```

### Data structures

```js
import { DataStructures } from "utilidades";
const { Stack, Queue } = DataStructures;

new Stack([10, 20, 30]).peek(); // 30 (last in, first out)
new Queue([10, 20, 30]).dequeue(); // 10 (first in, first out)
```

### Strings and top-level helpers

```js
import { Strings, reverseString, xor, sleep } from "utilidades";

Strings.capitalize("hello"); // "Hello"
reverseString("abc"); // "cba"
xor(true, false); // true

await sleep(500); // waits 500 ms without blocking the thread
```

## Next steps

- [Modules](Modules) — every export.
- [API docs](https://201flaviosilva.github.io/utilidades/) — parameters, return values and more examples for each function.
- [Node](Node) — Node.js specifics.
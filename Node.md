# Node

Utilidades works in Node.js with both module systems.

## Install

```sh
npm install utilidades
```

## ES modules

In a project with `"type": "module"` in its `package.json`, or in a `.mjs` file:

```js
import { randomInt, Maths } from "utilidades";

console.log(randomInt(1, 10));
console.log(Maths.median(5, 1, 3)); // 3
```

## CommonJS

In a CommonJS project, or in a `.cjs` file:

```js
const { randomInt, Maths } = require("utilidades");

console.log(randomInt(1, 10));
```

`require("utilidades")` is resolved through the `exports` field of the package to `dist/utilidades.umd.cjs`. Do not require files inside the package directly: older guides pointed to `utilidades/build/utilidades.min.cjs`, which no longer exists.

## Node version

- **Using the library:** the published files are plain modern JavaScript with no runtime dependencies. No minimum Node.js version is declared for consumers; use a currently supported Node.js release.
- **Developing the library:** cloning the repository and running its scripts requires Node.js 22.12 or newer and npm 11 or newer (see [Development](Development)).

## Next steps

- [Getting Started](Getting-Started) — more import styles and examples.
- [Modules](Modules) — everything the library exports.
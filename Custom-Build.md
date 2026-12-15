# Custom Build

## You probably do not need one

The library is published as an ES module with named exports. When you import only what you use, modern bundlers (Vite, Rollup, webpack, esbuild) keep just that code in your bundle:

```js
import { clamp } from "utilidades";
```

Build your own bundle only when you need a file outside a bundler, for example a smaller standalone script.

## Build your own bundle

### 1. Clone and install

You need Node.js 22.12 or newer and npm 11 or newer.

```sh
git clone https://github.com/201flaviosilva/utilidades.git
cd utilidades
npm ci
```

### 2. Know the current configuration

The library is built with [Vite](https://vite.dev/) in library mode. The `build` part of `vite.config.js` is:

```js
import { defineConfig } from "vite";

export default defineConfig({
  build: {
    lib: {
      entry: "./src/main.js",
      name: "Utilidades",
      fileName: "utilidades"
    }
  },
  // ...test settings
})
```

- `entry` — the file whose exports become the library.
- `name` — the global variable used by the UMD build (`Utilidades`).
- `fileName` — the base name of the output files: today `dist/utilidades.js` (ES module) and `dist/utilidades.umd.cjs` (UMD).

### 3. Choose what goes in

Create an entry file that re-exports only what you need, for example `src/custom.js`:

```js
export { clamp, lerp, map } from "./Maths/index.js";
export { Vector2 } from "./Physics/index.js";
export { randomInt } from "./randomNumber.js";
```

Then point `build.lib.entry` to it and, if you like, change the other options:

```js
build: {
  lib: {
    entry: "./src/custom.js",
    name: "MyUtils",          // global name for the UMD build
    fileName: "my-utils",     // output file base name
    formats: ["es"],          // only the ES module build ("es", "umd", ...)
  },
  minify: false,              // keep the output readable
},
```

See the Vite docs on [library mode](https://vite.dev/guide/build.html#library-mode) and [build options](https://vite.dev/config/build-options.html) for every option.

### 4. Build

```sh
npm run compile
```

The files are written to `dist/`. `npm run compile` only runs `vite build`; `npm run build` also cleans the output folders and regenerates the API docs and the TypeScript types.
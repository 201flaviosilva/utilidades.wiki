# Migrating to v2

Version 2.0 modernizes the tooling, fixes several long-standing bugs and removes helpers that native JavaScript now covers. Most code keeps working, but a few results change. This page lists everything you may need to touch when upgrading from 1.x.

```sh
npm install utilidades@2
```

## 1. Removed functions

| Removed in 2.0 | Use instead |
| --- | --- |
| `clone(value)` | the native `structuredClone(value)` |
| `decimal2Binary(value)` | the native `Number(value).toString(2)` |
| `binary2Decimal(value)` | the native `parseInt(value, 2)` |
| `Physics.Vector2#distanceSqrt(v)` | `Physics.Vector2#distance(v)` (same result) |

## 2. Changed results in `Physics.Vector2`

In 1.x the names were swapped. In 2.0 they mean what they say:

| Method | 1.x returned | 2.0 returns |
| --- | --- | --- |
| `magnitude()` | the squared length | the real length — `new Vector2(3, 4).magnitude() // 5` |
| `magnitudeSqr()` | the real length | the squared length — `// 25` |
| `distance(v)` | the squared distance | the real distance |
| `distanceSqr(v)` | — (new) | the squared distance |

If you relied on the old values, swap `magnitude` ↔ `magnitudeSqr` and use `distanceSqr` where you used `distance`. `moveTowards(target)` no longer mutates `target`, and `normalize()` now produces a vector of length 1.

## 3. Bug fixes that change results

These were bugs, but code that worked around them may see different values:

- **`randomInt(min, max)`** — now uniform; both bounds are still included. In 1.x the limits came up half as often as the other values.
- **`Arrays.choice(array)`** — never returns `undefined` for a non-empty array.
- **`Arrays.shuffle(array)`** — uses Fisher–Yates (uniform). The non-mutating mode returns a shallow copy (the items keep their references) and no longer adds `undefined` items.
- **`compare2Objects(a, b)`** — deep comparison, independent of key order; dates are compared by value and `NaN` equals `NaN`.
- **`Maths.mode(...)`** — `1` and `"1"` (and different objects) are no longer counted as the same element.
- **`Maths.isOdd(n)`** — returns `true` for negative odd numbers.
- **`Physics.calcRectanglePerimeter(rect)`** — uses `width` and `height` (1.x used `x` and `y`).
- **`randomString(options)`** — partial options keep the defaults for the rest (1.x produced `"undefined…"`), the character lists are correct, and it returns `""` when every group is disabled.
- **`DataStructures.LinkedList#remove(index)`** — `remove(size)` returns `undefined` instead of removing the last node, and removing the last node keeps `tail` correct.

## 4. TypeScript types

The types in `types/` are generated from the JSDoc, which was reviewed for every function in 2.0. They are more precise (for example `Array<number>` and object shapes instead of `any`/`Object`), so a TypeScript project may report new, legitimate type errors after upgrading.

## 5. Node.js and tooling

- `package.json` declares `engines: node >= 22.12, npm >= 11`. npm only warns about this when you install on an older Node, unless you enable `engine-strict`.
- Contributors need Node 22.12+ and npm 11+; see [Development](Development).

## 6. Known issues still open in 2.0

Some functions have documented bugs that are not fixed yet (each is marked **Known issue** in the [API docs](https://201flaviosilva.github.io/utilidades/) and pinned by a test): the rectangle angle and overlap helpers in `Physics`, `EventSystem#once`, `randomFloat` with a single argument, `randomColor` zero-padding, and a few `DataStructures` edge cases. See the [Changelog](https://github.com/201flaviosilva/utilidades/blob/main/CHANGELOG.md) for the full list of changes.
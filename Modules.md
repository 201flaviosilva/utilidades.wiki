# Modules

Everything exported by `utilidades`, grouped as in [`src/main.js`](https://github.com/201flaviosilva/utilidades/blob/main/src/main.js). Each description is the first line of the function's JSDoc. For parameters, return values and examples, see the [API docs](https://201flaviosilva.github.io/utilidades/).

```js
import { Arrays, DataStructures, Maths, Physics, Strings, randomInt } from "utilidades";
```

## Arrays

| Export | Description |
| ------ | ----------- |
| `allEqual` | Checks if all the elements of an array are equal (compared by their `JSON.stringify` representation). |
| `choice` | Returns a random item of an array, every item having the same probability. |
| `chunk` | Splits an array into smaller arrays of a given size. |
| `findBigObject` | Returns the object of an array with the biggest value of a numeric property. |
| `findLowObject` | Returns the object of an array with the lowest value of a numeric property. |
| `isItemInCommon` | Checks if at least one item exists in both arrays. |
| `isSorted` | Checks if an array is sorted from lowest to highest. |
| `moveLeft` | Rotates the elements of an array to the left (changes the original array). |
| `moveRight` | Rotates the elements of an array to the right (changes the original array). |
| `removeDuplicatesObj` | Removes the objects of an array that repeat the value of a given property, keeping the first occurrence. |
| `shuffle` | Randomizes the order of the items of an array with the Fisher–Yates algorithm (in place by default). |
| `sortAscending` | Sorts an array of numbers in ascending order (returns a copy by default). |
| `sortAscendingObject` | Sorts an array of objects in ascending order by a numeric property. |
| `sortDescending` | Sorts an array of numbers in descending order (returns a copy by default). |
| `sortDescendingObject` | Sorts an array of objects in descending order by a numeric property. |

## DataStructures

| Export | Description |
| ------ | ----------- |
| `BinarySearchTree` | A binary search tree of numbers. |
| `BinarySearchTreeInstance` | A shared, ready-to-use `BinarySearchTree` instance (empty when the module is loaded). |
| `BSTNode` | A node of a `BinarySearchTree`. |
| `DoublyLinkedList` | A doubly linked list. |
| `DLLNode` | A node of a `DoublyLinkedList`. |
| `LinkedList` | A singly linked list. |
| `LLNode` | A node of a `LinkedList`. |
| `Queue` | A first-in, first-out queue. |
| `QueueNode` | A node of a `Queue`. |
| `Stack` | A last-in, first-out stack. |
| `StackNode` | A node of a `Stack`. |

## Maths

| Export | Description |
| ------ | ----------- |
| `average` | Calculates the average (arithmetic mean) of all the given numbers. |
| `clamp` | Restricts a value to the range between a minimum and a maximum (both included). |
| `degreesToRadians` | Converts an angle from degrees to radians. |
| `divideEvenly` | Returns `numberDivisions` evenly spaced numbers from `min` to `max`, both included. |
| `divideEvenlyWithSpread` | Returns `numberDivisions` evenly spaced numbers from `-spread` to `spread`, centred on 0. |
| `division` | Divides the first number by each of the following numbers, from left to right. |
| `factorial` | Calculates the factorial of a number. |
| `getPositionWithAngleDistance` | Calculates the position reached by moving a distance from an origin in the direction of an angle (radians). |
| `invertedLerp` | Returns where a value lies between `start` and `end`, as a number between 0 and 1 (the inverse of `lerp`). |
| `isDecimal` | Checks whether a number has a fractional part. |
| `isEven` | Checks whether a number is even. |
| `isOdd` | Checks whether a number is odd. |
| `isMultipleOf` | Checks whether a number is a multiple of another. |
| `isNarcissisticNumber` | Checks whether a number is narcissistic (equal to the sum of its digits, each raised to the number of digits). |
| `isValidNumber` | Checks whether a value is a number other than `NaN`. |
| `lerp` | Returns the value at a given fraction of the way from `min` to `max` (linear interpolation). |
| `map` | Re-maps a number from one range to another, keeping its relative position. |
| `median` | Returns the median (middle value) of the given numbers. |
| `mode` | Returns the most repeated of the given elements. |
| `multiplication` | Calculates the product of all the given numbers. |
| `negative` | Returns the negative of the absolute value of a number. |
| `percentage` | Calculates which percentage of `total` the given value represents. |
| `radiansToDegrees` | Converts an angle from radians to degrees. |
| `range` | Returns the numbers from `start` to `end`, increasing by `step`, leaving out the `skip` ranges. |
| `roundNumber` | Rounds a number to at most `maxOfDecimals` decimal places. |
| `subtraction` | Subtracts each of the following numbers from the first one, from left to right. |
| `sum` | Calculates the sum of all the given numbers. |

## Physics

| Export | Description |
| ------ | ----------- |
| `Vector2` | A two-dimensional vector (or point) with `x` and `y` components. |
| `calcAngleBetweenTwoPoints` | Calculates the angle, in radians, of the line from a first point to a second point. |
| `calcAngleBetweenTwoPointsDegrees` | Calculates the angle, in degrees, of the line from a first point to a second point. |
| `calcAngleBetweenTwoPointsVector2` | Same as `calcAngleBetweenTwoPoints`, with the points given as `{x, y}` objects. |
| `calcAngleBetweenTwoPointsVector2Degrees` | Same as `calcAngleBetweenTwoPointsDegrees`, with the points given as `{x, y}` objects. |
| `calcAngleBetweenRectangles` | Calculates an angle, in radians, between two rectangles. **Known issue**, see its API docs. |
| `calcAngleBetweenRectanglesByCoordinates` | Same, with the rectangles given by coordinates and dimensions. **Known issue**, see its API docs. |
| `calcCircleArea` | Calculates the area of a circle. |
| `calcCirclePerimeter` | Calculates the perimeter (circumference) of a circle. |
| `calcRectangleArea` | Calculates the area of a rectangle. |
| `calcRectanglePerimeter` | Calculates the perimeter of a rectangle given as a bounds object. |
| `calcRectanglePerimeterByDimensions` | Calculates the perimeter of a rectangle from its width and height. |
| `calcRectangleCenter` | Calculates the centre of a rectangle from its top-left corner and dimensions. |
| `calcRectangleCenterX` | Calculates the x coordinate of the centre of a rectangle. |
| `calcRectangleCenterY` | Calculates the y coordinate of the centre of a rectangle. |
| `calcRectangleCenterFromBounds` | Calculates the centre of a rectangle given as a bounds object. |
| `calcRectangleCenterXFromBounds` | Calculates the x coordinate of the centre of a rectangle given as a bounds object. |
| `calcRectangleCenterYFromBounds` | Calculates the y coordinate of the centre of a rectangle given as a bounds object. |
| `calcRectangleVertices` | Returns the four corners of a rectangle, clockwise from the top-left corner. |
| `calcVerticesFromRectangleBounds` | Returns the four corners of a rectangle given as a bounds object. |
| `calcDistanceBetweenTwoPoints` | Calculates the Euclidean distance between two points. |
| `calcDistanceBetweenTwoPointObjects` | Same, with the points given as `{x, y}` objects. |
| `calcDistanceBetweenCircles` | Calculates the distance between the edges of two circles (negative when they overlap). |
| `calcDistanceBetweenCirclesByCoordinates` | Same, with the circles given by their centres and radii. |
| `calcOverlapBetweenRectangles` | Calculates the area of overlap between two rectangles. **Known issue**, see its API docs. |
| `calcOverlapBetweenRectanglesByCoordinates` | Same, with the rectangles given by coordinates and dimensions. **Known issue**, see its API docs. |
| `topDownCarMovimentation` | Calculates the next position, rotation and speed of a car seen from above (one update step). |

## Strings

| Export | Description |
| ------ | ----------- |
| `capitalize` | Returns a copy of the string with its first character in upper case. |

## Top level

| Export | Description |
| ------ | ----------- |
| `EventSystem` | A minimal publish/subscribe event emitter. |
| `EventSystemInstance` | A shared `EventSystem` instance, to use one event bus across the whole application. |
| `Fibonacci` | Steps through the Fibonacci sequence one number at a time, forwards and backwards. |
| `fibonacciSequence` | Returns the first `times` numbers of the Fibonacci sequence. |
| `fibonacciUntil` | Returns the Fibonacci numbers lower than `max`. |
| `fibonacciCustomSequence` | Builds a Fibonacci-like sequence that starts at `start` and stops after `end`. |
| `recursiveFibonacci` | Returns the Fibonacci number at a given position, computed recursively. |
| `MEGABYTE_IN_KILOBYTES` | The number of kilobytes in one megabyte. |
| `allCharactersSame` | Checks whether every character of a string (or item of an array) is equal to the first one. |
| `and` | Checks whether all the given values are truthy. |
| `or` | Checks whether at least one of the given values is truthy. |
| `xor` | Checks whether exactly one of the two values is truthy. |
| `choiceTrend` | Picks a random index, where each index has a given probability. |
| `compare2Objects` | Checks whether two values are deeply equal. |
| `getDate` | Returns the parts of the current local date and time in one object. |
| `getVersion` | Returns the version of the library. |
| `isObjectEmpty` | Checks whether the given object has no own enumerable keys. |
| `isFalsy` | Checks whether a value is falsy or an empty object/array. |
| `isTruthy` | The opposite of `isFalsy`. |
| `randomColor` | Returns a random color as a CSS hexadecimal string. |
| `randomColor0X` | Returns a random color as a `0x` hexadecimal string. |
| `randomRGBColor` | Returns a random CSS `rgb()` color. |
| `randomRGBAColor` | Returns a random CSS `rgba()` color. |
| `randomFloat` | Returns a random number between `min` and `max`, rounded to `precision` decimal places. |
| `randomInt` | Returns a random integer between `min` and `max`, both included. |
| `randomNumber` | Returns a random number between `min` and `max`, with 2 decimal places. |
| `randomString` | Generates a random string from the enabled character groups. |
| `randomWalk` | Generates a random walk from the origin, one unit per step. |
| `reverseString` | Reverses the order of the characters of a string. |
| `sleep` | Returns a promise that resolves after the given time. |
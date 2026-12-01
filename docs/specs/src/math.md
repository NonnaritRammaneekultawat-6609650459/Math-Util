#Specification: src/math.js

Generate exactly seven top-level Jest tests. Do not use test.each or it.each. Use the requirement ID in each test name. Import the exported functions from src/math.js.

[REQ-MATH-001] Exports and validation: Confirm all six exports are functions: add, subtract, multiply, divide, calculatePercentage, and modulo. For every function, verify invalid arguments throw TypeError: string, null, undefined, or NaN uses message Inputs must be valid numbers; Infinity or -Infinity uses message Inputs must be finite numbers. Check invalid values in both argument positions.

[REQ-MATH-002] Addition: Verify add(2, 3) === 5, add(-2, 3) === 1, and add(0, 0) === 0.

[REQ-MATH-003] Subtraction: Verify subtract(7, 2) === 5, subtract(2, 7) === -5, and subtract(-0, 0) returns positive zero using Object.is(result, -0) === false.

[REQ-MATH-004] Multiplication: Verify multiply(3, 4) === 12, multiply(-3, 4) === -12, and a negative-zero result is normalized to positive zero.

[REQ-MATH-005] Division: Verify divide(8, 2) === 4 and divide(7, 2) === 3.5. Dividing by 0 or -0 must throw Error with message Cannot divide by zero. A negative-zero result must be normalized to positive zero.

[REQ-MATH-006] Percentage: Verify calculatePercentage(25, 100) === 25, calculatePercentage(1, 3) is approximately 33.33333333333333, and a total of 0 or -0 returns 0.

[REQ-MATH-007] Modulo: Verify modulo(7, 4) === 3, modulo(-7, 4) === 1, and modulo(5.5, 2) is approximately 1.5. Dividing modulo by 0 or -0 must throw Error with message Cannot modulo by zero.

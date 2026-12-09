# JavaScript Fundamentals -- Part 2

## Strict Mode

Strict mode helps catch common coding mistakes by making JavaScript
throw errors instead of failing silently. Add it at the beginning of the
script:

```javascript
"use strict";
```

It also prevents the use of certain reserved words as variable names.

## Functions

A function is a reusable block of code that runs when it is called.

```javascript
function logger() {
  console.log("Hello!");
}

logger();
```

Functions can accept **parameters** and return a value:

```javascript
function fruitProcessor(apples, oranges) {
  return `Juice with ${apples} apples and ${oranges} oranges.`;
}

const juice = fruitProcessor(5, 2);
```

- **Parameters** are placeholders in the function definition.
- **Arguments** are the actual values passed when calling it.
- Functions help avoid repeating code (DRY -- Don't Repeat Yourself).

### Function Declaration and Expression

```javascript
// Function declaration
function calcAge(birthYear) {
  return 2037 - birthYear;
}

// Function expression
const calcAge = function (birthYear) {
  return 2037 - birthYear;
};
```

A function declaration can be called before it appears in the code
because of hoisting. A function expression cannot be used before it is
assigned.

### Arrow Functions

Arrow functions provide a shorter way to write function expressions.

```javascript
const calcAge = (birthYear) => 2037 - birthYear;

const yearsUntilRetirement = (birthYear, name) => {
  const age = 2037 - birthYear;
  return `${name} retires in ${65 - age} years.`;
};
```

- Parentheses can be omitted for one parameter.
- A one-line expression returns its result automatically.
- Multiple statements need curly braces and an explicit `return`.
- Arrow functions do not have their own `this`.

Functions can also call other functions to split a task into smaller
reusable parts. The `return` statement immediately ends the function.

## Arrays

Arrays store multiple values in one variable. Their positions start from
index `0`.

```javascript
const friends = ["Michael", "Steven", "Peter"];

console.log(friends[0]); // Michael
console.log(friends.length); // 3
console.log(friends[friends.length - 1]); // Peter
```

An array declared with `const` can have its elements changed, but the
whole array cannot be reassigned.

```javascript
friends[1] = "Jay";
```

Arrays can contain different data types, including other arrays.

### Common Array Methods

---

Method What it does

---

`push()` Adds an element at the end

`unshift()` Adds an element at the beginning

`pop()` Removes the last element

`shift()` Removes the first element

`indexOf()` Returns the position of an element,
or `-1` if it is not found

`includes()` Checks whether an element exists;
returns `true` or `false`

---

`push()` and `unshift()` return the new array length. `pop()` and
`shift()` return the removed element.

## Objects

Objects store related information as **key-value pairs**. Each value is
accessed using its property name.

```javascript
const person = {
  firstName: "Jonas",
  lastName: "Schmedtmann",
  age: 46,
  job: "teacher",
};
```

Unlike arrays, object properties are accessed by their names rather than
their positions.

### Dot and Bracket Notation

```javascript
person.firstName; // Dot notation
person["lastName"]; // Bracket notation
```

Bracket notation is useful when the property name is stored in a
variable or needs to be created using an expression.

New properties can be added using either notation:

```javascript
person.location = "Portugal";
person["twitter"] = "@jonas";
```

### Object Methods

A function stored inside an object is called a **method**.

```javascript
const person = {
  birthYear: 1991,
  calcAge: function () {
    this.age = 2037 - this.birthYear;
    return this.age;
  },
};

person.calcAge();
```

Inside an object method, `this` refers to the object that calls the
method. It can be used to access or update the object's other
properties.

## Loops

Loops run a block of code repeatedly.

### For Loop

Use a `for` loop when you know how many times the code should run.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

It has three parts:

- **Initialization:** Sets the starting value (`let i = 1`).
- **Condition:** Decides whether the loop continues (`i <= 5`).
- **Update:** Changes the counter after each run (`i++`).

### Looping Through Arrays

A `for` loop can access each array element using its index.

```javascript
const names = ["Jonas", "Mark", "Peter"];

for (let i = 0; i < names.length; i++) {
  console.log(names[i]);
}
```

### `continue` and `break`

- `continue` skips the current iteration and moves to the next one.
- `break` stops the loop completely.

### Reverse and Nested Loops

A loop can move backwards through an array:

```javascript
for (let i = names.length - 1; i >= 0; i--) {
  console.log(names[i]);
}
```

A **nested loop** is a loop inside another loop. The inner loop
completes all its iterations for each iteration of the outer loop.

## While Loop

A `while` loop continues as long as its condition is true. It is useful
when the number of iterations is not known in advance.

```javascript
let rep = 1;

while (rep <= 5) {
  console.log(rep);
  rep++;
}
```

A `while` loop can also repeat an action until a condition is met, such
as rolling a die until the result is `6`.

**For vs. While:** - Use `for` when the number of iterations is known. -
Use `while` when the number of iterations is uncertain.

# JavaScript Fundamentals -- Part 2

## Strict Mode

Strict mode helps catch common coding mistakes by making JavaScript
throw errors instead of failing silently. Add it at the beginning of the
script:

```javascript
"use strict";
```

It also prevents the use of certain reserved words as variable names.

## Functions

A function is a reusable block of code that runs when it is called.

```javascript
function logger() {
  console.log("Hello!");
}

logger();
```

Functions can accept **parameters** and return a value:

```javascript
function fruitProcessor(apples, oranges) {
  return `Juice with ${apples} apples and ${oranges} oranges.`;
}

const juice = fruitProcessor(5, 2);
```

- **Parameters** are placeholders in the function definition.
- **Arguments** are the actual values passed when calling it.
- Functions help avoid repeating code (DRY -- Don't Repeat Yourself).

### Function Declaration and Expression

```javascript
// Function declaration
function calcAge(birthYear) {
  return 2037 - birthYear;
}

// Function expression
const calcAge = function (birthYear) {
  return 2037 - birthYear;
};
```

A function declaration can be called before it appears in the code
because of hoisting. A function expression cannot be used before it is
assigned.

### Arrow Functions

Arrow functions provide a shorter way to write function expressions.

```javascript
const calcAge = (birthYear) => 2037 - birthYear;

const yearsUntilRetirement = (birthYear, name) => {
  const age = 2037 - birthYear;
  return `${name} retires in ${65 - age} years.`;
};
```

- Parentheses can be omitted for one parameter.
- A one-line expression returns its result automatically.
- Multiple statements need curly braces and an explicit `return`.
- Arrow functions do not have their own `this`.

Functions can also call other functions to split a task into smaller
reusable parts. The `return` statement immediately ends the function.

## Arrays

Arrays store multiple values in one variable. Their positions start from
index `0`.

```javascript
const friends = ["Michael", "Steven", "Peter"];

console.log(friends[0]); // Michael
console.log(friends.length); // 3
console.log(friends[friends.length - 1]); // Peter
```

An array declared with `const` can have its elements changed, but the
whole array cannot be reassigned.

```javascript
friends[1] = "Jay";
```

Arrays can contain different data types, including other arrays.

### Common Array Methods

---

Method What it does

---

`push()` Adds an element at the end

`unshift()` Adds an element at the beginning

`pop()` Removes the last element

`shift()` Removes the first element

`indexOf()` Returns the position of an element,
or `-1` if it is not found

`includes()` Checks whether an element exists;
returns `true` or `false`

---

`push()` and `unshift()` return the new array length. `pop()` and
`shift()` return the removed element.

## Objects

Objects store related information as **key-value pairs**. Each value is
accessed using its property name.

```javascript
const person = {
  firstName: "Jonas",
  lastName: "Schmedtmann",
  age: 46,
  job: "teacher",
};
```

Unlike arrays, object properties are accessed by their names rather than
their positions.

### Dot and Bracket Notation

```javascript
person.firstName; // Dot notation
person["lastName"]; // Bracket notation
```

Bracket notation is useful when the property name is stored in a
variable or needs to be created using an expression.

New properties can be added using either notation:

```javascript
person.location = "Portugal";
person["twitter"] = "@jonas";
```

### Object Methods

A function stored inside an object is called a **method**.

```javascript
const person = {
  birthYear: 1991,
  calcAge: function () {
    this.age = 2037 - this.birthYear;
    return this.age;
  },
};

person.calcAge();
```

Inside an object method, `this` refers to the object that calls the
method. It can be used to access or update the object's other
properties.

## Loops

Loops run a block of code repeatedly.

### For Loop

Use a `for` loop when you know how many times the code should run.

```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

It has three parts:

- **Initialization:** Sets the starting value (`let i = 1`).
- **Condition:** Decides whether the loop continues (`i <= 5`).
- **Update:** Changes the counter after each run (`i++`).

### Looping Through Arrays

A `for` loop can access each array element using its index.

```javascript
const names = ["Jonas", "Mark", "Peter"];

for (let i = 0; i < names.length; i++) {
  console.log(names[i]);
}
```

### `continue` and `break`

- `continue` skips the current iteration and moves to the next one.
- `break` stops the loop completely.

### Reverse and Nested Loops

A loop can move backwards through an array:

```javascript
for (let i = names.length - 1; i >= 0; i--) {
  console.log(names[i]);
}
```

A **nested loop** is a loop inside another loop. The inner loop
completes all its iterations for each iteration of the outer loop.

## While Loop

A `while` loop continues as long as its condition is true. It is useful
when the number of iterations is not known in advance.

```javascript
let rep = 1;

while (rep <= 5) {
  console.log(rep);
  rep++;
}
```

A `while` loop can also repeat an action until a condition is met, such
as rolling a die until the result is `6`.

**For vs. While:** - Use `for` when the number of iterations is known. -
Use `while` when the number of iterations is uncertain.

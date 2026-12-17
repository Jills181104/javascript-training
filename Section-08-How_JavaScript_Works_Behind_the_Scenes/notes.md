# How JavaScript Works Behind the Scenes

## JavaScript Overview

JavaScript is a **high-level, prototype-based, object-oriented, multi-paradigm, dynamically typed, single-threaded and garbage-collected language**. It uses first-class functions and a non-blocking event loop.

- **High-level:** Handles many low-level tasks automatically.
- **Garbage-collected:** Automatically frees memory that is no longer needed.
- **JIT compiled:** Modern engines compile and execute code using just-in-time compilation.
- **Multi-paradigm:** Supports procedural, object-oriented and functional programming.
- **Prototype-based:** Objects can inherit properties and methods from other objects.
- **First-class functions:** Functions can be stored in variables, passed as arguments and returned from other functions.
- **Dynamic:** Types are determined at runtime and can change.
- **Single-threaded:** JavaScript executes one task at a time on its main thread.
- **Non-blocking:** The event loop helps handle longer tasks without blocking the main thread.

## JavaScript Engine and Runtime

A **JavaScript engine** executes JavaScript code. Google's V8 is an example used by Chrome and Node.js.

The engine mainly uses:

- **Call Stack:** Keeps track of the code currently being executed.
- **Heap:** Stores objects and other dynamically allocated data.

Modern engines use a JIT compilation process:

1. **Parsing:** Reads source code and creates an Abstract Syntax Tree (AST).
2. **Compilation:** Converts code into machine code.
3. **Execution:** Runs the compiled code.
4. **Optimization:** Improves performance during execution.

### JavaScript Runtime

The runtime provides the engine with the environment and features needed to run JavaScript.

In a browser, it includes the JavaScript engine, Web APIs (such as DOM, timers and Fetch), the event loop and callback queue. Node.js has a different runtime, including C++ bindings and a thread pool.

The **event loop** helps JavaScript handle tasks without blocking its single main thread. Callbacks wait in a queue and can be processed when the call stack is free.

## Execution Context and Call Stack

An **execution context** is the environment in which JavaScript code runs. It stores the information needed to execute the code.

- **Global execution context:** Created once for code outside functions.
- **Function execution context:** A new context is created whenever a function is called.
- A function's body runs only when the function is called.

An execution context contains:

- **Variable environment:** Stores variable and function declarations, along with the `arguments` object in regular functions.
- **Scope chain:** Provides access to variables from outer scopes.
- **`this` keyword:** Its value is determined by how a function is called.

The **call stack** keeps execution contexts in order. New function calls are added to the top, and completed calls are removed.

## Scope and Scope Chain

**Scoping** defines where variables can be accessed. **Lexical scoping** means scope is determined by where functions and blocks are written in the code.

### Types of Scope

- **Global scope:** Variables declared outside functions and blocks; accessible throughout the program.
- **Function scope:** Variables declared inside a function; accessible only within that function.
- **Block scope:** Variables declared with `let` and `const` inside a block are accessible only within that block.

`var` is function-scoped, while `let` and `const` are block-scoped.

### Scope Chain

A scope can access variables from its own scope and all outer scopes, but it cannot access variables from inner scopes.

When JavaScript cannot find a variable in the current scope, it searches outward. This is called **variable lookup**.

The scope chain depends on where functions are written in the code, not the order in which they are called.

## Hoisting and Temporal Dead Zone (TDZ)

**Hoisting** is JavaScript's behaviour of processing declarations before executing the code. Some declarations can be accessed before their written position.

| Declaration          | Hoisted?                            | Initial value   |
| -------------------- | ----------------------------------- | --------------- |
| Function declaration | Yes                                 | Actual function |
| `var`                | Yes                                 | `undefined`     |
| `let` and `const`    | No usable access before declaration | Uninitialized   |

Function expressions and arrow functions behave according to whether they are assigned to `var`, `let` or `const`.

The **Temporal Dead Zone (TDZ)** is the period between entering a scope and initializing a `let` or `const` variable. Accessing it during this period causes a `ReferenceError`.

## The `this` Keyword

`this` is a special value available in function execution contexts. Its value depends on **how the function is called**.

- **Method call:** `this` refers to the object calling the method.
- **Regular function call:** `this` is `undefined` in strict mode.
- **Arrow function:** Uses the `this` value of its surrounding scope (lexical `this`).
- **Event listener:** `this` refers to the DOM element the handler is attached to.
- **`new`, `call`, `apply` and `bind`:** These have their own rules for setting `this`.

`this` does not refer to the function itself or its variable environment.

## Memory Management: Primitives and Objects

JavaScript manages memory automatically. Every value follows a basic memory lifecycle:

1. **Allocate:** Memory is reserved when a value is created.
2. **Use:** The program reads or updates the value.
3. **Release:** Memory is freed when the value is no longer needed.

Primitive values include Number, String, Boolean, Undefined, Null, Symbol and BigInt.

Objects include object literals, arrays and functions. The course diagram shows primitive values and object references in the call stack, while objects are stored in the heap.

Variables holding objects contain references to those objects. Copying a reference does not create a separate copy of the object.

## Garbage Collection

**Garbage collection** automatically frees memory that is no longer needed.

The **Mark-and-Sweep algorithm** works in two steps:

1. **Mark:** Start from roots and mark all reachable objects as alive.
2. **Sweep:** Remove objects that were not marked because they are unreachable.

A **memory leak** happens when objects that are no longer needed remain reachable, so garbage collection cannot remove them.

The call stack's variable environment is removed when its execution context is popped from the stack. Objects in the heap are handled by garbage collection.

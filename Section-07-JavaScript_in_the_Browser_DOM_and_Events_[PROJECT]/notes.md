# JavaScript in the Browser: DOM and Events Fundamentals

## What is the DOM?

The **DOM (Document Object Model)** is a structured, tree-like representation of an HTML document created by the browser when a page loads.

JavaScript uses the DOM to access and change webpage elements, their text, HTML attributes and CSS styles.

## DOM Tree Structure

The browser represents HTML elements as a tree of objects.

- `document` is the main entry point to the DOM.
- HTML elements become nodes in the tree.
- Elements can contain other elements and text nodes.
- The tree structure represents the relationships between elements.

Example:

```javascript
document.querySelector("p");
```

This selects the first paragraph element in the document.

## DOM and JavaScript

The DOM is **not part of JavaScript itself**. It is provided by the browser through Web APIs.

An **API (Application Programming Interface)** provides methods and properties that allow different parts of software to interact.

The browser provides several Web APIs, including:

- **DOM API:** Methods and properties used to access and manipulate webpage elements.
- **Timers:** Used to run code after a delay or at regular intervals.
- **Fetch:** Used to make network requests and retrieve data.

JavaScript can interact with these browser APIs to work with the webpage and browser features.

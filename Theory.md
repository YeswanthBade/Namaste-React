# Episode 01 – Inception | Theory

This document covers the theory concepts discussed in Episode 01 of the Namaste React course.

---

## 1. What is Emmet?
Emmet is a productivity tool built into modern code editors that helps developers write HTML and CSS faster using short abbreviations. Instead of writing repetitive code manually, developers can use Emmet shortcuts that expand into full code structures. This improves development speed and reduces errors during markup writing.

---

## 2. Difference between a Library and a Framework?
A library is a collection of reusable functions or tools that developers can use whenever needed. The developer remains in control of the application flow and decides when and where to use the library. React is an example of a library, as it focuses mainly on building user interfaces without enforcing a strict structure.

A framework, on the other hand, provides a complete structure for building applications. It defines rules, architecture, and flow, and the developer works within that predefined structure. In frameworks, the control flow is handled by the framework itself, making them more opinionated in nature.

---

## 3. What is CDN? Why do we use it?
CDN stands for Content Delivery Network. It is a network of servers distributed across different geographical locations that deliver web resources such as JavaScript files, images, and stylesheets. When a user accesses a website, the content is served from the nearest server, reducing load time.

CDNs are used to improve website performance, reduce latency, minimize server load, and provide high availability. They also allow developers to use popular libraries like React without installing them locally.

---

## 4. Why is React known as React?
React is called “React” because it reacts efficiently to changes in data or application state. When the state of an application changes, React updates only the specific parts of the user interface that are affected instead of reloading the entire page. This approach improves performance and provides a smooth user experience.

---

## 5. What is `crossorigin` in a script tag?
The `crossorigin` attribute is used when loading external resources such as scripts from another domain. It helps manage Cross-Origin Resource Sharing (CORS) by defining how the browser should handle requests to external origins. Using this attribute ensures better security, proper error handling, and safe resource sharing between different origins.

---

## 6. Difference between React and ReactDOM?
React is the core library responsible for creating user interface components, managing state, and handling component logic. It is platform-independent and focuses on how the UI behaves and updates.

ReactDOM is responsible for rendering React elements into the browser’s DOM. It acts as a bridge between React and the web browser, handling DOM-specific tasks such as mounting and updating elements on the webpage.

---

## 7. Difference between `react.development.js` and `react.production.js` via CDN?
The development version of React is designed for learning and debugging purposes. It includes helpful warnings, detailed error messages, and additional checks that assist developers during development. However, it is larger in size and slower in performance.

The production version of React is optimized for performance. It is minified, smaller in size, and does not include development warnings. This version is intended to be used in live applications to ensure faster load times and better performance.

---

## 8. What are `async` and `defer`?
The `async` and `defer` attributes are used with the `<script>` tag to control how JavaScript files are loaded and executed.

When `async` is used, the script is downloaded asynchronously and executed as soon as it is available, without waiting for the HTML parsing to complete. This can sometimes lead to execution order issues.

When `defer` is used, the script is downloaded in the background but executed only after the HTML document has been fully parsed. This makes `defer` a safer and more predictable option when scripts depend on DOM elements.

---

## Key Takeaways
This episode introduces the foundation of React and modern frontend development. It explains why React exists, how it efficiently updates the UI, and the importance of performance optimizations such as CDN usage and proper script loading strategies.

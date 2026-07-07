## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2026-07-07 - [Concurrent independent DB queries in Express]
**Learning:** [In Express server controllers using Mongoose, sequential execution of independent database queries causes waterfall execution and increases total request latency.]
**Action:** [Always use `Promise.all()` to run independent database queries concurrently to reduce response time.]

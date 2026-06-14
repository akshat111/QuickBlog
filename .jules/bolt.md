## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2024-06-14 - [Optimize getDashboard queries with Promise.all]
**Learning:** [Executing multiple independent database queries sequentially in Express controllers creates unnecessary waterfall execution, increasing request latency. In `adminController.js`, `getDashboard` was running four separate queries one after the other.]
**Action:** [Always use `Promise.all()` to execute sequential independent database queries (e.g., Mongoose aggregate counts or independent lookups) concurrently to avoid unnecessary waterfall execution and reduce total response time.]

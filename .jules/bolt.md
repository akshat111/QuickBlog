## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2024-05-24 - [Avoid Sequential Execution for Independent Queries]
**Learning:** [Executing independent database queries sequentially creates an artificial bottleneck, increasing total response time unnecessarily.]
**Action:** [Always use `Promise.all` to execute independent database queries concurrently to minimize latency.]

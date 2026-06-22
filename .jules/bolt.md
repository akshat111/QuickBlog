## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2024-05-24 - [Concurrent MongoDB Queries]
**Learning:** [Executing multiple independent Mongoose queries (e.g. `countDocuments`, `find`) sequentially with `await` causes a waterfall effect, increasing total request latency unnecessarily.]
**Action:** [Always use `Promise.all()` to run independent database queries concurrently in Express controllers, eliminating the waterfall effect and reducing response times.]

## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2024-05-24 - [Parallelize independent database queries]
**Learning:** [Executing independent Mongoose queries sequentially creates a waterfall effect that unnecessarily increases total request latency.]
**Action:** [Always wrap independent `await Model.find()` or `await Model.countDocuments()` calls in `Promise.all()` to execute them concurrently, optimizing response times.]

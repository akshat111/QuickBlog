## 2024-05-24 - [Avoid synchronous file reading in Express controllers]
**Learning:** [Using `fs.readFileSync` causes event loop starvation in Express server controllers during disk operations, blocking other concurrent requests.]
**Action:** [Always replace synchronous file I/O operations with asynchronous methods like `fs.promises.readFile` to prevent event loop starvation and maintain server responsiveness.]

## 2024-05-25 - [Execute independent database queries concurrently]
**Learning:** [Sequential execution of independent database queries (like `countDocuments`) creates a waterfall effect that artificially inflates endpoint latency, especially noticeable in aggregate endpoints like dashboards.]
**Action:** [Always group independent database promises using `Promise.all()` to execute them concurrently, reducing total latency to the duration of the longest single query.]
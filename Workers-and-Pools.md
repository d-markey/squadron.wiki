Squadron provides two ways to consume your services: **Workers** and **Worker Pools**.

---

## Workers (`Worker`)

A generated `Worker` (e.g., `MyServiceWorker`) represents a **single dedicated thread** (Isolate or Web Worker).

*   **1 Instance = 1 Thread**.
*   Requests are handled sequentially by that single thread.
*   Best for: Stateful services where context must be preserved, or simple offloading.

```dart
final worker = MyServiceWorker();
await worker.doWork();
worker.stop(); // Terminates the thread
```

## Worker Pools (`WorkerPool`)

A `WorkerPool` (e.g., `MyServiceWorkerPool`) manages **multiple Workers** to handle high concurrency.

*   **Load Balancing**: Distributes tasks among available workers.
*   **Scaling**: Can dynamically start/stop workers based on load.
*   **Stateless**: Ideally used for stateless tasks, as subsequent calls might go to different threads.

```dart
final pool = MyServiceWorkerPool(
  concurrencySettings: ConcurrencySettings(
    minWorkers: 2,
    maxWorkers: 4,
    maxParallel: 2, // tasks per worker before spinning up a new one
  )
);
await pool.start(); 
// ...
await pool.doWork(); // Dispatched to one of the workers
// ...
pool.stop(); // Stops all workers
```

### Concurrency Settings

*   **`minWorkers`**: Minimum number of workers to keep alive.
*   **`maxWorkers`**: Maximum number of workers to spawn.
  *   **`maxParallel`**: How many pending tasks a single worker can handle queueing before the pool decides to spawn a new worker (up to `maxWorkers`).
  
  ## Advanced Usage: Custom Task Execution
  
  By default, calling a service method on a `WorkerPool` dispatches the call to an available worker. If you need to perform a sequence of operations on the *same* worker (e.g., a multi-step component initialization or a transactional job), you can use the `execute` method.
  
  `execute` allows you to provide a callback that receives a `Worker` instance. The pool ensures that:
  1. An available worker is reserved for your callback.
  2. No other tasks are scheduled on that worker until your callback completes (subject to `maxParallel = 1` in the pool's concurrency settings).
  3. The worker is then released back to the pool afterwards.
  
  ```dart
  // Execute a sequence of operations on the same worker
  await pool.execute((worker) async {
    await worker.step1();
    await worker.step2();
    await worker.step3();
  });
  ```
  
  The same applies to `stream` for streaming operations.

## Lifecycle

*   **`start()`**: Explicitly starts the worker/pool. If you don't call it, it will auto-start on the first task, but explicit start allows catching initialization errors early.
*   **`stop()`**: Crucial. Terminates the underlying Isolates/Workers. If you forget this, your app (especially Dart VM apps) might not exit because the background isolates keep the process alive.

Next Step: Learn more about [Platform Support](Platform-Support).
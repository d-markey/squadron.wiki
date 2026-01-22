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

## Lifecycle

*   **`start()`**: Explicitly starts the worker/pool. If you don't call it, it will auto-start on the first task, but explicit start allows catching initialization errors early.
*   **`stop()`**: Crucial. Terminates the underlying Isolates/Workers. If you forget this, your app (especially Dart VM apps) might not exit because the background isolates keep the process alive.

Next Step: Learn more about [Platform Support](Platform-Support).
Squadron provides two ways to consume your services: **Workers** and **Worker Pools**.

---

## Workers (`Worker`)

A generated `Worker` (e.g., `MyServiceWorker`) represents a **single dedicated thread** (Isolate or Web Worker).

*   **1 Instance = 1 Thread**.
*   Requests are handled sequentially by that single thread.
*   Best for: Simple task offloading. Services should generally be stateless, though stateful patterns are possible — see [Stateful Workers](Stateful-Workers).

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
*   **`maxParallel`**: How many tasks a single worker can execute in parallel before the pool decides to spawn a new worker (up to `maxWorkers`).

For CPU-bound tasks, `maxParallel` should almost always be set to 1 to ensure proper workload distribution across available threads.
If `maxParallel` is greater than 1, the scheduler may queue additional tasks on a worker that is already executing a CPU-intensive task, even if other workers in the pool are idle. This can lead to suboptimal thread utilization and reduced overall throughput.

## Advanced Usage: Custom Task Execution

By default, calling a service method on a `WorkerPool` dispatches the call to an available worker. Each call is scheduled independently.

If you need to execute a sequence of operations as a single scheduled unit — without re-entering the pool scheduler between each step (for example, during multi-step initialization or a transactional job) — you can use the `execute` method.

`execute` allows you to provide a callback that receives a `Worker` instance. The pool ensures that:

1. An available worker is reserved for the duration of the callback.
2. No other tasks are scheduled on that worker until the callback completes (subject to `maxParallel = 1` in the pool's concurrency settings).
3. The worker is released back to the pool afterward.

```dart
// Execute a sequence of operations on the same worker
await pool.execute((worker) async {
  await worker.step1();
  await worker.step2();
  await worker.step3();
});
```

The same applies to `stream` for streaming operations.

For a detailed guide on using `execute` with `maxParallel: 1` to achieve safe, transactional state across multiple calls, see [Stateful Workers](Stateful-Workers).

## Lifecycle

*   **`start()`**: Explicitly starts the worker/pool. If you don't call it, it will auto-start on the first task, but explicit start allows catching initialization errors early.
*   **`stop()`**: Crucial. Terminates the underlying Isolates/Workers. If you forget this, your app (especially Dart VM apps) might not exit because the background isolates keep the process alive.

Next Step: Learn more about [Platform Support](Platform-Support).
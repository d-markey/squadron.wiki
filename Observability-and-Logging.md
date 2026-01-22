# Observability and Logging

Debugging background threads can be tricky because `print()` output might be swallowed, detached, or hard to associate with a specific worker.

## Statistics

Squadron keeps track of basic statistics for tuning your pools.

```dart
final stats = workerPool.stats;
for (var s in stats) {
    print('Worker ${s.id}: ${s.status}, Load: ${s.workload}');
}
```

*   `workload`: Current number of pending/running tasks.
*   `totalWorkload`: Total tasks processed.
*   `upTime`: Duration the worker has been alive.

## Channel Logger

Squadron provides a built-in mechanism to observe its internal workings through the `channelLogger` property available on workers and worker pools. This allows you to monitor Squadron's channel communications, worker lifecycle events, and internal operations without implementing custom logging infrastructure.

### Setting Up Channel Logging

The `channelLogger` property accepts any [Logger](https://pub.dev/packages/logger) instance. Once set, Squadron will automatically log internal events at various levels:

```dart
import 'package:logger/logger.dart';
import 'package:squadron/squadron.dart';

void main() async {
  // Create a logger instance
  final logger = Logger(
    printer: PrettyPrinter(),
    level: Level.debug,
  );
  
  // Create and configure your worker
  final worker = MyServiceWorker();
  worker.channelLogger = logger;
  
  // Start the worker - internal events will now be logged
  await worker.start();
  
  // Use the worker normally
  await worker.doSomething();
}
```

### Configuring Log Levels

You can control the verbosity of Squadron's internal logging by setting the logger's level:

*   **`Level.off`**: No logging
*   **`Level.fatal`**: Only critical errors
*   **`Level.error`**: Errors and fatal messages
*   **`Level.warning`**: Warnings, errors, and fatal messages
*   **`Level.info`**: Informational messages and above
*   **`Level.debug`**: Debug information and above
*   **`Level.trace`** or **`Level.all`**: All internal events including detailed traces

```dart
// Set the logger to capture debug-level and above
logger.level = Level.debug;
worker.channelLogger = logger;
```

### What Gets Logged

When a channel logger is configured, Squadron logs:

*   Worker start and stop events
*   Channel open and close operations
*   Request/response communications
*   Token cancellations
*   Internal state transitions
*   Error conditions and exceptions
*   Output from any custom `Logger` instances created in your worker services

**Note**: Squadron captures all `Logger` output from the worker thread, including messages from custom loggers in your service implementations.

This visibility into Squadron's internals is particularly useful for:

*   Debugging communication issues between workers
*   Understanding worker lifecycle and timing
*   Troubleshooting performance problems
*   Monitoring background thread behavior

### Example with Worker Pools

Channel loggers work with worker pools as well:

```dart
final pool = MyServiceWorkerPool();
pool.channelLogger = logger;

await pool.start();
// All workers in the pool will use the same logger
```

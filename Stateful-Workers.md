# Stateful Workers

Squadron workers are ideally designed to be **stateless** — they receive a request, compute a result, and return it without retaining mutable context between calls. This is the safest default because interleaved calls can corrupt shared fields in two distinct scenarios:

- **With a raw `Worker`**: Dart's cooperative multitasking means that every `await` inside a service method is a yield point. If multiple callers send requests concurrently to the same worker, a second request can start executing between two `await` statements of the first — even though there is only one thread.
- **With a `WorkerPool` and `maxParallel > 1`**: The pool may dispatch several tasks to the same worker at the same time, making the interleaving even more likely and harder to reason about.

That said, workers **can** hold state in their fields. The key is knowing when it is safe to do so. This page explains the risks and shows how to use `pool.execute()` with `maxParallel: 1` to get **exclusive, atomic access** to a worker — enabling safe stateful patterns like transactional workflows with explicit commit and rollback.

---

## The Risk: Interleaved Calls

Consider a service that stores an intermediate value in a field:

```dart
@SquadronService()
base class SessionService {
  String? _currentUser;

  @SquadronMethod()
  Future<void> login(String user) async {
    _currentUser = user;     // (1)
    await _initSession();    // (2) — yields here!
  }

  @SquadronMethod()
  Future<String?> whoAmI() async => _currentUser;
}
```

If `maxParallel > 1`, another `login()` call can be dispatched to the same worker between steps `(1)` and `(2)`. The field is overwritten before `_initSession()` completes, leading to silent corruption. With `maxParallel: 1`, this specific problem goes away — but calls from _different_ `execute()` invocations still run sequentially on the same worker, so one transaction's state bleeds into the next unless explicitly cleared.

The solution is to use **`pool.execute()` with `maxParallel: 1`** to capture a worker exclusively for an entire operation.

---

## The Pattern: `execute()` + `maxParallel: 1`

`pool.execute()` schedules a callback as a **single pool task**. The callback receives the captured `Worker` instance directly. With `maxParallel: 1`, no other task is dispatched to that worker until the callback returns — giving you exclusive, atomic access to the worker and any state it holds.

```dart
final pool = MyServiceWorkerPool(
  (mk) => MyServiceWorker(entryPoint),
  concurrencySettings: ConcurrencySettings(
    minWorkers: 1,
    maxWorkers: 4,   // scale out freely — does not affect atomicity
    maxParallel: 1,  // ← ensures the captured worker is exclusive
  ),
);
```

```dart
final result = await pool.execute((worker) async {
  // The pool will not dispatch any other task to `worker` until we return.
  // All state set on `worker` during this callback is safe to read back.
  await worker.begin();
  await worker.doSomeWork();
  return worker.commit();   // or worker.rollback() on error
});
```

> **Note**: `maxParallel: 1` is the critical setting. Without it, the pool may assign another task to the captured worker before the callback completes, breaking the atomicity guarantee.

---

## Implementing Commit / Rollback

Because the worker is exclusively held for the duration of `execute()`, you can implement rich transactional patterns by storing intermediate state in worker fields:

### The Service (background thread)

```dart
@SquadronService()
base class LedgerService {
  final _pendingEntries = <Entry>[];

  @SquadronMethod()
  Future<void> begin() async {
    _pendingEntries.clear();
  }

  @SquadronMethod()
  Future<void> processEntry(String entry) async {
    Entry value;
    // ... compute ...
    _pendingEntries.add(value);
  }

  @SquadronMethod()
  Future<int> commit() async {
    final count = _pendingEntries.length;
    // ... persist _pendingEntries to storage ...
    _pendingEntries.clear();
    return count;
  }

  @SquadronMethod()
  Future<void> rollback() async {
    _pendingEntries.clear();
  }
}
```

### The Client (main thread)

```dart
Future<int> recordTransaction(
  LedgerServiceWorkerPool pool,
  List<String> entries,
) {
  return pool.execute((w) async {
    await w.begin();
    try {
      for (final entry in entries) {
        await w.processEntry(entry);
      }
      return await w.commit();
    } catch (_) {
      await w.rollback();
      rethrow;
    }
  });
}
```

The `_pendingEntries` list on the worker is only touched while `execute()` holds the worker. By the time any other task could be dispatched to it, `commit()` or `rollback()` has already cleared it.

---

## Summary

| Scenario | Safe? | Why |
| :--- | :---: | :--- |
| Stateless service, any `maxParallel` | ✅ | No shared fields — no risk |
| Stateful fields, `maxParallel > 1` | ❌ | Concurrent tasks can interleave and corrupt state |
| Stateful fields, `maxParallel: 1`, regular calls | ⚠️ | Safe within one call, but state persists and may leak between calls |
| Stateful fields, `maxParallel: 1`, inside `execute()` | ✅ | Exclusive capture — full atomicity, safe commit/rollback |

---

See also:

- [Workers and Pools](Workers-and-Pools) — Concurrency settings and the `execute()` API.
- [Worker Orchestration](Worker-Orchestration) — Sharing workers across multiple services.
- [Task Cancellation](Task-Cancellation) — Interrupting long-running callbacks gracefully.
